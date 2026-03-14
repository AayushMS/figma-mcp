# Copper Mug Landing Page — Design Doc
Date: 2026-03-03

## Overview
A minimal, warm-artisanal product landing page for a copper mug. Single-column centered layout with 3 sections. Designed to be pushed into Figma via the Figma MCP server.

## Goals
- Showcase the copper mug product with a clean, artisanal aesthetic
- Drive a single CTA: "Shop Now"
- Minimal scope: 3 sections only

## Visual Design

### Color Palette
| Role       | Value     | Notes                     |
|------------|-----------|---------------------------|
| Background | `#FAF6F0` | Warm cream                |
| Text       | `#2C1A0E` | Dark espresso brown       |
| Accent     | `#B87333` | Copper                    |
| Subtle     | `#E8D5C0` | Warm beige (cards/dividers)|
| CTA Band   | `#E8C9A0` | Warm copper-tinted band   |

### Typography
- Headings: Playfair Display (serif) — warm, artisanal character
- Body/UI: Inter or DM Sans (sans-serif) — clean and readable
- CTA buttons: uppercase sans-serif, tight letter spacing

---

## Page Sections

### Section 1 — Hero
- Full viewport height, vertically centered
- Nav: brand name left ("COPPR"), "Shop" link right
- Eyebrow text: "Handcrafted in Small Batches" (small caps, copper color)
- Headline: "The Perfect Copper Mug" (large serif, ~64px)
- Subtext: "Pure craftsmanship. Pure copper. Purely yours." (1 line)
- CTA: "Shop Now" button (copper background, cream text)
- Product image: large circular placeholder with copper gradient

### Section 2 — Features
- 3-column grid, centered, ~1200px max width
- Each card:
  - Small copper icon (SVG)
  - Bold short label
  - 1-sentence description
- Cards:
  1. "Pure Copper" — "Made from 99.9% pure copper, free from alloys and coatings."
  2. "Keeps Cold Longer" — "Copper's thermal properties keep your Moscow Mule ice cold."
  3. "Naturally Antimicrobial" — "Copper naturally inhibits bacterial growth for a cleaner sip."
- Card background: `#E8D5C0`, 12px border-radius, subtle shadow

### Section 3 — CTA Footer
- Full-width band: `#E8C9A0`
- Headline: "Ready to elevate your drink?" (serif, centered)
- Subtext: "Join thousands who've made the switch to copper."
- CTA: "Shop Now" (outline button style)
- Footer bar: brand name + "© 2026 COPPR. All rights reserved."

---

## Implementation Plan
- Build as a self-contained HTML file with inline CSS
- Use Google Fonts (Playfair Display + Inter)
- Use SVG icons inline for features section
- Push to Figma via `generate_figma_design` MCP tool
