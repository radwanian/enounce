# Brand — ENOUNCE

> Brand references, voice, visual identity. This file is a work in progress;
> the colour palette PDF in the project folder is the canonical source for
> colour values, and this document should be reconciled against it in
> Phase 1 when design implementation begins.

## The Name

**ENOUNCE** — with the exclamation point stylized into the logo as a
vertical red stroke paired with a teal/blue underline swash under "E".

The name plays on "announce" — the product is print marketing, the tone
is confident, a little bit loud, friendly rather than corporate.

## The Promise (Working Draft)

*Stop doing boring print. Make your customers smile.*

This is the internal guiding line from the 2023 airport meeting notes.
It holds up. Customer-facing hero copy is a variation on this theme —
final wording drafted in Phase 1.

## Tone of Voice

- **Direct and human.** Short sentences. Contractions. No corporate print-
  industry jargon. "14pt" is acceptable; "premium commercial-grade substrate"
  is not.
- **Confident, not cocky.** We know print. We don't need to prove it by
  being pretentious.
- **Warm, not cutesy.** The brand smiles. It does not wink.
- **Bilingual with equal weight.** French copy is drafted with the same
  care as English, not translated as an afterthought. Neither language
  is the "primary" — both are first-class.
- **Specific beats generic.** "Cards that survive three winters in a
  wallet" beats "premium durable cards."

## What We Don't Say

- "Affordable." We don't compete on price. Saying "affordable" undermines
  the quality positioning.
- "Best." Lazy adjective. Show, don't claim.
- "Revolutionary," "game-changing," "next-generation." Print is a 400-
  year-old technology. We're not revolutionizing it.
- "Solutions." We sell products.
- "Simply" or "just" as diminishers. "Just upload your file" reads as
  dismissive of the customer's real confusion.

## Visual Identity

### Colour Palette

Canonical source: `ENOcolourpalette_v1.pdf` in the project folder
(to be reconciled with this file in Phase 1).

**Primary (provisional, from logo):**
- Deep black / charcoal — text, logo wordmark.
- Accent teal/blue — logo underline swash, primary action colour.
- Accent red — logo exclamation stroke, used sparingly for emphasis.

**Hex values:** TBD — extract from the palette PDF during Phase 1 and
record as CSS custom properties in `src/styles/tokens.css`.

### Typography

The logo uses a hand-drawn, bold, slightly irregular display letterform.
This is for the logo only — body copy and UI typography should be a
clean, modern sans-serif with excellent French accent support.

**Provisional choices (to validate in Phase 1):**
- **Display/heading:** Inter or similar — high legibility, wide weight range.
- **Body:** Inter — same family, lighter weights.
- **Monospace (for SKUs, codes):** JetBrains Mono or similar.

Avoid: overused brand sans-serifs (Circular, Graphik) that read as
"another tech startup." We're a print company with personality.

### Imagery Principles

Per the imagery decision logged in `DECISIONS.md`, v1 uses AI-generated
plus Sinalite stock imagery. Regardless of source, imagery must:

- **Show scale.** A card or postcard without scale reference (hand, desk,
  coffee cup) is useless for print products.
- **Show finish honestly.** If the product has a UV high-gloss finish,
  the imagery should show gloss. If matte, show matte. Misleading
  finish portrayal generates refund requests.
- **Avoid the AI uncanny.** No six-fingered hands, no floating text,
  no impossible paper geometry. If an AI-generated image has tells,
  iterate or cut it.
- **Feel Canadian without being cliche.** No gratuitous maple leaves or
  Mountie imagery. Canadianness shows up in the copy ("ships from
  Toronto"), the bilingual treatment, and the absence of aggressive US
  retail conventions.

### Layout Principles (Provisional)

- **Generous whitespace.** Premium feel, not density-optimized.
- **Clear price prominence.** Price is the most important piece of
  information on a product page after the product name.
- **Finish explanations as first-class content.** Not hidden behind tabs
  or tooltips. The customer comparing UV vs AQ vs matte needs it in the
  primary content flow.
- **Bilingual switching without page reload.** French users should not
  lose their cart or product selection when switching languages.

## Application to Product Language

Product names on the storefront may depart from Sinalite's SKU names to
fit our voice. Examples (illustrative, not final):

| Sinalite SKU name | ENOUNCE-facing name |
|---|---|
| Business cards 14pt (Profit Maximizer) | *(excluded — base SKU)* |
| Business Cards 14pt + AQ | Classic AQ Business Cards |
| Business Cards 14pt + UV (High Gloss) | High-Gloss Business Cards |
| Business Cards 16pt + Soft-Touch | Soft-Touch Business Cards |

The mapping between Sinalite SKUs and ENOUNCE-facing names is stored
in the database `products.display_name_en` / `products.display_name_fr`
columns, not hardcoded. This preserves our ability to rename without code
changes.

## Loi 96 & French Compliance

French consumer-facing content is mandatory and must have at least equal
prominence to English. This is not a translation exercise — French copy is
drafted with the same care and reviewed by a native speaker before launch.

Things that must exist in French at launch:
- Every product name and description.
- Every category page and marketing page.
- The entire checkout flow including error messages and validation text.
- Email receipts and shipping notifications.
- Terms of service, privacy policy, return policy.
- Customer support channels (chat, email auto-replies).

The French reviewer (TBD — see `CONTEXT.md`) signs off before launch.
