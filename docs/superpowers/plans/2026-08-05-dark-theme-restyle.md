# FG Mapa de Trocas — Dark Theme Restyle Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Restyle FG Mapa de Trocas' entire visual surface (header, navigation, forms, cards, results grid, scanner tab, PWA chrome) from its current light theme to the dark "flat editorial" design system already used by the sibling FGT site (fgt-cmd.github.io/FG-Higiene-do-Sono), with zero changes to functionality, data, or JS logic.

**Architecture:** Everything stays in the single `index.html` file (no build step, no new dependencies). Work proceeds in dependency order: first the new CSS custom properties + the header/nav markup that consumes them (Task 1), then every remaining component's CSS (Task 2), then PWA chrome metadata (Task 3), then a full visual + functional regression pass (Task 4). No JS function is touched in this plan — only `<style>` rules, two small HTML blocks (header, tab nav), two inline `style="..."` attributes, and `manifest.json`.

**Tech Stack:** Vanilla HTML/CSS (no JS changes), existing Google Fonts (`DM Serif Display`, `Manrope` — already loaded), Playwright (already installed in this environment from prior sessions) for the manual regression pass.

## Global Constraints

- No build tools, no bundler, no new npm packages, no new CDN dependencies.
- Single `index.html` file — do not split into separate `.js`/`.css` files.
- All UI copy stays in Portuguese (pt-BR).
- Must keep working offline via the existing service worker (`service-worker.js`) — do not modify it or its cached URL list; this plan changes only content already inside the cached `index.html`/`manifest.json`.
- No automated test framework — verification is manual, in-browser. Serve the app via `python3 -m http.server` (not `file://`).
- **This is a pure visual reskin.** No task in this plan may change `DATABASE`, `taco-raw.json`, any calculation function, any event handler logic, or any element's `id` (JS reads elements by id — changing an id breaks the app). Only CSS values/selectors, the header/nav HTML structure, two inline style attributes, and PWA metadata may change.
- Design source of truth: `docs/superpowers/specs/2026-08-05-dark-theme-restyle-design.md` — every color/spacing value in this plan is copied from that spec's token table.

---

## Task 1: New design tokens, header, and tab navigation

**Files:**
- Modify: `index.html` (`:root` block, currently lines 19–41; `.hero*`/`.tabs*`/`.tab-btn*` CSS rules, currently lines 55–118; header/tabs HTML markup, currently lines 450–464)

**Interfaces:**
- Produces: new CSS custom properties consumed by Task 2 — `--bg`, `--surface`, `--surface2`, `--line`, `--text`, `--muted`, `--muted2`, `--pink-soft`, `--pink-line`, `--green-bg`, `--green-line`, `--red-bg`, `--red-line`. Task 2 must not redefine these; it only adds to/edits the rest of `:root` (removing the now-unused old variables) and uses these same names.
- Produces: `.site-header`, `.head-inner`, `.wordmark` markup pattern — not consumed elsewhere, but keep the class names exactly as given since Task 4's regression pass checks for them.
- Consumes: nothing from other tasks.

This task is self-contained and independently verifiable: after it, the header and tab bar look correct in dark mode even though the page body below still looks like the old light theme (Task 2 fixes that). This is expected and fine as an intermediate state — the old variables (`--white`, `--gray-*`, `--black`, `--pink-light`, `--pink-glow`, `--shadow`, `--shadow-lg`) are untouched by this task, so nothing below the header breaks.

- [ ] **Step 1: Add the new design tokens to `:root`**

Find the `:root` block (starts with `:root {` around line 19). Add these new properties immediately before the closing `}` of that block (do not remove or change any existing property yet — that happens in Task 2):

```css
  --bg: #0D0D0D;
  --surface: #151515;
  --surface2: #1B1B1B;
  --line: #292929;
  --text: #F4F4F4;
  --muted: #9A9A9A;
  --muted2: #6C6C6C;
  --pink-soft: rgba(233,30,144,.12);
  --pink-line: rgba(233,30,144,.35);
  --green-bg: rgba(62,207,127,.10);
  --green-line: rgba(62,207,127,.30);
  --red-bg: rgba(240,97,109,.09);
  --red-line: rgba(240,97,109,.28);
```

(`--green: #22c55e;` and `--red: #ef4444;` already exist in `:root` — leave them for now, Task 2 updates their values alongside removing the old grays.)

- [ ] **Step 2: Replace the `/* ===== HERO ===== */` CSS block with the new header CSS**

Find and delete this entire block (from `/* ===== HERO ===== */` through the `.hero-sub { ... }` rule, currently lines 55–92):

```css
/* ===== HERO ===== */
.hero {
  background: linear-gradient(135deg, #000 0%, #1a0a12 50%, #000 100%);
  padding: 2rem 1.5rem 1rem;
  text-align:center;
  position:relative;
  overflow:hidden;
}
.hero::before {
  content:'';
  position:absolute;
  top:-50%;left:-50%;width:200%;height:200%;
  background: radial-gradient(circle at 60% 40%, rgba(233,30,144,0.15) 0%, transparent 60%);
  animation: heroGlow 8s ease-in-out infinite alternate;
}
@keyframes heroGlow {
  0% { transform:translate(0,0) scale(1); }
  100% { transform:translate(-5%,5%) scale(1.1); }
}
.hero-content { position:relative; z-index:1; }
.hero-brand {
  display:inline-flex; align-items:center; gap:8px;
  background:rgba(233,30,144,0.15); border:1px solid rgba(233,30,144,0.3);
  padding:6px 16px; border-radius:30px;
  font-size:0.75rem; font-weight:700; letter-spacing:3px;
  color:var(--pink); text-transform:uppercase;
  margin-bottom:1.5rem;
}
.hero h1 {
  font-family:'DM Serif Display',serif;
  font-size:2.8rem; font-weight:400; color:var(--white);
  line-height:1.1; margin-bottom:0.3rem;
}
.hero h1 span { color:var(--pink); }
.hero-sub {
  color:var(--gray-400); font-size:0.85rem; font-weight:500;
  letter-spacing:1px;
}
```

Replace it with:

