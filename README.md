# figma-mcp

A workflow experiment using the Figma MCP (Model Context Protocol) tool to generate Figma designs directly from a running local web page. The project contains a minimal product landing page (COPPR — a copper mug brand) built as a single HTML file, along with implementation plans used to build and push the design to Figma.

## What it does

1. Builds a self-contained product landing page (`index.html`) — no frameworks, no build tools
2. Serves it locally via Python's HTTP server
3. Uses the `generate_figma_design` MCP tool (`mcp.figma.com`) to capture the live page and import it into a new Figma file as editable design layers

This is a proof-of-concept for an AI-assisted HTML → Figma design workflow.

## Features

- Warm artisanal brand identity (COPPR copper mug)
- Sticky nav, full-height hero with CSS radial-gradient product illustration
- Three-column features grid with inline SVG icons
- CTA band and dark footer
- Responsive typography using `clamp()`, CSS custom properties, Google Fonts (Playfair Display + Inter)
- Figma MCP `capture.js` script embedded for design extraction

## Tech Stack

- HTML5 + CSS3 (no framework, no build step)
- Google Fonts
- Figma MCP (`https://mcp.figma.com/mcp/html-to-design/capture.js`)
- Python `http.server` for local serving

## How to Run

```bash
cd figma_mcp

# Serve locally
python3 -m http.server 8080

# Open in browser
open http://localhost:8080
```

To push to Figma, the `generate_figma_design` MCP tool needs to be called with the local server URL. See `docs/plans/2026-03-03-copper-mug-landing.md` for the step-by-step plan.

## Project Structure

```
figma_mcp/
├── index.html          # Complete landing page (self-contained)
└── docs/
    └── plans/
        ├── 2026-03-03-copper-mug-design.md    # Design brief
        └── 2026-03-03-copper-mug-landing.md   # Build + Figma push plan
```
