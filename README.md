# The Agent That Builds Your Website Before It Says Hello

**A 114-node autonomous pipeline that found struggling local businesses on Google Maps, designed and built each one a complete custom website, deployed it, and emailed it to the owner as a finished gift. Every qualified prospect got a finished site, at roughly 13 cents of AI cost each.**

Most cold outreach asks for something. This system inverted it: do the work first, give it away, and let the artifact make the pitch. Every part of that loop (discovery, qualification, research, art direction, code generation, photo curation, deployment, copywriting, reply handling) ran without a human in it.

This is the engineering writeup. Built solo on n8n + Claude + Postgres + GitHub Pages, as a sibling to my [AI SDR system](https://github.com/jaydencarder/ai-sdr-case-study).

---

## By the numbers

| Metric | Value |
|---|---|
| Pipeline size | 114 nodes (plus scheduler, send-tracker, bounce handler, click tracker as separate workflows) |
| Websites generated and deployed | 100% of ingested prospects |
| Run window | 2.5 weeks, 40 distinct cities |
| AI cost per prospect | ~13 cents logged (site generation + photo curation), tracked per-asset in Postgres |
| Reply handling | 17 routed intents plus a manual-takeover state |
| Qualification gate | Average mobile PageSpeed of accepted prospects: 45/100 |
| Chain filter | A curated 500+ brand blocklist, ~19KB of the workflow |
| Email discovery | Apollo person-search with domain cross-validation and a hard kill for Apollo's known demo record |

## The pipeline

```mermaid
flowchart TD
    A[City + niche rotation<br/>deterministic from day-of-year] --> B[Google Maps Places search<br/>up to 60 results/query]
    B --> C[Disqualification gauntlet<br/>10 filters in order]
    C --> D[Email discovery<br/>Apollo + domain cross-validation]
    D --> E[Research brief<br/>anti-hallucination extraction]
    E --> F[Stage A: 3 design concepts<br/>safe / distinctive / bold]
    F --> G[Concept picker<br/>weighted 30/50/20]
    G --> H[Site builder<br/>one complete HTML file]
    H --> I[Photo pipeline<br/>vision-model curation]
    I --> J[GitHub Pages deploy<br/>SHA-checked upserts]
    J --> K[Gift-first email<br/>signal-ladder copy]
    K --> L{Quality gate<br/>PASS / FIX / REJECT}
    L --> M[Capacity-aware send<br/>atomic daily counters]
    M --> N[(Postgres mapsv2<br/>isolated schema)]
    O[Reply poller, 20 min] --> P[17-intent classifier] --> N
```

### 1. Discovery without a database of targets

No lead list. A Code node derives the day's targets deterministically from the day of year: 2 cities a day from a rotating roster of mid-size US metros (the roster grew across versions, covering 40 distinct cities by the end), 10 niches tier-weighted 60/40 toward high-ROI trades (plumbers, HVAC, electricians, roofers, dentists). The niche list itself is the residue of measurement; a comment in the code documents the kill list of categories removed for low ROI or channel mismatch (restaurants, real estate, florists).

### 2. The disqualification gauntlet

Ten filters run in order, cheapest first, and most prospects die here. The counterintuitive one: **businesses with no website are dropped.** The pitch requires an existing-but-bad site, because the hook is a number ("your site scored 45/100 on mobile"), and you can't score a site that doesn't exist. The rest:

- Competitor keywords (agencies, marketing firms) and lead-gen impostors
- A 500+ entry curated national-chain blocklist, plus franchise regexes (location IDs like " #2451", the word "franchisee")
- Too established: more than 500 Google reviews means corporate, not owner-operated
- Platform-only "websites" (a Facebook page or a linktr.ee is not a site worth rebuilding), via a 35-domain denylist
- The PageSpeed gate: mobile score 70+ means not worth pitching. Under 50 becomes the "crisis number" email hook.
- Postgres dedup on place ID, then again on discovered email

### 3. Email discovery that doesn't trust its vendor

Apollo person-search by domain for owner/founder titles, then two defenses: a hard kill for Apollo's known fallback demo record (so a famous junk record can never be emailed), and domain cross-validation: if the returned email's domain doesn't match the prospect's actual domain, it's discarded in favor of an email scraped from the prospect's own site. The first name is only trusted when the domain matched; otherwise the email falls back to no-greeting mode rather than greeting the wrong person.

### 4. Research with a no-hallucination contract

A Claude pass extracts a structured brief (services, specialties, differentiators, tone, review themes) from the scraped homepage plus Maps data, under hard rules:

```
CRITICAL RULES:
- Never invent services, specialties, or facts not supported by the input
- If input data is thin, use smaller arrays rather than filling with fluff
- If a field is truly unknowable, use null or [] - DO NOT HALLUCINATE
```

If the site is too thin to extract anything, a deterministic fallback table injects niche-generic services keyed on company-name regexes, so the pipeline degrades to generic-but-true instead of specific-but-invented.

### 5. Art direction as a two-model system

This is my favorite part. Instead of one model designing a site, design is split into proposal and execution:

**Stage A** generates three distinct visual directions per prospect, each with a name, hex palette, Google Font pairing, and layout style, under directional constraints: Direction 1 must be SAFE (conservative, premium), Direction 2 DISTINCTIVE (editorial, magazine-style), Direction 3 BOLD (unconventional, polarizing). Guardrails keep all three coherent: near-black primaries only, exactly one saturated accent, and two-font pairings mandatory ("single-font designs are FORBIDDEN").

**The concept picker** then selects by weighted random: 30% safe, 50% distinctive, 20% bold. The chosen direction's name and palette are persisted to the contact row, which means design A/B telemetry was built into the database from day one: every prospect knows which aesthetic it received.

**The builder** takes the winning direction and a ~15KB system prompt and emits one complete HTML file with embedded CSS/JS, to a "Stripe/Linear-quality" bar. The prompt mandates modern CSS (fluid `clamp()` type, scroll-driven animations, `color-mix` in oklab, `prefers-reduced-motion`), bans the recognizable AI-design defaults by name (warm cream backgrounds, terracotta palettes, blue-purple gradients), and ends with a 15-item self-check.

**Deterministic post-processing** cleans up after the model: strips anything outside the document tags, fixes double-encoded unicode, deletes sections the model was told not to build but sometimes builds anyway, and fills the about-section visual with real logic (2+ photos: inject a scroll-snap carousel; 1 photo: single image; 0 photos: reuse the hero). The model does design; code does correctness.

### 6. Photo curation by vision model

The sites use the business's own photos, never stock. The pipeline harvests up to 10 candidates (owner-uploaded Google Maps photos first, then site images), runs a URL-based logo pre-filter, then sends up to 8 downloaded images to Claude with a vision rubric. The portable test in the prompt: *"if the photo could fit on a COMPETITOR'S website, reject it."* Hero photos must show the business in action ("think magazine cover"); anything that's mostly a logo or sign is rejected for gallery use.

Validation is byte-level: a hero image under 8KB is treated as no photo at all, which flips the entire design system into typography-only mode (bold business name on a solid primary). An earlier version fell back to stock photos; v2 deleted that path entirely. A typography-only site that's honest beats a stock-photo site that's generic.

### 7. Deployment: SHA-checked idempotent upserts

Everything ships through the GitHub Contents API to a Pages repo under a per-prospect slug: GET the path first, capture the SHA if it exists, then PUT with the SHA (update) or without (create). The same idiom is repeated for the HTML, hero, gallery images, and preview screenshot. Re-running a prospect can never produce a conflict or a duplicate, only a clean overwrite.

### 8. The gift-first email

The copy prompt's core rule is about restraint:

```
## CORE RULE - DO NOT LEAD WITH THE PITCH
After the greeting, the FIRST sentence must NOT mention "rebuilt",
"homepage", or the URL. Lead with the OBSERVATION - the hook.
Reveal what you did in sentence 2 or 3.
Bad:  "Hi Maria, I rebuilt your homepage for free."
Good: "Hi Maria, pulled up your shop's site on my phone, scored 34/100 on mobile."
```

A signal-priority ladder picks the hook (recent news, then the PageSpeed "crisis number", then hiring signals, then a Maps-rating fallback), and 20 hard rules govern voice: under 100 words, zero exclamation points, a ~30-word buzzword ban list, lowercase internal-note subject lines, contractions required, and a "DE-AI RULES" section that bans recognizable AI-outreach patterns by name.

### 9. A quality gate that knows what spam isn't

A second model reviews every email with three verdicts. PASS, FIX (minor issues corrected silently, with an audit trail of fixes), or REJECT, and rejection is deliberately narrow: invented facts, empty body, missing site URL, or asking for a meeting (which violates the gift-first premise). The prompt is explicit that *"a generic email is NOT spam... Pass it."* Gates that are too strict silently starve a pipeline; this one was designed to fail loudly and rarely.

### 10. Reply handling: 17 intents and a turn governor

A 20-minute poll loop classifies every reply into one of 17 routed intents (hot-lead, wants-changes, wants-a-call, hosting questions, contract questions, five objection sub-types, timing deferrals with structured `defer_days`, competitor mentions with per-tool talking points, wrong-person redirects, and more), each with its own SQL state transition. Highlights:

- **Buying-signal disambiguation in the prompt:** short affirmatives ("sure", "ok") classify as hot-lead, not confused. "I'm in" and "I just paid" route differently.
- **Self-maintaining guards:** whether the payment or calendar link was already sent is inferred from the outbound message bodies and persisted, so the "never send twice" rules enforce themselves.
- **A turn governor:** after 4 conversation turns without commitment, the thread escalates to a human and the agent goes silent. Same objection raised twice triggers a circuit breaker that offers a call instead of another argument.
- **Payment confirmation is the end of the AI's job:** a paid reply flips `manual_takeover = true` permanently. The AI sells; a human delivers.
- **Anything unparseable** classifies as CONFUSED and also flips manual takeover. Unknowns fail to a human, never to a wrong reply.

### 11. The buying-signal beacon

Each deployed site carries a beacon that POSTs its slug to a webhook on view. The handler responds 204 immediately on a parallel branch (tracking can never slow the page), then runs the one fully parameterized query in the system:

```sql
UPDATE mapsv2.contacts
SET preview_clicked = TRUE,
    preview_first_clicked_at = COALESCE(preview_first_clicked_at, NOW()),
    preview_last_clicked_at = NOW(),
    preview_click_count = preview_click_count + 1
WHERE client_id = $1 AND slug = $2
RETURNING email, first_name, business_name, preview_click_count;
```

The `COALESCE` plus a `count = 1` check makes a tidy idempotent first-touch detector: exactly one "they're looking at it right now" alert per prospect, ever.

## Tenant isolation, enforced by the database

The Maps agent shares a Postgres instance with the SDR system but runs in its own `mapsv2` schema under a dedicated role with explicit verb grants only (no `GRANT ALL`), default-privilege inheritance for future tables, defense-in-depth REVOKEs on the sibling schema, and a forced `search_path` so an unqualified query can never accidentally touch the other system's tables. The migration ships with its own verification suite; the success criterion was a cross-schema write failing with `permission denied`, proven by test. Cross-channel do-not-contact lives in a shared suppression table with a source-channel column, because an opt-out from one channel must bind both.

## Cost telemetry as a first-class table

Every AI-generated asset (research brief, photo pick, site HTML) logs a row: asset type, prompt hash, cost in cents, duration, status. That's how I can state the headline number with confidence: the logged AI cost of a complete custom website with curated photography was about 13 cents per prospect, straight out of the telemetry table rather than estimated after the fact.

## What I'd do differently

- **Parameterize every query.** The click tracker was the only fully parameterized query; the rest used escaped string interpolation. It never bit me, but it's the kind of thing that bites exactly once.
- **Close the cache loop.** Asset generations logged a prompt hash for cache lookups, but the read path was never wired in. Telemetry shipped; the optimization it enabled didn't.
- **v1 to v2 was mostly deletion.** The earlier variant had stock-photo fallbacks and a single hardcoded design; v2 deleted stock photos in favor of honest typography-only mode and split design into propose-then-execute. The system got better by doing less, more deliberately.

## Stack

n8n · Claude (Sonnet for design and copy, Haiku for vision photo-picking and classification) · Google Maps Places + PageSpeed APIs · Apollo · Postgres (isolated schema, JSONB conversation logs, append-only cost telemetry) · GitHub Pages via Contents API · Gmail API · self-hosted on a VPS

---

*Built and operated solo in 2026 at Auxo Agency. Sanitized: no prospect data, no credentials, no pricing, no sending domains.*