```css
/* ===== SITE HEADER ===== */
.site-header {
  position:sticky; top:0; z-index:100;
  background:rgba(13,13,13,0.85);
  backdrop-filter:blur(14px); -webkit-backdrop-filter:blur(14px);
  border-bottom:1px solid var(--line);
}
.head-inner { max-width:700px; margin:0 auto; padding:14px 20px 12px; }
.wordmark { display:flex; align-items:baseline; gap:8px; margin-bottom:8px; }
.wordmark .fgt {
  font-family:'DM Serif Display',serif; font-size:1.3rem;
  color:var(--pink); letter-spacing:0.5px;
}
.wordmark .sub {
  font-size:0.62rem; letter-spacing:0.24em; text-transform:uppercase;
  color:var(--muted2); font-weight:700;
}
.site-header h1 {
  font-family:'DM Serif Display',serif; font-weight:400;
  font-size:1.9rem; line-height:1.1; margin-bottom:4px; color:var(--text);
}
.tagline { color:var(--muted); font-size:0.85rem; margin-bottom:12px; }
```

- [ ] **Step 3: Replace the `/* ===== TABS ===== */` CSS block with pill-style tab nav**

Find and delete this block (currently lines 94–118):

```css
/* ===== TABS ===== */
.tabs-container {
  position:sticky; top:0; z-index:100;
  background:var(--white);
  border-bottom:1px solid var(--gray-100);
  box-shadow:0 2px 12px rgba(0,0,0,0.04);
}
.tabs {
  display:flex; max-width:700px; margin:0 auto;
  overflow-x:auto; scrollbar-width:none;
}
.tabs::-webkit-scrollbar { display:none; }
.tab-btn {
  flex:1; padding:14px 12px;
  background:none; border:none; border-bottom:3px solid transparent;
  font-family:'Manrope',sans-serif;
  font-size:0.85rem; font-weight:600; color:var(--gray-400);
  cursor:pointer; transition:all 0.3s;
  white-space:nowrap; text-align:center;
  min-height:44px;
}
.tab-btn:hover { color:var(--gray-900); }
.tab-btn.active {
  color:var(--pink); border-bottom-color:var(--pink);
}
```

Replace it with:

```css
/* ===== TABS ===== */
.tabs { display:flex; gap:8px; overflow-x:auto; scrollbar-width:none; padding-top:2px; }
.tabs::-webkit-scrollbar { display:none; }
.tab-btn {
  flex:0 0 auto; padding:8px 16px; border-radius:999px;
  background:var(--surface); border:1px solid var(--line);
  font-family:'Manrope',sans-serif;
  font-size:0.82rem; font-weight:600; color:var(--muted);
  cursor:pointer; transition:all 0.2s;
  white-space:nowrap; text-align:center;
  min-height:44px;
}
.tab-btn:hover { color:var(--text); border-color:var(--muted2); }
.tab-btn.active { background:var(--pink); border-color:var(--pink); color:var(--text); }
```

(Note: `.tabs-container` as a CSS rule is intentionally gone — the new header itself is the sticky element now, so the wrapper div around `.tabs` no longer needs its own sticky/background/shadow styling. Step 4 keeps the `.tabs-container` *div* in the HTML as a plain wrapper, just with no CSS rule targeting it, which is valid — an element with no matching CSS rule just uses normal in-flow block behavior.)

- [ ] **Step 4: Replace the header/tabs HTML markup**

Find this block (currently right after `<body>`, lines 450–464):

```html
<!-- ===== HERO ===== -->
<div class="hero">
  <div class="hero-content">
    <div class="hero-brand">FG SQUAD — Mapa de Trocas</div>
    <h1>FG Mapa<br><span>de Trocas</span></h1>
  </div>
</div>

<!-- ===== TABS ===== -->
<div class="tabs-container">
  <div class="tabs">
    <button class="tab-btn active" data-tab="trocas" onclick="switchTab('trocas', this)">🔄 Trocas Alimentares</button>
    <button class="tab-btn" data-tab="scanner" onclick="switchTab('scanner', this)">📷 Escanear Produto</button>
  </div>
</div>
```

Replace it with:

```html
<!-- ===== SITE HEADER ===== -->
<header class="site-header">
  <div class="head-inner">
    <div class="wordmark"><span class="fgt">FGT</span><span class="sub">Mapa de Trocas</span></div>
    <h1>Mapa de Trocas</h1>
    <p class="tagline">Substitua alimentos sem perder suas macros.</p>
    <div class="tabs-container">
      <div class="tabs">
        <button class="tab-btn active" data-tab="trocas" onclick="switchTab('trocas', this)">🔄 Trocas Alimentares</button>
        <button class="tab-btn" data-tab="scanner" onclick="switchTab('scanner', this)">📷 Escanear Produto</button>
      </div>
    </div>
  </div>
</header>
```

(The two `<button>` elements are byte-for-byte unchanged — same `onclick`, same `data-tab`, same classes — so `switchTab()` and every other JS function keep working exactly as before. Only the surrounding wrapper structure changed.)

- [ ] **Step 5: Manual verification**

Serve the app:

```bash
cd "Projetos GitHub/FG-Mapa-de-Trocas-" && python3 -m http.server 8000
```

