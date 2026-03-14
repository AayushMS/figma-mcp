# Copper Mug Landing Page Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a minimal warm-artisanal copper mug product landing page as a single HTML file, serve it locally, and push the design into a new Figma file.

**Architecture:** Single self-contained `index.html` with embedded CSS and inline SVG icons. No build tools, no frameworks. Served via Python's built-in HTTP server. Pushed to Figma using the `generate_figma_design` MCP tool.

**Tech Stack:** HTML5, CSS3 (custom properties), Google Fonts (Playfair Display + Inter), Python HTTP server, Figma MCP (`generate_figma_design`)

---

### Task 1: Create the HTML skeleton

**Files:**
- Create: `index.html`

**Step 1: Create the file with document structure and CSS variables**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>COPPR — The Perfect Copper Mug</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg:       #FAF6F0;
      --text:     #2C1A0E;
      --copper:   #B87333;
      --subtle:   #E8D5C0;
      --cta-band: #E8C9A0;
      --ff-serif: 'Playfair Display', Georgia, serif;
      --ff-sans:  'Inter', system-ui, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: var(--ff-sans);
      line-height: 1.6;
    }
  </style>
</head>
<body>
  <!-- sections go here -->
</body>
</html>
```

**Step 2: Verify file exists**

```bash
ls -la index.html
```
Expected: file listed with non-zero size

**Step 3: Commit**

```bash
git init
git add index.html
git commit -m "feat: scaffold HTML with CSS variables"
```

---

### Task 2: Build the Hero section

**Files:**
- Modify: `index.html` — replace `<!-- sections go here -->` with hero markup, add hero CSS inside `<style>`

**Step 1: Add nav + hero HTML inside `<body>`**

```html
<!-- NAV -->
<nav>
  <span class="brand">COPPR</span>
  <a href="#" class="nav-link">Shop</a>
</nav>

<!-- HERO -->
<section class="hero">
  <p class="eyebrow">Handcrafted in Small Batches</p>
  <h1>The Perfect<br>Copper Mug</h1>
  <p class="subtext">Pure craftsmanship. Pure copper. Purely yours.</p>
  <a href="#" class="btn-primary">Shop Now</a>
  <div class="product-img" aria-label="Copper mug illustration"></div>
</section>
```

**Step 2: Add CSS for nav and hero inside `<style>` (append before `</style>`)**

```css
/* NAV */
nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24px 48px;
  position: sticky;
  top: 0;
  background: var(--bg);
  z-index: 10;
}
.brand { font-family: var(--ff-serif); font-size: 1.25rem; font-weight: 700; letter-spacing: 0.12em; color: var(--copper); }
.nav-link { font-size: 0.875rem; font-weight: 500; text-decoration: none; color: var(--text); letter-spacing: 0.06em; text-transform: uppercase; }

/* HERO */
.hero {
  min-height: calc(100vh - 80px);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 64px 24px;
  gap: 20px;
}
.eyebrow {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: var(--copper);
}
.hero h1 {
  font-family: var(--ff-serif);
  font-size: clamp(3rem, 8vw, 5.5rem);
  font-weight: 700;
  line-height: 1.05;
  color: var(--text);
}
.subtext {
  font-size: 1.125rem;
  color: #6B4226;
  max-width: 380px;
}
.btn-primary {
  display: inline-block;
  background: var(--copper);
  color: #FAF6F0;
  text-decoration: none;
  padding: 14px 36px;
  border-radius: 4px;
  font-size: 0.875rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-top: 8px;
  transition: opacity 0.2s;
}
.btn-primary:hover { opacity: 0.85; }

/* PRODUCT IMAGE PLACEHOLDER */
.product-img {
  width: 280px;
  height: 280px;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 35%, #D4956A, #B87333 45%, #7A4A1E 80%, #3D200A);
  box-shadow: 0 20px 60px rgba(184,115,51,0.35), inset 0 -8px 24px rgba(0,0,0,0.2);
  margin-top: 12px;
}
```

**Step 3: Open `index.html` in browser to verify hero looks correct**

```bash
python3 -m http.server 8080 &
```
Open: http://localhost:8080 — should see nav + large serif headline + copper circle

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add hero section with product image placeholder"
```

---

### Task 3: Build the Features section

**Files:**
- Modify: `index.html` — add features section after `.hero`, add CSS

**Step 1: Add features HTML after `</section>` (hero end)**

