# CONTEXT.md — ENOUNCE Project Overview

> Paste this into any new Claude conversation to bring it up to speed on the
> project. This is the human-readable canonical summary.
> Last updated: 2026-04-18.

## What ENOUNCE Is

A Canadian online print marketing reseller targeting small businesses in
Quebec and Ontario. ENOUNCE is positioned as a curated, quality-forward,
trend-aware alternative to Vistaprint and Moo — Canadian-operated, French-
and English-bilingual, with a strong brand voice.

Brand attitude (from the 2023 airport meeting notes, still current):
*"Stop doing boring print. Make your customers smile."*

## The Business Model

Third-party vendor (TPV) dropship reseller:
- Customer places an order on the ENOUNCE storefront with their artwork.
- ENOUNCE charges the customer (Stripe), takes the margin.
- Order details flow to Sinalite via their API.
- Sinalite prints and blind-ships directly to the customer — their packaging
  shows no Sinalite branding.
- ENOUNCE handles customer-facing communication end to end.

Margin lives primarily on **curation + experience + service**, not physical
product differentiation — the paper, ink, and press are Sinalite's. Our
differentiation is what surrounds the purchase.

## Positioning Decisions (Locked)

- **Quality-first catalogue curation.** We carry premium-finish SKUs and
  omit the bottom-tier no-coating base products. The catalogue itself is a
  quality signal.
- **Canadian-operated, bilingual.** French and English with equal prominence.
  Loi 96 compliance is mandatory, not optional.
- **Quebec and Ontario focus at launch.** Rest of Canada supported but not
  targeted by marketing. US market deferred to post-launch.
- **Trend-driven PPC on TikTok/short-form as primary acquisition.** We spot
  cultural moments, spin up creative fast, and run targeted campaigns that
  Sinalite's own marketing team — being a B2B wholesaler — structurally
  cannot do.
- **AI as a differentiator, lightly applied.** Initial integration is
  superficial by design — likely a design-brief generator or product
  recommender. Deeper AI features come after launch.

## Scope Decisions (Locked)

- **Sinalite only for v1.** 4Over deferred to v2, despite near-identical
  product trees, to avoid integration scope creep.
- **Canada-only at launch.** US sales tax complexity is not worth solving
  for v1.
- **No custom online design tool in v1.** Customers upload artwork or use
  an embedded Canva flow. AI-assisted design generation is a v2 feature.
- **No net-30 terms for corporate customers in v1.** Prepaid Stripe only.

## Imagery & Content Strategy

- Product imagery in v1 is primarily AI-generated plus Sinalite's stock
  library. The architect has accepted the conversion trade-off for launch
  velocity. This is revisitable post-launch.
- Product descriptions, category copy, and marketing language drafted by
  Claude in this project, edited by the architect, French-reviewed by a
  bilingual editor before launch.
- Finish comparison swatches (matte vs UV vs AQ) are a content priority
  because they're where AI imagery performs adequately and where customers
  need the visual differentiation most.

## Tech Stack (Locked, See CLAUDE.md for Details)

Next.js 15 App Router · TypeScript · Tailwind · Supabase (DB, auth, storage)
· Stripe · Vercel · Sinalite API.

## Current Phase

**Phase 0 — Foundation.** As of 2026-04-18:
- Project context files created (this file and siblings).
- Sinalite sandbox credentials available (pending rotation via support request).
- Tech stack confirmed.
- Repo not yet initialized.
- Next step: Claude Code initializes the Next.js project and connects to GitHub.

Subsequent phases:
- **Phase 1 — Sinalite read integration.** Auth, product catalog sync,
  product detail page with live options + pricing. (1–2 weeks.)
- **Phase 2 — Checkout to order.** Artwork upload, cart, Stripe, tax,
  order submission to Sinalite. End of this phase = MVP. (2 weeks.)
- **Phase 3 — Account, tracking, polish.** Customer login, order history,
  status tracking, French localization pass, legal pages. (1–2 weeks.)
- **Phase 4 — Launch.** Production credentials, real order test, soft launch.
  (1 week.)
- **Phase 5+** — 4Over, deeper AI features, growth.

Target soft launch: ~8 weeks from Phase 0 start, contingent on architect
availability (~10–15 hours/week) and absence of major integration surprises.

## The People

- **Architect / owner:** Adel. Based in Longueuil, Quebec. Has Sinalite
  reseller history and past developer experience with this project (2023).
  Using Claude Max plan with Claude Code as primary development tool.
- **Claude Projects (this chat):** Strategy, planning, reviewing code,
  decision-making partner, content drafting.
- **Claude Code:** Implementation, runs locally on the architect's Mac,
  reads the repo directly.
- **Bilingual reviewer:** TBD — needs to be lined up before launch for
  French copy review.

## The Source of Truth

This repository is the project. Everything important — decisions, context,
code, documentation — lives here in git. Claude conversations are
disposable; the files in this repo are not.

Key files:
- `CLAUDE.md` — standing orders for Claude Code.
- `CONTEXT.md` — this file, project overview.
- `DECISIONS.md` — append-only log of architectural and product decisions.
- `docs/sinalite-api.md` — distilled Sinalite API reference.
- `docs/brand.md` — brand voice, colour palette, typography.
- `docs/product-catalog.md` — the v1 SKU list (built out in Phase 1).
- `.claude/skills/context-keeper/` — the project-maintenance skill.

## Open Questions / Active Risks

1. **Economic viability** — not yet validated. Next deliverable is a
   margin analysis spreadsheet pulling live Sinalite prices vs Vistaprint
   CA and Moo retail on the top 20 hero SKUs.
2. **Sinalite reseller account tier** — need to confirm active status,
   pricing tier (Profit Maximizer vs standard), and MAP constraints.
3. **Sinalite sandbox credential rotation** — requested from Sinalite
   support, not blocking.
4. **Artwork flow decision for v1** — lean toward simple upload + basic
   preflight + disclaimer, with Canva embed as a fast-follow.
5. **Customer support capacity** — the "low-maintenance side business"
   framing is in tension with the realities of custom physical goods.
   Acknowledged; mitigation via good FAQ, clear expectations pages, and
   sample kits.
6. **Paperclip evaluation** — deferred to Phase 2. Context files here are
   compatible with Paperclip's `SKILL.md` pattern if/when adopted.
