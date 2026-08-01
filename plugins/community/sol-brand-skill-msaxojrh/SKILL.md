---
name: sol-brand
description: Sol bilingual AI receptionist brand system — tokens, voice, logos, imagery from solreception.com
user-invocable: true
---

# Sol brand skill

## What is inside

- `DESIGN.md` — canonical rules (color, type, voice, components, motion, anti-patterns)
- `brand.json` / `BRAND.md` — machine + prose brand source
- `colors_and_type.css` — reusable foundations with self-hosted `@font-face`
- `brand.html` — live kit page
- `preview/` — focused review cards (colors, type, spacing, buttons, assets, elevation, voice)
- `ui_kits/app/` — runnable receptionist console (React components)
- `logos/`, `imagery/`, `fonts/` — measured assets
- `system/` — derived tokens, kits, six artifacts
- `context/` — source notes and GitHub N/A evidence

## Source context

Harvested from https://solreception.com/ (`--ink --cream --sun --clay --sage`, Fraunces + Inter, logo pack, hero phone, stat SVGs). Author guide `sol-brand-guide.html` for cream-canvas kit posture.

## When to use

Any Sol marketing page, deck, email, ad, or product UI that must match `user:solreception-com`.

## How to use

1. Read `README.md` and `DESIGN.md`.
2. Load `colors_and_type.css` (binds `fonts/` files — do not fall back to generic faces).
3. Display = Fraunces; body/UI = Inter. Seven color roles only (+ sage/dark as documented).
4. Logo: `logos/horizontal-black.svg` on light; white on ink; mark = `sol-favicon.svg`.
5. Review `preview/*.html` before shipping; copy patterns from `ui_kits/app/` for product chrome.
6. Prefer `imagery/` over placeholders. Voice: outcome-first, bilingual lived-in.

## Design system highlights

- Sun `#F2A93B` primary; Clay `#C75B39` secondary CTA; Ink `#171311` text/dark
- Cream canvas kits OR ink full-bleed marketing — same accents
- 12px radius; Spanish italic taglines; lowercase **sol** wordmark

## Provenance

Formalized by Open Design from candidate 324cd405-a832-44fa-9149-ee1e97cfa572.