```html
<!-- FEATURES -->
<section class="features">
  <div class="features-grid">

    <div class="feature-card">
      <div class="feature-icon">
        <svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
          <circle cx="16" cy="16" r="14" stroke="#B87333" stroke-width="2"/>
          <path d="M10 16c0-3.314 2.686-6 6-6s6 2.686 6 6-2.686 6-6 6-6-2.686-6-6z" fill="#B87333" opacity="0.3"/>
          <circle cx="16" cy="16" r="3" fill="#B87333"/>
        </svg>
      </div>
      <h3>Pure Copper</h3>
      <p>Made from 99.9% pure copper, free from alloys and coatings.</p>
    </div>

    <div class="feature-card">
      <div class="feature-icon">
        <svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M16 4 L16 8 M8 8 L10.5 10.5 M4 16 L8 16 M24 8 L21.5 10.5 M28 16 L24 16" stroke="#B87333" stroke-width="2" stroke-linecap="round"/>
          <path d="M11 18 C11 22 21 22 21 18 C21 14 16 10 16 10 C16 10 11 14 11 18Z" fill="#B87333" opacity="0.25" stroke="#B87333" stroke-width="1.5"/>
          <path d="M13 24 L19 24" stroke="#B87333" stroke-width="2" stroke-linecap="round"/>
          <path d="M14.5 27 L17.5 27" stroke="#B87333" stroke-width="2" stroke-linecap="round"/>
        </svg>
      </div>
      <h3>Keeps Cold Longer</h3>
      <p>Copper's thermal properties keep your Moscow Mule ice cold.</p>
    </div>

    <div class="feature-card">
      <div class="feature-icon">
        <svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M16 5 C10 5 6 9 6 14 C6 20 10 24 16 27 C22 24 26 20 26 14 C26 9 22 5 16 5Z" stroke="#B87333" stroke-width="2" fill="#B87333" opacity="0.15"/>
          <path d="M12 16 L15 19 L21 13" stroke="#B87333" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <h3>Naturally Antimicrobial</h3>
      <p>Copper naturally inhibits bacterial growth for a cleaner sip.</p>
    </div>

  </div>
</section>
```

**Step 2: Add CSS for features (append inside `<style>`)**

```css
/* FEATURES */
.features {
  padding: 96px 24px;
  max-width: 1100px;
  margin: 0 auto;
}
.features-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
}
.feature-card {
  background: var(--subtle);
  border-radius: 12px;
  padding: 36px 28px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.feature-icon {
  width: 52px;
  height: 52px;
  background: var(--bg);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.feature-card h3 {
  font-family: var(--ff-serif);
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text);
}
.feature-card p {
  font-size: 0.9375rem;
  color: #6B4226;
  line-height: 1.65;
}
```

**Step 3: Verify features grid renders correctly in browser**

Refresh http://localhost:8080 — should see 3 beige cards with icons, headings, descriptions

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add features section with 3 benefit cards"
```

---

### Task 4: Build the CTA footer section

**Files:**
- Modify: `index.html` — add CTA section + footer after features, add CSS

**Step 1: Add CTA + footer HTML after features `</section>`**

```html
<!-- CTA BAND -->
<section class="cta-band">
  <h2>Ready to elevate your drink?</h2>
  <p>Join thousands who've made the switch to copper.</p>
  <a href="#" class="btn-outline">Shop Now</a>
</section>

<!-- FOOTER -->
<footer>
  <span class="brand">COPPR</span>
  <span>© 2026 COPPR. All rights reserved.</span>
</footer>
```

**Step 2: Add CSS for CTA band and footer (append inside `<style>`)**

```css
/* CTA BAND */
.cta-band {
  background: var(--cta-band);
  padding: 96px 24px;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}
.cta-band h2 {
  font-family: var(--ff-serif);
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 700;
  color: var(--text);
  max-width: 500px;
}
.cta-band p {
  font-size: 1rem;
  color: #6B4226;
}
.btn-outline {
  display: inline-block;
  border: 2px solid var(--copper);
  color: var(--copper);
  text-decoration: none;
  padding: 13px 34px;
  border-radius: 4px;
  font-size: 0.875rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  transition: background 0.2s, color 0.2s;
}
.btn-outline:hover { background: var(--copper); color: #FAF6F0; }

/* FOOTER */
footer {
  background: var(--text);
  color: var(--subtle);
  padding: 28px 48px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.8125rem;
}
footer .brand { color: var(--copper); font-family: var(--ff-serif); font-size: 1rem; font-weight: 700; letter-spacing: 0.12em; }
```

**Step 3: Verify full page looks correct in browser**

Refresh http://localhost:8080 — should see complete 3-section page: hero → features → CTA band → dark footer

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add CTA band and footer section"
```

---

### Task 5: Push to Figma

**Files:**
- No file changes — use MCP tool

**Step 1: Ensure local server is running**

```bash
# If not already running:
python3 -m http.server 8080 &
```

Verify: `curl -s http://localhost:8080 | head -5` should return HTML

**Step 2: Use `generate_figma_design` MCP tool**

Call the tool with:
- URL: `http://localhost:8080`
- outputMode: `newFile`
- fileName: `Copper Mug Landing Page`

**Step 3: Poll until status is `completed`**

Call `generate_figma_design` with the returned `captureId` every 5 seconds until status = `completed`. The response will include a Figma file URL.

**Step 4: Stop the local server**

```bash
kill %1
```

**Step 5: Final commit**

```bash
git add .
git commit -m "docs: complete copper mug landing page — pushed to Figma"
```
