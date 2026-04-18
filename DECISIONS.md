# DECISIONS.md — Architectural & Product Decision Log

> Append-only log. Every significant decision gets an entry. When revisiting a
> past decision, add a new entry referencing the old one — do not edit history.
>
> Entry format:
> ## YYYY-MM-DD — Short title
> **Context:** what prompted the decision
> **Decision:** what was decided
> **Rationale:** why
> **Alternatives considered:** what was rejected and why
> **Revisit trigger:** what would cause us to reopen this

---

## 2026-04-18 — Tech stack: Next.js + Supabase + Stripe + Vercel

**Context:** Initial 2023 build used WordPress + WooCommerce + Avada child
theme with a PHP proxy to Sinalite. That approach stalled mid-integration.
With Claude Code available on a Max plan, a custom TypeScript stack is now
tractable for a solo non-developer builder.

**Decision:** Next.js 15 (App Router, TypeScript) + Supabase (Postgres,
auth, storage) + Stripe + Vercel.

**Rationale:**
- Claude Code works exceptionally well with TypeScript/Next.js.
- API orchestration (Sinalite, Stripe, Supabase) is the core of the
  business logic — a thin, typed framework matches the problem shape.
- Supabase consolidates three concerns (DB, auth, storage) in one managed
  service with a generous free tier.
- Vercel deployment is git-driven, enabling Claude Code to push changes
  that go live automatically.

**Alternatives considered:**
- *WordPress/WooCommerce continuation.* Rejected — the 2023 experience
  showed the PHP-proxy-inside-a-theme pattern is fragile, plus ongoing
  plugin maintenance tax is meaningful for a solo operator.
- *Shopify.* Viable Plan B. Fastest to launch, but transaction fees, less
  control over the Sinalite integration (Shopify-native path is via
  Printbest which constrains presentation), and monthly subscription.
- *Headless commerce (Saleor, Medusa, Spree).* Over-engineered for v1.
  Revisit if we scale to multiple vendors and markets.

**Revisit trigger:** if Sinalite API changes materially, or if customer
support volume makes a Shopify-like SaaS checkout genuinely more
attractive than maintaining our own.

---

## 2026-04-18 — Scope: Sinalite only for v1, 4Over deferred to v2

**Context:** Original 2023 plan included both Sinalite (standard print) and
4Over (direct mail / EDDM). The architect confirms 4Over has near-identical
product trees and can be added as a second vendor later.

**Decision:** v1 ships with Sinalite integration only. 4Over is v2.

**Rationale:** Two API integrations roughly doubles the integration
complexity (auth, pricing, orders, status, shipping). Shipping a working
single-vendor store and learning from real customers beats shipping a
dual-vendor store eight weeks later.

**Revisit trigger:** after soft launch, when EDDM demand is quantified
from customer requests.

---

## 2026-04-18 — Market: Canada-only at launch, Quebec/Ontario focus

**Context:** 2023 plan contemplated a "one menu for CA and US" strategy.
US sales tax is a meaningful complexity burden (state-by-state nexus,
economic thresholds, marketplace facilitator rules).

**Decision:** Canada-only at launch. Quebec and Ontario primary targets.
Rest of Canada supported but not marketed.

**Rationale:** Stripe Tax handles Canadian GST/HST/QST with minimal
configuration. US tax is a separate, nontrivial engineering and compliance
project that would push launch back by weeks and introduce ongoing
compliance overhead.

**Revisit trigger:** post-launch, when CA volume justifies the US
compliance investment — or when we identify a US partner for fulfillment
with a simpler tax posture.

---

## 2026-04-18 — Positioning: quality-forward curation + trend-driven PPC

**Context:** The economic reality of reseller pricing makes competing with
Vistaprint on standard business cards implausible. Moo occupies the
premium/design-led position globally. The architect's edge is the
speed/cultural-awareness gap left by slow-moving B2B wholesalers.

**Decision:** Position as curated, quality-forward, Canadian. Acquisition
primarily via trend-driven short-form PPC (TikTok, Reels) on niche
segments where cultural timing drives conversion.

