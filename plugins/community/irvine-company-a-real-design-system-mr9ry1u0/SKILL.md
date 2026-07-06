# Irvine Company, a real — Design System

A reusable, source-backed design-system package. *A coastal California way of living.*

Irvine Company is a real-estate leader and master-planned-community creator (since 1864) with an iconic Southern California portfolio across office, retail, apartments, and villages. This package captures the brand's warm, elevated, coastal-California visual language as tokens, type, components, UI kits, and provenance so a new HTML deliverable can be produced without re-asking.

> **Provenance / correction.** The system was first parsed programmatically and mis-guessed a blue accent (`#1677ff`), cool-grey neutrals, and Inter/Inter type. This package **corrects** that against the source: the pasted DESIGN.md prose (*"use orange as primary button color, backgrounds should use warm whites, tans for cards, thin line dividers"*) and 11 brand screenshots — including the brand's own type-spec sheet. Colors were sampled from the screenshots; type roles and the logo were read directly from them.

## Product Overview

The source product is Irvine Company's real-estate marketing and leasing **platform** — a warm, editorial web experience that helps prospective residents and commercial tenants discover communities. Its primary surfaces are full-bleed property heroes, community detail pages ("Colonnade at The Market Place", *Starting at $2,895*), an editorial "Living in Irvine" story feed, and lead-capture flows. The platform **supports** core capabilities: browsing office / apartment / retail / village portfolios, viewing availability and pricing, and capturing leads ("Schedule a Tour", "Join Interest List", "Availability"). This package **provides** the tokens, type, components, and applied UI kit needed to build those surfaces, and is **designed** to feel trustworthy, aspirational, and welcoming — an elevated coastal-California lifestyle rather than a hard-sell listings tool.

## System at a glance

| | |
| --- | --- |
| **Canvas** | Warm White `#f7f6f3` · Sandstone card `#f1ece2` · Ink text `#1c1b19` |
| **Accent** | Irvine Orange `#e9772e` (primary CTA) · Terracotta `#d14a26` (links/eyebrows) |
| **Secondary** | Coastal Navy `#16233f` (dark sections) · Harbor Blue `#35618a` (info tags) |
| **Type** | Atelier Sans (display/UI/body) · Gothia Serif (editorial subheads, story headlines, wordmark) |
| **Shape** | 8px radius · fully-rounded pills · 1px hairline borders · 8px grid |
| **Signatures** | Frosted-glass nav over full-bleed imagery · hairline dividers · one orange action per view · navy footers |

## Package contents

| Path | What it is |
| --- | --- |
| `DESIGN.md` | Canonical spec — palette, type, voice, imagery, layout, context, motion, anti-patterns. |
| `brand.json` | Structured tokens (roles + oklch, typography, voice, imagery, layout, logo, do/don't, provenance). |
| `colors_and_type.css` | **Reusable** hand-authored tokens + `.ic-*` primitives. Import this in any deliverable. |
| `guide.md` | Short brand guide (color roles, type, voice, posture). |
| `preview/` | Focused review cards (see Preview Manifest). |
| `ui_kits/app/` | Applied interface (`index.html`) composing the system into a product surface + README. |
| `system/` | Engine bundle — `seed.json`, `theme.json`, `variables.css` / `variables.dark.css`, `tokens.*.json`, `kit.html` / `kit.dark.html`, `index.html` gallery, `artifacts/*` sample deliverables, `BRAND-SYSTEM.md`. |
| `assets/` | Preserved source brand screenshots — e.g. `assets/Screenshot-2026-06-26-at-5.35.12-PM-1.png` (heroes, story feed, type-spec sheet, navy footer). |
| `fonts/` | Reserved for licensed font files — add `fonts/AtelierSans` + `fonts/GothiaSerif` and `@font-face` them for production type. |
| `context/` | Source evidence — `input-DESIGN.md`, `source-context.md`. |

## Preview Manifest

- `preview/colors-primary.html` — Irvine Orange, Terracotta, Navy, Harbor Blue, functional colors + orange ramp.
- `preview/colors-neutrals.html` — warm canvas, sandstone, ink, stone, hairline, fills.
- `preview/typography-specimens.html` — Atelier Sans + Gothia Serif role specimens.
- `preview/spacing-tokens.html` — 8px baseline grid.
- `preview/radius-shadows.html` — radius, elevation, frosted-glass.
- `preview/components-buttons.html` — buttons, tags, card, form field.
- `preview/brand-assets.html` — real source screenshots + logo note.

## Reuse workflow

1. `<link rel="stylesheet" href="colors_and_type.css">` in your new HTML.
2. Build with `--ic-*` tokens and `.ic-*` primitives; keep neutrals warm and use `--ic-accent` for one action per view.
3. Reserve Gothia Serif for editorial subheads, story headlines, and the wordmark; everything else is Atelier Sans.
4. Copy `ui_kits/app/index.html` as a starting layout; swap gradient placeholders for real full-bleed imagery from `assets/`.
5. Before production type, add licensed **Atelier Sans** / **Gothia Serif** files under `fonts/` and bind them with `@font-face` (currently the fallback stacks ship). Request the official pinwheel/wordmark SVG — do not redraw the mark.

See `SKILL.md` for agent-facing usage.

## Provenance

Formalized by Open Design from candidate 9b2fb8d1-2cfc-4d07-a3c9-3e48c5792747.