Open `http://localhost:8000` (or drive it with Playwright, already set up in this environment from prior sessions — `node_modules/playwright` is cached under a prior session's scratchpad if you want to reuse it, or `npx --yes playwright` resolves from the local package cache).

1. The header shows a small pink "FGT" wordmark, "MAPA DE TROCAS" small-caps subtitle, "Mapa de Trocas" serif title, and the tagline — all on a near-black translucent/blurred background.
2. Below the tagline, two pill-shaped tab buttons: "🔄 Trocas Alimentares" (solid pink, active) and "📷 Escanear Produto" (dark outline, inactive).
3. Scroll the page down — the header stays fixed at the top with a blur effect over the content scrolling underneath it (the rest of the page still looks like the OLD light theme below the header — expected at this point in the plan).
4. Click "📷 Escanear Produto" — the pink pill moves to that button, the other becomes the outline style, and the scanner tab content shows (functionality unchanged). Click back to "🔄 Trocas Alimentares" — same check.
5. DevTools console: zero errors.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: new dark-theme header and pill-style tab navigation"
```

---

## Task 2: Dark-theme CSS for every remaining component

**Files:**
- Modify: `index.html` (remainder of the `<style>` block: `:root` cleanup, `.container`, `.card*`, `.step-label`/`.step-num`, forms/inputs, `.food-combobox`/`.food-search-*`, `.filter-*`, `.history-*`, `.btn*`, `.scanner-info`, `#reader*`, `.scanned-product`/`.product-*`, `.original-food-display`/`.macro*`/`.food-type-badge`, `.results-*`/`.substitution-*`/`.diff-*`, `.empty-state`, `.loading`/`.spinner`/`.success-message`/`.error-message`, `.barcode-input-group`, the two responsive `@media` blocks — everything in the original file between the old `.container` rule, currently line 121, and the closing `</style>`, currently line 446); two inline `style="..."` attributes in the HTML body (currently lines 542 and 565); the `body` base rule (currently lines 46–53).

**Interfaces:**
- Consumes: the 13 new tokens from Task 1 (`--bg`, `--surface`, `--surface2`, `--line`, `--text`, `--muted`, `--muted2`, `--pink-soft`, `--pink-line`, `--green-bg`, `--green-line`, `--red-bg`, `--red-line`), plus the unchanged `--pink`, `--pink-dark`, `--radius`, `--radius-sm`.
- Produces: nothing new consumed by later tasks — this is the last CSS task. After this task, no CSS rule anywhere in the file references `--black`, `--gray-900`, `--gray-800`, `--gray-700`, `--gray-600`, `--gray-400`, `--gray-200`, `--gray-100`, `--gray-50`, `--white`, `--pink-light`, or `--pink-glow` (all removed from `:root` in Step 1 of this task, since nothing uses them anymore after this task's other steps).

This task is one coherent unit rather than several small ones: every rule below reads from the same shared `:root`, and a reviewer cannot meaningfully approve "chips" while rejecting "cards" — they're the same kind of mechanical token substitution, verified together with one full-page visual pass.

- [ ] **Step 1: Update `body` and finish `:root`**

Find:

```css
body {
  font-family:'Manrope',sans-serif;
  background:var(--gray-50);
  color:var(--gray-900);
  line-height:1.6;
  min-height:100vh;
  -webkit-font-smoothing:antialiased;
}
```

Replace with:

```css
body {
  font-family:'Manrope',sans-serif;
  background:var(--bg);
  color:var(--text);
  line-height:1.6;
  min-height:100vh;
  -webkit-font-smoothing:antialiased;
}
```

Then, in `:root`, replace the entire block (all properties, including the ones Task 1 added — this step supersedes them with their final form alongside removing the old light-theme ones) with:

```css
:root {
  --pink: #E91E90;
  --pink-dark: #C41675;
  --pink-soft: rgba(233,30,144,.12);
  --pink-line: rgba(233,30,144,.35);
  --bg: #0D0D0D;
  --surface: #151515;
  --surface2: #1B1B1B;
  --line: #292929;
  --text: #F4F4F4;
  --muted: #9A9A9A;
  --muted2: #6C6C6C;
  --green: #3ECf7f;
  --green-bg: rgba(62,207,127,.10);
  --green-line: rgba(62,207,127,.30);
  --red: #F0616D;
  --red-bg: rgba(240,97,109,.09);
  --red-line: rgba(240,97,109,.28);
  --blue: #3b82f6;
  --radius: 16px;
  --radius-sm: 10px;
  --shadow: none;
  --shadow-lg: 0 8px 24px rgba(0,0,0,0.5);
}
```

- [ ] **Step 2: Container, cards, step labels**

Find:

```css
/* ===== CONTAINER ===== */
.container { max-width:700px; margin:0 auto; padding:1.5rem; }

/* ===== CARDS ===== */
.card {
  background:var(--white); border-radius:var(--radius);
  padding:2rem; margin-bottom:1.5rem;
  box-shadow:var(--shadow);
}
.card-title {
  font-family:'DM Serif Display',serif;
  font-size:1.6rem; color:var(--gray-900);
  margin-bottom:0.5rem;
  display:flex; align-items:center; gap:8px;
}
.card-title::before {
  content:''; width:4px; height:28px;
  background:var(--pink); border-radius:2px;
}
.card-desc {
  color:var(--gray-600); font-size:0.9rem;
  margin-bottom:1.5rem; line-height:1.7;
}

/* ===== STEP LABELS ===== */
.step-label {
  display:inline-flex; align-items:center; gap:8px;
  font-size:0.8rem; font-weight:700; color:var(--pink);
  text-transform:uppercase; letter-spacing:1px;
  margin-bottom:12px;
}
.step-num {
  width:24px; height:24px; border-radius:50%;
  background:var(--pink); color:var(--white);
  display:inline-flex; align-items:center; justify-content:center;
  font-size:0.7rem;
}
```

Replace with:

```css
/* ===== CONTAINER ===== */
.container { max-width:700px; margin:0 auto; padding:1.5rem; }

/* ===== CARDS ===== */
.card {
  background:var(--surface); border:1px solid var(--line); border-radius:var(--radius);
  padding:2rem; margin-bottom:1.5rem;
  box-shadow:var(--shadow);
}
.card-title {
  font-family:'DM Serif Display',serif;
  font-size:1.6rem; color:var(--text);
  margin-bottom:0.5rem;
  display:flex; align-items:center; gap:8px;
}
.card-title::before {
  content:''; width:4px; height:28px;
  background:var(--pink); border-radius:2px;
}
.card-desc {
  color:var(--muted); font-size:0.9rem;
  margin-bottom:1.5rem; line-height:1.7;
}

/* ===== STEP LABELS ===== */
.step-label {
  display:inline-flex; align-items:center; gap:8px;
  font-size:0.8rem; font-weight:700; color:var(--pink);
  text-transform:uppercase; letter-spacing:1px;
  margin-bottom:12px;
}
.step-num {
  width:24px; height:24px; border-radius:50%;
  background:var(--pink); color:var(--text);
  display:inline-flex; align-items:center; justify-content:center;
  font-size:0.7rem;
}
```

- [ ] **Step 3: Forms and inputs**

Find:

```css
/* ===== FORMS ===== */
.form-group { margin-bottom:1rem; }
.form-group label {
  display:block; font-weight:600; font-size:0.85rem;
  color:var(--gray-600); margin-bottom:6px;
}
input, select, textarea {
  width:100%; padding:12px 14px;
  border:2px solid var(--gray-100); border-radius:var(--radius-sm);
  font-family:'Manrope',sans-serif; font-size:1rem;
  background:var(--white); transition:all 0.3s;
  min-height:44px;
}
input:focus, select:focus, textarea:focus {
  outline:none; border-color:var(--pink);
  box-shadow:0 0 0 3px var(--pink-glow);
}
textarea { resize:vertical; min-height:80px; }

.input-grid {
  display:grid; gap:1rem;
  grid-template-columns:2fr 1fr 1fr;
  margin-bottom:1rem;
}

.unit-helper {
  font-size:0.8rem; color:var(--pink); margin-top:4px; font-weight:600;
}
```

Replace with:

```css
/* ===== FORMS ===== */
.form-group { margin-bottom:1rem; }
.form-group label {
  display:block; font-weight:600; font-size:0.85rem;
  color:var(--muted); margin-bottom:6px;
}
input, select, textarea {
  width:100%; padding:12px 14px;
  border:1px solid var(--line); border-radius:var(--radius-sm);
  font-family:'Manrope',sans-serif; font-size:1rem;
  background:var(--surface2); color:var(--text); transition:all 0.3s;
  min-height:44px;
}
input:focus, select:focus, textarea:focus {
  outline:none; border-color:var(--pink);
  box-shadow:0 0 0 3px var(--pink-line);
}
textarea { resize:vertical; min-height:80px; }

.input-grid {
  display:grid; gap:1rem;
  grid-template-columns:2fr 1fr 1fr;
  margin-bottom:1rem;
}

.unit-helper {
  font-size:0.8rem; color:var(--pink); margin-top:4px; font-weight:600;
}
```

(Added `color:var(--text)` to the shared `input, select, textarea` rule — the old rule had no explicit text color because black-on-white was the browser default; on a dark surface the default text color would be wrong, so this must be explicit.)

- [ ] **Step 4: Food combobox**

Find:

```css
/* ===== FOOD COMBOBOX ===== */
.food-combobox { position:relative; }
.food-search-list {
  display:none; position:absolute; left:0; right:0; top:calc(100% + 4px);
  background:var(--white); border:2px solid var(--pink); border-radius:var(--radius-sm);
  box-shadow:var(--shadow-lg); list-style:none; max-height:280px; overflow-y:auto;
  z-index:200;
}
.food-search-list.show { display:block; }
.food-search-item {
  padding:10px 14px; cursor:pointer; display:flex; justify-content:space-between;
  align-items:center; gap:8px; border-bottom:1px solid var(--gray-100);
}
.food-search-item:last-child { border-bottom:none; }
.food-search-item.highlighted, .food-search-item:hover { background:var(--pink-light); }
.food-search-name { font-weight:600; font-size:0.9rem; color:var(--gray-900); }
.food-search-group { font-size:0.7rem; color:var(--pink); text-transform:uppercase; letter-spacing:0.5px; white-space:nowrap; }
```

Replace with:

```css
/* ===== FOOD COMBOBOX ===== */
.food-combobox { position:relative; }
.food-search-list {
  display:none; position:absolute; left:0; right:0; top:calc(100% + 4px);
  background:var(--surface); border:1px solid var(--line); border-radius:var(--radius-sm);
  box-shadow:var(--shadow-lg); list-style:none; max-height:280px; overflow-y:auto;
  z-index:200;
}
.food-search-list.show { display:block; }
.food-search-item {
  padding:10px 14px; cursor:pointer; display:flex; justify-content:space-between;
  align-items:center; gap:8px; border-bottom:1px solid var(--line);
}
.food-search-item:last-child { border-bottom:none; }
.food-search-item.highlighted, .food-search-item:hover { background:var(--pink-soft); }
.food-search-name { font-weight:600; font-size:0.9rem; color:var(--text); }
.food-search-group { font-size:0.7rem; color:var(--pink); text-transform:uppercase; letter-spacing:0.5px; white-space:nowrap; }
```

(The dropdown's border changed from a thick 2px pink border to the flat editorial's thin neutral `--line` border, matching the "no decorative accent border" pattern approved in the calculator-card mockup — the `box-shadow:var(--shadow-lg)` now provides dark-mode elevation instead.)

- [ ] **Step 5: Filter chips and history chips**

Find:

```css
/* ===== FILTER CHIPS ===== */
.filter-section { margin-bottom:1.5rem; }
.filter-label {
  font-size:0.85rem; font-weight:600; color:var(--gray-600);
  margin-bottom:8px;
}
.filter-chips { display:flex; flex-wrap:wrap; gap:8px; }
.filter-chip {
  padding:8px 14px; border-radius:20px;
  border:2px solid var(--gray-100); background:var(--white);
  font-family:'Manrope',sans-serif; font-size:0.8rem; font-weight:600;
  color:var(--gray-600); cursor:pointer; transition:all 0.2s;
}
.filter-chip:hover { border-color:var(--pink); color:var(--pink); }
.filter-chip.active {
  background:var(--pink); color:var(--white);
  border-color:var(--pink);
}

/* ===== HISTORY ===== */
.history-panel { margin-bottom:1.5rem; }
.history-label {
  font-size:0.85rem; font-weight:600; color:var(--gray-600); margin-bottom:8px;
}
.history-list { display:flex; flex-wrap:wrap; gap:8px; }
.history-chip {
  padding:8px 14px; border-radius:20px; border:2px solid var(--gray-100);
  background:var(--white); font-family:'Manrope',sans-serif; font-size:0.8rem;
  font-weight:600; color:var(--gray-600); cursor:pointer; transition:all 0.2s;
  min-height:44px;
}
.history-chip:hover { border-color:var(--pink); color:var(--pink); }
```

Replace with:

```css
/* ===== FILTER CHIPS ===== */
.filter-section { margin-bottom:1.5rem; }
.filter-label {
  font-size:0.68rem; font-weight:800; color:var(--pink);
  text-transform:uppercase; letter-spacing:0.12em;
  margin-bottom:8px;
}
.filter-chips { display:flex; flex-wrap:wrap; gap:8px; }
.filter-chip {
  padding:8px 14px; border-radius:999px;
  border:1px solid var(--line); background:var(--surface);
  font-family:'Manrope',sans-serif; font-size:0.8rem; font-weight:600;
  color:var(--muted); cursor:pointer; transition:all 0.2s;
}
.filter-chip:hover { border-color:var(--pink); color:var(--pink); }
.filter-chip.active {
  background:var(--pink); color:var(--text);
  border-color:var(--pink);
}

/* ===== HISTORY ===== */
.history-panel { margin-bottom:1.5rem; }
.history-label {
  font-size:0.68rem; font-weight:800; color:var(--pink);
  text-transform:uppercase; letter-spacing:0.12em; margin-bottom:8px;
}
.history-list { display:flex; flex-wrap:wrap; gap:8px; }
.history-chip {
  padding:8px 14px; border-radius:999px; border:1px solid var(--line);
  background:var(--surface); font-family:'Manrope',sans-serif; font-size:0.8rem;
  font-weight:600; color:var(--muted); cursor:pointer; transition:all 0.2s;
  min-height:44px;
}
.history-chip:hover { border-color:var(--pink); color:var(--pink); }
```

(`.filter-label` and `.history-label` switched to the reference's "eyebrow" label pattern — small, bold, uppercase, pink, wide letter-spacing — matching the design spec's explicit instruction for the history label, applied consistently to the filter label too since they're the same kind of section caption.)

- [ ] **Step 6: Buttons**

Find:

```css
/* ===== BUTTONS ===== */
.btn {
  padding:14px 28px; border:none; border-radius:var(--radius-sm);
  font-family:'Manrope',sans-serif; font-size:1rem; font-weight:700;
  cursor:pointer; transition:all 0.3s;
  display:inline-flex; align-items:center; justify-content:center; gap:8px;
  min-height:44px; -webkit-tap-highlight-color:transparent;
}
.btn-primary {
  background:var(--pink); color:var(--white);
  box-shadow:0 4px 16px rgba(233,30,144,0.3);
  width:100%;
}
.btn-primary:hover {
  background:var(--pink-dark);
  transform:translateY(-2px);
  box-shadow:0 6px 20px rgba(233,30,144,0.4);
}
.btn-secondary {
  background:var(--gray-900); color:var(--white);
  width:100%;
}
.btn-secondary:hover { background:var(--gray-700); }
.btn-outline {
  background:transparent; color:var(--pink);
  border:2px solid var(--pink); width:100%;
}
```

Replace with:

```css
/* ===== BUTTONS ===== */
.btn {
  padding:14px 28px; border:none; border-radius:var(--radius-sm);
  font-family:'Manrope',sans-serif; font-size:1rem; font-weight:700;
  cursor:pointer; transition:all 0.2s;
  display:inline-flex; align-items:center; justify-content:center; gap:8px;
  min-height:44px; -webkit-tap-highlight-color:transparent;
}
.btn-primary {
  background:var(--pink); color:var(--text);
  width:100%;
}
.btn-primary:hover { background:var(--pink-dark); }
.btn-secondary {
  background:var(--surface2); color:var(--text); border:1px solid var(--line);
  width:100%;
}
.btn-secondary:hover { background:var(--line); }
.btn-outline {
  background:transparent; color:var(--pink);
  border:1px solid var(--pink); width:100%;
}
```

(Removed the pink glow `box-shadow` and the `translateY` lift on `.btn-primary:hover` — flat editorial per the approved mockup. `.btn-secondary` now has a visible border since it no longer gets contrast for free from a light-vs-white background difference.)

- [ ] **Step 7: Scanner info box and camera widget**

Find:

```css
/* ===== SCANNER ===== */
.scanner-info {
  background:var(--pink-light); padding:1.2rem;
  border-radius:var(--radius-sm); margin-bottom:1.5rem;
  border-left:4px solid var(--pink);
}
.scanner-info h4 { color:var(--pink); font-size:1rem; margin-bottom:4px; }
.scanner-info p { color:var(--gray-600); font-size:0.9rem; }

#reader {
  max-width:500px; margin:0 auto 1.5rem;
  border-radius:12px; overflow:hidden;
  box-shadow:0 4px 20px rgba(0,0,0,0.2);
  border:3px solid var(--pink);
}
#reader__dashboard_section { background:var(--gray-50); padding:1rem; }
#reader__dashboard_section button {
  background:var(--pink) !important; color:white !important;
  border:none !important; padding:0.75rem 1.5rem !important;
  border-radius:8px !important; font-weight:600 !important;
  margin:0.5rem !important;
}
```

Replace with:

```css
/* ===== SCANNER ===== */
.scanner-info {
  background:var(--pink-soft); padding:1.2rem;
  border-radius:var(--radius-sm); margin-bottom:1.5rem;
  border-left:4px solid var(--pink);
}
.scanner-info h4 { color:var(--pink); font-size:1rem; margin-bottom:4px; }
.scanner-info p { color:var(--muted); font-size:0.9rem; }

#reader {
  max-width:500px; margin:0 auto 1.5rem;
  border-radius:12px; overflow:hidden;
  box-shadow:none;
  border:1px solid var(--pink);
}
#reader__dashboard_section { background:var(--surface2); padding:1rem; }
#reader__dashboard_section button {
  background:var(--pink) !important; color:white !important;
  border:none !important; padding:0.75rem 1.5rem !important;
  border-radius:8px !important; font-weight:600 !important;
  margin:0.5rem !important;
}
```

- [ ] **Step 8: Scanned product card**

Find:

```css
/* ===== SCANNED PRODUCT ===== */
.scanned-product {
  background:var(--white); border:2px solid var(--pink);
  border-radius:var(--radius); padding:1.5rem;
  margin-top:1.5rem; display:none;
  animation:slideIn 0.4s ease;
}
.scanned-product.show { display:block; }
@keyframes slideIn {
  from { opacity:0; transform:translateY(20px); }
  to { opacity:1; transform:translateY(0); }
}
.product-header { display:flex; gap:1rem; align-items:start; margin-bottom:1rem; }
.product-image {
  width:80px; height:80px; object-fit:contain;
  border-radius:8px; background:var(--gray-50); padding:4px;
}
.product-name { font-size:1.1rem; font-weight:700; color:var(--gray-900); }
.product-brand { color:var(--gray-400); font-size:0.9rem; }
.product-barcode {
  display:inline-block; background:var(--gray-50);
  padding:2px 8px; border-radius:4px;
  font-size:0.8rem; font-family:monospace; color:var(--pink);
}
.product-macros {
  display:grid; grid-template-columns:repeat(4,1fr);
  gap:0.75rem; margin:1rem 0;
}
.product-macro {
  background:var(--gray-50); padding:0.75rem;
  border-radius:8px; text-align:center;
}
.product-macro-value { font-size:1.3rem; font-weight:700; color:var(--pink); display:block; }
.product-macro-label { font-size:0.7rem; color:var(--gray-400); text-transform:uppercase; }
.product-actions { display:flex; gap:0.75rem; margin-top:1rem; }
```

Replace with:

```css
/* ===== SCANNED PRODUCT ===== */
.scanned-product {
  background:var(--surface); border:1px solid var(--pink);
  border-radius:var(--radius); padding:1.5rem;
  margin-top:1.5rem; display:none;
  animation:slideIn 0.4s ease;
}
.scanned-product.show { display:block; }
@keyframes slideIn {
  from { opacity:0; transform:translateY(20px); }
  to { opacity:1; transform:translateY(0); }
}
.product-header { display:flex; gap:1rem; align-items:start; margin-bottom:1rem; }
.product-image {
  width:80px; height:80px; object-fit:contain;
  border-radius:8px; background:var(--surface2); padding:4px;
}
.product-name { font-size:1.1rem; font-weight:700; color:var(--text); }
.product-brand { color:var(--muted); font-size:0.9rem; }
.product-barcode {
  display:inline-block; background:var(--surface2);
  padding:2px 8px; border-radius:4px;
  font-size:0.8rem; font-family:monospace; color:var(--pink);
}
.product-macros {
  display:grid; grid-template-columns:repeat(4,1fr);
  gap:0.75rem; margin:1rem 0;
}
.product-macro {
  background:var(--surface2); padding:0.75rem;
  border-radius:8px; text-align:center;
}
.product-macro-value { font-size:1.3rem; font-weight:700; color:var(--pink); display:block; }
.product-macro-label { font-size:0.7rem; color:var(--muted2); text-transform:uppercase; }
.product-actions { display:flex; gap:0.75rem; margin-top:1rem; }
```

- [ ] **Step 9: Original food display**

Find:

```css
/* ===== ORIGINAL FOOD DISPLAY ===== */
.original-food-display {
  background:linear-gradient(135deg, var(--pink) 0%, var(--pink-dark) 100%);
  padding:1.5rem; border-radius:var(--radius);
  color:var(--white); display:none;
}
.original-food-display h3 { font-size:1.3rem; margin-bottom:4px; }
.food-type-badge {
  display:inline-block; padding:4px 12px;
  background:rgba(255,255,255,0.2); border-radius:20px;
  font-size:0.8rem; font-weight:600; margin-bottom:0.75rem;
}
.macros-display { display:grid; grid-template-columns:repeat(4,1fr); gap:0.75rem; margin-top:0.75rem; }
.macro-box {
  background:rgba(255,255,255,0.15); padding:0.75rem;
  border-radius:8px; text-align:center;
}
.macro-value { font-size:1.5rem; font-weight:700; display:block; }
.macro-label { font-size:0.75rem; opacity:0.9; text-transform:uppercase; }
```

Replace with:

```css
/* ===== ORIGINAL FOOD DISPLAY ===== */
.original-food-display {
  background:var(--surface); border:1px solid var(--pink);
  padding:1.5rem; border-radius:var(--radius);
  color:var(--text); display:none;
}
.original-food-display h3 { font-size:1.3rem; margin-bottom:4px; }
.food-type-badge {
  display:inline-block; padding:4px 12px;
  background:var(--pink-soft); color:var(--pink); border-radius:999px;
  font-size:0.8rem; font-weight:600; margin-bottom:0.75rem;
}
.macros-display { display:grid; grid-template-columns:repeat(4,1fr); gap:0.75rem; margin-top:0.75rem; }
.macro-box {
  background:var(--surface2); padding:0.75rem;
  border-radius:8px; text-align:center;
}
.macro-value { font-size:1.5rem; font-weight:700; display:block; color:var(--text); }
.macro-label { font-size:0.75rem; color:var(--muted2); text-transform:uppercase; }
```

(Per the design spec: "mesmo tratamento de card + macro-box que os cards de substituição, para consistência visual" — this card now uses the same flat `--surface` treatment as every other card, with a pink border as its only visual distinction as the "original food" reference point, instead of the old solid pink gradient block.)

- [ ] **Step 10: Results grid, substitution cards, difference badges**

Find:

```css
/* ===== RESULTS ===== */
.results-section { display:none; }
.results-header {
  background:var(--pink-light); padding:1.2rem;
  border-radius:var(--radius-sm); margin-bottom:1.5rem; text-align:center;
}
.results-header h3 { color:var(--pink-dark); font-size:1.3rem; margin-bottom:4px; }
.results-count { font-size:0.95rem; color:var(--pink); font-weight:600; }
.precision-badge {
  font-size:0.7rem; background:var(--pink);
  color:white; padding:3px 8px; border-radius:10px;
  vertical-align:middle; margin-left:6px;
}
.substitutions-grid {
  display:grid; grid-template-columns:repeat(auto-fill,minmax(300px,1fr)); gap:1rem;
}
.substitution-card {
  background:var(--white); border:2px solid var(--gray-100);
  border-radius:var(--radius-sm); padding:1.25rem;
  transition:all 0.3s;
}
.substitution-card:hover {
  border-color:var(--pink); box-shadow:var(--shadow-lg);
  transform:translateY(-2px);
}
.substitution-name {
  font-weight:700; font-size:1rem; color:var(--gray-900);
  margin-bottom:8px;
}
.substitution-portions { display:flex; flex-wrap:wrap; gap:6px; margin-bottom:8px; }
.portion-badge {
  background:var(--gray-50); padding:4px 10px;
  border-radius:6px; font-size:0.8rem; font-weight:600;
  color:var(--gray-600);
}
.substitution-macros {
  display:grid; grid-template-columns:repeat(4,1fr);
  gap:6px; margin-bottom:8px;
}
.sub-macro {
  background:var(--gray-50); padding:6px;
  border-radius:6px; text-align:center;
}
.sub-macro-value { font-size:0.95rem; font-weight:700; color:var(--gray-900); }
.sub-macro-label { font-size:0.65rem; color:var(--gray-400); text-transform:uppercase; }
.differences { display:flex; flex-wrap:wrap; gap:4px; }
.difference-badge {
  padding:3px 8px; border-radius:4px;
  font-size:0.7rem; font-weight:600;
}
.diff-positive { background:#dcfce7; color:#166534; }
.diff-negative { background:#fef2f2; color:#991b1b; }
.diff-neutral { background:var(--gray-50); color:var(--gray-400); }
```

Replace with:

```css
/* ===== RESULTS ===== */
.results-section { display:none; }
.results-header {
  background:var(--pink-soft); padding:1.2rem;
  border-radius:var(--radius-sm); margin-bottom:1.5rem; text-align:center;
}
.results-header h3 { color:var(--pink); font-size:1.3rem; margin-bottom:4px; }
.results-count { font-size:0.95rem; color:var(--pink); font-weight:600; }
.precision-badge {
  font-size:0.7rem; background:var(--pink);
  color:white; padding:3px 8px; border-radius:10px;
  vertical-align:middle; margin-left:6px;
}
.substitutions-grid {
  display:grid; grid-template-columns:repeat(auto-fill,minmax(300px,1fr)); gap:1rem;
}
.substitution-card {
  background:var(--surface); border:1px solid var(--line);
  border-radius:var(--radius-sm); padding:1.25rem;
  transition:border-color 0.2s;
}
.substitution-card:hover { border-color:var(--pink); }
.substitution-name {
  font-weight:700; font-size:1rem; color:var(--text);
  margin-bottom:8px;
}
.substitution-portions { display:flex; flex-wrap:wrap; gap:6px; margin-bottom:8px; }
.portion-badge {
  background:var(--surface2); padding:4px 10px;
  border-radius:6px; font-size:0.8rem; font-weight:600;
  color:var(--muted);
}
.substitution-macros {
  display:grid; grid-template-columns:repeat(4,1fr);
  gap:6px; margin-bottom:8px;
}
.sub-macro {
  background:var(--surface2); padding:6px;
  border-radius:6px; text-align:center;
}
.sub-macro-value { font-size:0.95rem; font-weight:700; color:var(--text); }
.sub-macro-label { font-size:0.65rem; color:var(--muted2); text-transform:uppercase; }
.differences { display:flex; flex-wrap:wrap; gap:4px; }
.difference-badge {
  padding:3px 8px; border-radius:4px;
  font-size:0.7rem; font-weight:600; border:1px solid transparent;
}
.diff-positive { background:var(--green-bg); color:var(--green); border-color:var(--green-line); }
.diff-negative { background:var(--red-bg); color:var(--red); border-color:var(--red-line); }
.diff-neutral { background:var(--surface2); color:var(--muted); }
```

(`.substitution-card:hover` dropped the `box-shadow`/`transform` lift, keeping only the border-color change — flat editorial, matches the approved results-card mockup.)

- [ ] **Step 11: Empty state, loading/success/error messages**

Find:

```css
/* ===== EMPTY STATE ===== */
.empty-state {
  text-align:center; padding:3rem 1rem; color:var(--gray-400);
}
.empty-icon { font-size:4rem; margin-bottom:0.5rem; }
.empty-state h3 { color:var(--gray-600); margin-bottom:0.25rem; }

/* ===== LOADING / SUCCESS / ERROR ===== */
.loading { text-align:center; padding:2rem; }
.spinner {
  width:36px; height:36px; border:3px solid var(--gray-100);
  border-top:3px solid var(--pink); border-radius:50%;
  animation:spin 0.8s linear infinite; margin:0 auto 0.75rem;
}
@keyframes spin { to { transform:rotate(360deg); } }
.success-message { background:#dcfce7; color:#166534; padding:1rem; border-radius:8px; text-align:center; font-weight:600; }
.error-message { background:#fef2f2; color:#991b1b; padding:1rem; border-radius:8px; text-align:center; font-weight:600; }
```

Replace with:

```css
/* ===== EMPTY STATE ===== */
.empty-state {
  text-align:center; padding:3rem 1rem; color:var(--muted);
}
.empty-icon { font-size:4rem; margin-bottom:0.5rem; }
.empty-state h3 { color:var(--muted); margin-bottom:0.25rem; }

/* ===== LOADING / SUCCESS / ERROR ===== */
.loading { text-align:center; padding:2rem; }
.spinner {
  width:36px; height:36px; border:3px solid var(--line);
  border-top:3px solid var(--pink); border-radius:50%;
  animation:spin 0.8s linear infinite; margin:0 auto 0.75rem;
}
@keyframes spin { to { transform:rotate(360deg); } }
.success-message { background:var(--green-bg); color:var(--green); border:1px solid var(--green-line); padding:1rem; border-radius:8px; text-align:center; font-weight:600; }
.error-message { background:var(--red-bg); color:var(--red); border:1px solid var(--red-line); padding:1rem; border-radius:8px; text-align:center; font-weight:600; }
```

- [ ] **Step 12: Responsive breakpoints**

Find (the two `@media` blocks at the end of the `<style>` block):

```css
/* ===== RESPONSIVE ===== */
@media (max-width:768px) {
  .hero h1 { font-size:2rem; }
  .container { padding:1rem; }
  .card { padding:1.5rem; }
  .input-grid { grid-template-columns:1fr; }
  .macros-display, .product-macros { grid-template-columns:repeat(2,1fr); }
  .substitutions-grid { grid-template-columns:1fr; }
  .product-actions { flex-direction:column; }
  .barcode-input-group { flex-direction:column; }
  .barcode-input-group .btn { width:100%; }
}
@media (max-width:480px) {
  .hero h1 { font-size:1.6rem; }
  .card-title { font-size:1.3rem; }
  .tab-btn { font-size:0.75rem; padding:12px 8px; }
  .macros-display, .product-macros, .substitution-macros { grid-template-columns:repeat(2,1fr); }
}
```

Replace with:

```css
/* ===== RESPONSIVE ===== */
@media (max-width:768px) {
  .site-header h1 { font-size:1.6rem; }
  .container { padding:1rem; }
  .card { padding:1.5rem; }
  .input-grid { grid-template-columns:1fr; }
  .macros-display, .product-macros { grid-template-columns:repeat(2,1fr); }
  .substitutions-grid { grid-template-columns:1fr; }
  .product-actions { flex-direction:column; }
  .barcode-input-group { flex-direction:column; }
  .barcode-input-group .btn { width:100%; }
}
@media (max-width:480px) {
  .site-header h1 { font-size:1.4rem; }
  .card-title { font-size:1.3rem; }
  .tab-btn { font-size:0.75rem; padding:8px 12px; }
  .macros-display, .product-macros, .substitution-macros { grid-template-columns:repeat(2,1fr); }
}
```

(`.hero h1` selectors renamed to `.site-header h1` since Task 1 renamed the element; `.tab-btn` mobile padding adjusted to keep the pill shape instead of the old underline-tab padding.)

- [ ] **Step 13: Fix the two inline `style="..."` attributes**

Find (in the scanner tab's HTML body, currently around line 542):

```html
      <div style="text-align:center; margin-bottom:1rem; color:var(--gray-400); font-size:0.85rem;">— ou —</div>
```

Replace with:

```html
      <div style="text-align:center; margin-bottom:1rem; color:var(--muted); font-size:0.85rem;">— ou —</div>
```

Find (currently around line 565):

```html
        <div id="product-info-box" style="background:var(--pink-light);padding:0.75rem;border-radius:8px;margin-top:0.75rem;font-size:0.85rem;color:var(--pink-dark);border:2px solid var(--pink);text-align:center;">
```

Replace with:

```html
        <div id="product-info-box" style="background:var(--pink-soft);padding:0.75rem;border-radius:8px;margin-top:0.75rem;font-size:0.85rem;color:var(--pink);border:1px solid var(--pink);text-align:center;">
```

- [ ] **Step 14: Verify no old variable names remain**

Run:

```bash
cd "Projetos GitHub/FG-Mapa-de-Trocas-"
grep -noE "var\(--(black|gray-[0-9]+|white|pink-light|pink-glow)\)" index.html
```

Expected: no output (zero matches). If anything prints, find and fix that remaining usage before continuing — it means a rule referencing a now-deleted variable was missed.

- [ ] **Step 15: Manual verification**

Serve the app (`python3 -m http.server 8000`) and reload.

1. Full page now reads as dark theme end-to-end: header, calculator card, inputs, filter chips all consistent.
2. Search a food (e.g. "frango"), confirm the dropdown is dark with visible text, hover/highlight shows a subtle pink tint.
3. Select a food, calculate — the "original food" card shows on a dark surface with a pink border (not a solid pink block), macro badges readable.
4. Substitution cards render in the grid, each on a dark surface with subtle border; hovering one highlights its border pink (no lift/shadow).
5. Click each filter chip — active one is solid pink, others are outlined; difference badges show green for gains and red/appropriate color for reductions with visible contrast.
6. History panel: label reads as a small pink uppercase caption; chips match the filter-chip pill style.
7. Switch to "Escanear Produto" tab: barcode input, buttons, and (if you scan a real barcode per Task 4's regression pass) the scanned-product card all render correctly on dark surfaces.
8. Resize to 375px width: no horizontal overflow, header/title/tabs still legible and tappable.
9. DevTools console: zero errors.

- [ ] **Step 16: Commit**

```bash
git add index.html
git commit -m "feat: apply dark-theme colors to all remaining components (forms, cards, results, scanner)"
```

---

## Task 3: PWA chrome metadata

**Files:**
- Modify: `manifest.json` (all 12 lines)
- Modify: `index.html` (`<meta name="theme-color">` tag, currently line 9)

**Interfaces:** none — this task is fully independent of Tasks 1–2's CSS work, though it makes the most sense to do after them so the PWA install/splash-screen chrome matches the now-dark in-app experience.

- [ ] **Step 1: Update `manifest.json`**

Find:

```json
  "background_color": "#ffffff",
  "theme_color": "#000000",
```

Replace with:

```json
  "background_color": "#0D0D0D",
  "theme_color": "#0D0D0D",
```

- [ ] **Step 2: Update the HTML `theme-color` meta tag**

Find (currently line 9):

```html
<meta name="theme-color" content="#000000">
```

Replace with:

```html
<meta name="theme-color" content="#0D0D0D">
```

- [ ] **Step 3: Manual verification**

```bash
cd "Projetos GitHub/FG-Mapa-de-Trocas-"
python3 -c "import json; d = json.load(open('manifest.json')); print(d['background_color'], d['theme_color'])"
```

Expected output: `#0D0D0D #0D0D0D`

Serve the app and reload — no visible behavior change (this only affects OS-level PWA chrome: the browser's address-bar tint on Android and the splash screen background when installed), confirm no console errors.

- [ ] **Step 4: Commit**

```bash
git add manifest.json index.html
git commit -m "chore: update PWA theme/background color metadata to match dark theme"
```

---

## Task 4: Full visual and functional regression pass

**Files:** none (verification only)

- [ ] **Step 1: Serve and screenshot every screen**

```bash
cd "Projetos GitHub/FG-Mapa-de-Trocas-" && python3 -m http.server 8000
```

Using Playwright (already available in this environment from prior sessions — reuse the cached `playwright` package and Chromium install rather than reinstalling; `npx --yes playwright --version` resolves from cache), drive the app through a private/incognito-equivalent fresh context (no leftover `localStorage`) and screenshot:

1. Initial load — header, tab nav, empty calculator card, no results section, no history panel.
2. Search "frango" — dropdown open, showing dark theme, several results.
3. Select a food, quantity 120g, click "Calcular Trocas" — results section visible, original-food card (dark surface + pink border), substitution grid populated.
4. Click through each filter chip ("Equivalente nutricional", "Menos calorias", "Mais proteína", "Menos carboidrato") — screenshot at least one more state to confirm the active-chip pink highlight and card re-render.
5. Confirm the history panel now shows a chip for the calculation just performed.
6. Switch to "Escanear Produto" tab — screenshot the barcode input area.
7. Enter a real barcode (e.g. `7891000100103`) and fetch it (real network call to Open Food Facts, same as used in earlier regression passes on this project) — screenshot the scanned-product card, confirm it renders on the dark surface with a pink border and readable macro values.
8. Resize viewport to 375×800 (mobile) and re-screenshot the calculator screen and the search dropdown — confirm no horizontal overflow (`document.documentElement.scrollWidth` must equal `document.documentElement.clientWidth`).
9. With the browser context set offline (`context.setOffline(true)`), reload the page — confirm it still renders fully from the service worker cache (this only verifies the *existing* offline behavior still works after these HTML/CSS-only changes; no service worker code changed).

- [ ] **Step 2: Console error check**

Across every step above, collect `console` `error` events and `pageerror` events. Expected: zero, throughout the entire run (search, calculation, filter switching, tab switching, barcode scan, mobile resize, offline reload).

- [ ] **Step 3: Confirm zero functional regressions**

Cross-check against the pre-restyle behavior (documented in the prior `docs/superpowers/plans/2026-08-04-ux-taco-migration.md` regression pass, still valid as a functional baseline since no JS changed in this plan):

1. Substitution counts for a given food/filter combination are unchanged from before this restyle (e.g. "Peito de frango grelhado" 120g still returns the same number of substitution cards as it did before — spot-check one case against the live count).
2. The original food never appears in its own substitution list.
3. History replay (clicking an older history chip) still repopulates the form and recalculates correctly.
4. Barcode scan still correctly fetches and displays real product data, and "Buscar Substituições" still works from a scanned product.

- [ ] **Step 4: Update the design spec status**

Add a one-line status note at the top of `docs/superpowers/specs/2026-08-05-dark-theme-restyle-design.md`, immediately after the `# FG Mapa de Trocas — Padronização Visual (Tema Escuro FGT)` heading:

```markdown
> Status: implementado em 2026-08-05.
```

(Adjust the date to the actual date this step is executed if different.)

- [ ] **Step 5: Final commit**

```bash
git add docs/superpowers/specs/2026-08-05-dark-theme-restyle-design.md
git commit -m "chore: final regression pass for dark-theme restyle"
```