**Rationale:**
- Sinalite cannot execute trend-driven marketing — they're a B2B wholesaler
  with slow, conservative marketing cycles.
- Vistaprint's scale cannot chase a 48-hour aesthetic moment.
- A solo operator with good taste and AI-assisted creative production
  can fill this gap.

**Implication — caveat logged:** "Quality" cannot mean better physical
product (Sinalite controls that). It must mean curation, presentation,
order experience, and service. The catalogue carries only premium-finish
SKUs; the no-coating base products are excluded.

**Implication — flagged risk:** trend-driven PPC is an active marketing
job, not a passive channel, which is in tension with the "low-maintenance
side business" framing. Resolution deferred — will be clearer post-launch
when real CAC and conversion data exist.

**Revisit trigger:** first 90 days of paid TikTok spend — if CAC doesn't
pencil out or conversion from short-form to print order is too weak,
revisit channel mix (SEO, direct outreach, retail partnerships).

---

## 2026-04-18 — Imagery: AI-generated for v1, photography deferred

**Context:** 2023 project stalled partly on product photography — Sinalite's
stock imagery is basic and commissioning a shoot was a $2–5k budget swing.
The architect prefers to launch with AI-generated imagery plus Sinalite
stock, accepting the conversion trade-off.

**Decision:** v1 launches with AI-generated hero/lifestyle imagery and
Sinalite stock for product detail views, augmented by clear written finish
descriptions and schematic finish-comparison swatches.

**Rationale:** Speed to launch over imagery polish. Conversion impact is
real but bounded; it can be fixed post-launch once revenue justifies the
investment.

**Architect's documented trade-off acceptance:** Claude flagged that pure
AI product imagery typically underperforms real photography for premium-
positioned sites. Architect acknowledged and proceeded.

**Mitigations baked in:**
- Illustrative imagery disclaimed where applicable.
- Free sample kit offered prominently as a bypass for imagery weakness.
- Finish comparison swatches (a category where AI performs adequately)
  prioritized over full-product hero shots.

**Revisit trigger:** first 60 days of traffic. If bounce rates on product
detail pages correlate with imagery quality, commission a phone-based
DIY shoot before scaling paid traffic.

---

## 2026-04-18 — Agent orchestration (Paperclip): deferred to Phase 2

**Context:** Architect raised agent orchestration as a possible coordination
layer across Claude Code sessions. Paperclip (paperclip.ing) was evaluated
as a candidate — open source, MIT, self-hosted, positions itself as a
"human control plane for AI labor" with org charts, ticketing, budgets,
heartbeats, and governance.

**Decision:** Do not adopt an orchestration platform during Phase 0–1.
Revisit in Phase 2 once there's real recurring work to delegate.

**Rationale:**
- Paperclip is genuinely relevant — it directly addresses context rot,
  Claude Code coordination, and token budget control. These are real
  problems for a Max-plan builder.
- However, adopting it before there's a working system means spending
  setup time on the tool before the tool has real work to manage.
- The context files created today (CLAUDE.md, CONTEXT.md, DECISIONS.md,
  docs/*) are compatible with Paperclip's SKILL.md pattern if/when it's
  adopted later. Nothing is wasted.

**Revisit trigger:** end of Phase 1 (after Sinalite integration is live in
sandbox). By then we'll know what tasks recur, what burns tokens, and
whether orchestration would concretely help.

---

## 2026-04-18 — Sandbox credential rotation: request via Sinalite support

**Context:** Sinalite's sandbox CMS portal does not expose a self-service
regenerate button for API credentials. The current sandbox client_id and
client_secret have been exposed in multiple chat transcripts.

**Decision:** Email Sinalite support requesting credential rotation.
Continue sandbox development with current credentials in the interim.
Treat this as hygiene, not an emergency — no real orders or production
data are attached to sandbox creds.

**Production credential posture (forward-looking):**
- Production credentials will be handled via `.env.local` (gitignored)
  and Vercel encrypted environment variables.
- No production credential will ever be pasted into any Claude chat
  interface.

**Revisit trigger:** if Sinalite support declines or delays rotation,
or when production credentials are issued.
