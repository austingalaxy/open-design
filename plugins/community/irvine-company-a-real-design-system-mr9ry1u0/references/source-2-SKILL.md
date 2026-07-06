---
name: irvine-company-a-real
description: Warm, elevated coastal-California design system for Irvine Company (real estate). Use when designing any Irvine Company deliverable — landing/leasing pages, community detail pages, decks, emails, or UI. Irvine Orange CTAs, warm-white + sandstone neutrals, Coastal Navy dark sections, Atelier Sans + Gothia Serif type, frosted-glass nav, full-bleed imagery, hairline dividers.
user-invocable: true
---

# Irvine Company, a real — design system skill

## What is inside

A source-backed, reusable design-system package: canonical spec (`DESIGN.md`),
structured tokens (`brand.json`), a drop-in reusable stylesheet
(`colors_and_type.css` — `--ic-*` tokens + `.ic-*` primitives), focused preview
cards (`preview/`), an applied interface (`ui_kits/app/`), an engine bundle with
light/dark component kits and sample deliverables (`system/`), and the original
brand evidence (`assets/`, `context/`).

## Source context

Derived from a pasted DESIGN.md brief plus 11 brand screenshots (community heroes,
the "Living in Irvine" story feed, the brand's own type-spec sheet, and a navy
footer). An earlier programmatic pass mis-guessed a blue accent and cool neutrals;
this package corrects the palette, type, and posture to the real warm/orange brand.
Colors were sampled from the screenshots; type roles and logo read directly from them.

## When to use this skill

Use for **any** Irvine Company (real-estate) deliverable: leasing/landing pages,
community detail pages, "Living in Irvine" editorial, marketing emails/newsletters,
decks, posters, forms, or app UI. Use it whenever a brief calls for a warm, elevated,
trustworthy coastal-California real-estate voice.

## How to use

1. Read `DESIGN.md` first (palette, type, voice, imagery, layout, motion, anti-patterns).
2. Import the tokens: `<link rel="stylesheet" href="colors_and_type.css">`.
3. Build with `--ic-*` tokens and `.ic-*` primitives (`.ic-btn--primary`, `.ic-card`,
   `.ic-tag`, `.ic-glass`, `.ic-eyebrow`, `.ic-link`, `.ic-input`).
4. Start from `ui_kits/app/index.html`; review intent against `preview/*.html`.
5. Match components to `system/kit.html` (light) / `system/kit.dark.html` (dark) and
   the sample deliverables in `system/artifacts/`.
6. Pull real imagery from `assets/`. Add licensed Atelier Sans / Gothia Serif files to
   `fonts/` for production; request the official logo SVG (do not redraw the mark).

## Design system highlights

- **One high-signal orange** (`#e9772e`) — a single filled CTA per view; Terracotta
  (`#d14a26`) for eyebrows, dates, and text links.
- **Warm everything** — Warm White canvas, Sandstone/tan cards, Ink (not black) text.
  Never cool grey, never blue-as-brand.
- **Two families** — Atelier Sans for display/UI/body; Gothia Serif (with italic
  emphasis) for editorial subheads, story headlines, and the wordmark.
- **Signature moves** — frosted-glass nav floating over full-bleed photography, thin
  1px hairline dividers, generous whitespace, and deep Coastal-Navy footers.
- **Restraint** — quiet purposeful motion, hairline-and-light elevation, no emoji /
  illustration / gradient decoration standing in for real warm photography.
