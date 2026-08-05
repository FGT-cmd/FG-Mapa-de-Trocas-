# FG Mapa de Trocas — UX + Migração TACO Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild FG Mapa de Trocas' UX for self-service use by students (search-based food picker, swap history), fix known logic bugs, remove the non-functional Photo tab, and migrate the food database to officially sourced TACO 2011 values.

**Architecture:** Everything stays in the single `index.html` (no build step, no new runtime dependencies beyond the existing `html5-qrcode` CDN script) so the project keeps working with the current manual-upload deploy workflow and the existing service worker cache. Two new plain-data files (`data/taco-raw.json`, produced by extraction) live alongside it for provenance; they are not loaded at runtime, only used to build the final `DATABASE` array inside `index.html`.

**Tech Stack:** Vanilla HTML/CSS/JS, `html5-qrcode` (existing CDN dependency), Open Food Facts API (existing), `localStorage` (new, for history), Node.js (only as a local scripting aid during the TACO reconciliation task — not shipped).

## Global Constraints

- No build tools, no bundler, no new npm packages, no new CDN dependencies.
- Single `index.html` file — do not split into separate `.js`/`.css` files.
- All UI copy in Portuguese (pt-BR), matching existing tone.
- Must keep working offline via the existing service worker (`service-worker.js`) — do not change its cached URL list unless a new external URL is introduced (none are, in this plan).
- No automated test framework — verification is manual, in-browser (see each task's Manual verification steps). Serve the app via `python3 -m http.server` (not `file://`) so the service worker and `fetch` calls behave like production.
- TACO 2011 is the only new nutrition data source this round. No TBCA, no AI photo analysis, no share/export feature — explicitly out of scope per the design spec (`docs/superpowers/specs/2026-08-04-ux-taco-design.md`).
- Every DATABASE item must end this plan with a `fonte` field (`"TACO 2011"` or `"Rótulo do fabricante"`).

---

## Task 1: Fix self-match bug and unify substitution calculation

**Files:**
- Modify: `index.html` (functions `calcularSubstituicoes`, `calcularSubstituicoesExatas`, `calcularSubstituicoesEscaneado`, originally around lines 880–947 and 1073–1095)

**Interfaces:**
- Produces: `montarValoresOriginal(opts)` → returns a `valores` object `{ nome, grupo, grupoLabel, quantidadeGramas, quantidadeLabel, origemId, cal, prot, carb, gord }` (all macro fields are strings from `.toFixed(1)`, matching existing convention).
- Produces: `exibirResultadoTroca(valores)` → renders the original-food display and the substitutions grid, shows the results section, scrolls to it. Later tasks (Task 4) will extend this function to also save history — note it in the diff as a clearly marked insertion point.
- Modifies: `calcularSubstituicoesExatas(valoresOriginais)` → now excludes `valoresOriginais.origemId` from candidates, so an item never substitutes itself.
- Consumes: existing globals `DATABASE`, `converterParaGramas`, `exibirSubstituicoes`, `produtoEscaneado`.

This task is pure refactor + bug fix on the current ~300-item database — do it before the TACO migration so later tasks build on a known-correct base.

- [ ] **Step 1: Replace `calcularSubstituicoesExatas` to exclude the original item**

Find this function (currently starts with `function calcularSubstituicoesExatas(valoresOriginais) {`):

```js
function calcularSubstituicoesExatas(valoresOriginais) {
  let alimentos = DATABASE.filter(a => a.grupo === valoresOriginais.grupo);
  const subs = [];
```

Replace the first line of the body with:

```js
function calcularSubstituicoesExatas(valoresOriginais) {
  let alimentos = DATABASE.filter(a => a.grupo === valoresOriginais.grupo && a.id !== valoresOriginais.origemId);
  const subs = [];
```

Leave the rest of the function body unchanged.

- [ ] **Step 2: Add `montarValoresOriginal` and `exibirResultadoTroca` helpers**

Insert these two new functions immediately **before** `function calcularSubstituicoes() {`:

```js
function montarValoresOriginal(opts) {
  const fator = opts.quantidadeGramas / 100;
  return {
    nome: opts.nome,
    grupo: opts.grupo,
    grupoLabel: opts.grupoLabel || opts.grupo,
    quantidadeGramas: opts.quantidadeGramas,
    quantidadeLabel: opts.quantidadeLabel,
    origemId: opts.origemId,
    cal: (opts.calPer100 * fator).toFixed(1),
    prot: (opts.protPer100 * fator).toFixed(1),
    carb: (opts.carbPer100 * fator).toFixed(1),
    gord: (opts.gordPer100 * fator).toFixed(1)
  };
}

function exibirResultadoTroca(valores) {
  document.getElementById('original-name').textContent = valores.nome + ' - ' + valores.quantidadeLabel;
  document.getElementById('food-type').textContent = valores.grupoLabel;
  document.getElementById('original-cal').textContent = Math.round(parseFloat(valores.cal));
  document.getElementById('original-prot').textContent = valores.prot + 'g';
  document.getElementById('original-carb').textContent = valores.carb + 'g';
  document.getElementById('original-fat').textContent = valores.gord + 'g';
  document.getElementById('original-display').style.display = 'block';

  const subs = calcularSubstituicoesExatas(valores);
  exibirSubstituicoes(subs, valores);
  document.getElementById('empty-state').style.display = 'none';
  document.getElementById('results-section').style.display = 'block';
  document.getElementById('results-section').scrollIntoView({ behavior:'smooth', block:'start' });
  // Task 4 (history) adds a salvarNoHistorico(...) call at the call sites below, not here.
}
```

- [ ] **Step 3: Rewrite `calcularSubstituicoes` to use the new helpers**

Replace the whole existing function:

```js
function calcularSubstituicoes() {
  const foodId = parseInt(document.getElementById('food-select').value);
  const quantidade = parseFloat(document.getElementById('quantity').value);
  const unidade = document.getElementById('unit').value;
  if (!foodId || !quantidade || quantidade <= 0) { alert('Selecione um alimento e informe uma quantidade!'); return; }

  const alimento = DATABASE.find(f => f.id === foodId);
  const qGramas = converterParaGramas(quantidade, unidade, alimento);
  const fator = qGramas / 100;
  const valores = {
    nome: alimento.nome, grupo: alimento.grupo, quantidadeGramas: qGramas,
    cal: (alimento.cal * fator).toFixed(1),
    prot: (alimento.prot * fator).toFixed(1),
    carb: (alimento.carb * fator).toFixed(1),
    gord: (alimento.gord * fator).toFixed(1)
  };

  const unidadeTexto = unidade === 'g' ? 'g' : unidade === 'ml' ? 'ml' : (quantidade === 1 ? alimento.unidadeNome : alimento.unidadeNome + 's');
  document.getElementById('original-name').textContent = valores.nome + ' - ' + quantidade + ' ' + unidadeTexto + ' (' + qGramas.toFixed(0) + 'g)';
  document.getElementById('food-type').textContent = valores.grupo;
  document.getElementById('original-cal').textContent = Math.round(parseFloat(valores.cal));
  document.getElementById('original-prot').textContent = valores.prot + 'g';
  document.getElementById('original-carb').textContent = valores.carb + 'g';
  document.getElementById('original-fat').textContent = valores.gord + 'g';
  document.getElementById('original-display').style.display = 'block';

  const subs = calcularSubstituicoesExatas(valores);
  exibirSubstituicoes(subs, valores);
  document.getElementById('empty-state').style.display = 'none';
  document.getElementById('results-section').style.display = 'block';
  document.getElementById('results-section').scrollIntoView({ behavior:'smooth', block:'start' });
}
```

with:

```js
function calcularSubstituicoes() {
  const foodId = parseInt(document.getElementById('food-select').value);
  const quantidade = parseFloat(document.getElementById('quantity').value);
  const unidade = document.getElementById('unit').value;
  if (!foodId || !quantidade || quantidade <= 0) { alert('Selecione um alimento e informe uma quantidade!'); return; }

  const alimento = DATABASE.find(f => f.id === foodId);
  const qGramas = converterParaGramas(quantidade, unidade, alimento);
  const unidadeTexto = unidade === 'g' ? 'g' : unidade === 'ml' ? 'ml' : (quantidade === 1 ? alimento.unidadeNome : alimento.unidadeNome + 's');
  const quantidadeLabel = quantidade + ' ' + unidadeTexto + ' (' + qGramas.toFixed(0) + 'g)';

  const valores = montarValoresOriginal({
    nome: alimento.nome, grupo: alimento.grupo, quantidadeGramas: qGramas, quantidadeLabel: quantidadeLabel,
    calPer100: alimento.cal, protPer100: alimento.prot, carbPer100: alimento.carb, gordPer100: alimento.gord,
    origemId: alimento.id
  });
  exibirResultadoTroca(valores);
}
```

(Note: `document.getElementById('food-select')` is still correct at this point — Task 3 will change this element id when it replaces the `<select>` with the search combobox.)

- [ ] **Step 4: Rewrite `calcularSubstituicoesEscaneado` to use the new helpers**

Replace the whole existing function:

```js
function calcularSubstituicoesEscaneado() {
  if (!produtoEscaneado) return;
  const q = parseFloat(document.getElementById('scanned-quantity').value);
  if (!q || q <= 0) { alert('Informe uma quantidade válida!'); return; }
  const f = q / 100;
  const valores = {
    nome: produtoEscaneado.nome, grupo: produtoEscaneado.grupo, quantidadeGramas: q,
    cal: (produtoEscaneado.cal * f).toFixed(1), prot: (produtoEscaneado.prot * f).toFixed(1),
    carb: (produtoEscaneado.carb * f).toFixed(1), gord: (produtoEscaneado.gord * f).toFixed(1)
  };
  document.getElementById('original-name').textContent = valores.nome + ' - ' + q + 'g';
  document.getElementById('food-type').textContent = valores.grupo + ' (ESCANEADO)';
  document.getElementById('original-cal').textContent = Math.round(parseFloat(valores.cal));
  document.getElementById('original-prot').textContent = valores.prot + 'g';
  document.getElementById('original-carb').textContent = valores.carb + 'g';
  document.getElementById('original-fat').textContent = valores.gord + 'g';
  document.getElementById('original-display').style.display = 'block';
  const subs = calcularSubstituicoesExatas(valores);
  exibirSubstituicoes(subs, valores);
  document.getElementById('empty-state').style.display = 'none';
  document.getElementById('results-section').style.display = 'block';
  document.getElementById('results-section').scrollIntoView({ behavior:'smooth', block:'start' });
}
```

with:

```js
function calcularSubstituicoesEscaneado() {
  if (!produtoEscaneado) return;
  const q = parseFloat(document.getElementById('scanned-quantity').value);
  if (!q || q <= 0) { alert('Informe uma quantidade válida!'); return; }

  const valores = montarValoresOriginal({
    nome: produtoEscaneado.nome, grupo: produtoEscaneado.grupo, quantidadeGramas: q, quantidadeLabel: q + 'g',
    calPer100: produtoEscaneado.cal, protPer100: produtoEscaneado.prot, carbPer100: produtoEscaneado.carb, gordPer100: produtoEscaneado.gord,
    grupoLabel: produtoEscaneado.grupo + ' (ESCANEADO)',
    origemId: null
  });
  exibirResultadoTroca(valores);
}
```

- [ ] **Step 5: Manual verification**

Serve the app locally:

```bash
cd "Projetos GitHub/FG-Mapa-de-Trocas-" && python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser.

1. Tab "Trocas Alimentares" → select "Peito de frango grelhado", quantidade 120, unidade g → clicar "Calcular Trocas".
   - Expected: results grid shows substitution cards, but **no card is "Peito de frango grelhado"** (the self-match bug is fixed).
2. Change quantity to 200g for the same food, recalculate.
   - Expected: original macro display updates (calories ~330), substitutions list still excludes "Peito de frango grelhado".
3. Tab "Escanear Produto" → type a known barcode (e.g. `7891000100103`, a real Nescau product) into the barcode field → "Buscar" → once loaded, click "Buscar Substituições".
   - Expected: results render the same way, no console errors (open DevTools console and confirm no red errors).

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "fix: exclude original food from its own substitution list; unify calc functions"
```

---

## Task 2: Remove "Foto do Prato" tab and fix tab-switching bug

**Files:**
- Modify: `index.html` (tab buttons ~lines 442–449, tab content div ~lines 567–600, CSS ~lines 374–388, JS `switchTab`/`handlePhotoSelect`/`limparFoto`/`analisarFoto` ~lines 1098–1126, empty-state copy ~line 616)

**Interfaces:**
- Modifies: `switchTab(tab, btnEl)` — now takes the clicked button element explicitly instead of reading the global `event` object.
- Removes: `handlePhotoSelect`, `limparFoto`, `analisarFoto` (no longer referenced anywhere after this task).
- Consumes: nothing new.

- [ ] **Step 1: Update the tab buttons to pass `this` and drop the Photo tab**

Replace:

```html
<div class="tabs">
  <button class="tab-btn active" onclick="switchTab('trocas')">🔄 Trocas Alimentares</button>
  <button class="tab-btn" onclick="switchTab('scanner')">📷 Escanear Produto</button>
  <button class="tab-btn" onclick="switchTab('foto')">📸 Foto do Prato</button>
</div>
```

with:

```html
<div class="tabs">
  <button class="tab-btn active" data-tab="trocas" onclick="switchTab('trocas', this)">🔄 Trocas Alimentares</button>
  <button class="tab-btn" data-tab="scanner" onclick="switchTab('scanner', this)">📷 Escanear Produto</button>
</div>
```

- [ ] **Step 2: Delete the Photo tab content block**

Delete the entire block starting at `<!-- TAB 3: FOTO DO PRATO -->` and ending at its closing `</div>` (the whole `id="tab-foto"` div), right before the `<!-- RESULTS (shared) -->` comment.

- [ ] **Step 3: Update the empty-state copy**

Replace:

```html
<div class="empty-state" id="empty-state">
  <div class="empty-icon">🍽️</div>
  <h3>Escolha uma opção acima</h3>
  <p>🔄 Calcule trocas, 📷 escaneie um produto ou 📸 analise uma foto</p>
</div>
```

with:

```html
<div class="empty-state" id="empty-state">
  <div class="empty-icon">🍽️</div>
  <h3>Escolha uma opção acima</h3>
  <p>🔄 Calcule trocas ou 📷 escaneie um produto</p>
</div>
```

- [ ] **Step 4: Fix `switchTab` and delete the Photo JS functions**

Replace:

```js
function switchTab(tab) {
  document.querySelectorAll('.tab-btn').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
  document.getElementById('tab-' + tab).classList.add('active');
  event.target.classList.add('active');
}
```

with:

```js
function switchTab(tab, btnEl) {
  document.querySelectorAll('.tab-btn').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
  document.getElementById('tab-' + tab).classList.add('active');
  btnEl.classList.add('active');
}
```

Delete the entire `// ========== FOTO DO PRATO ==========` section (`handlePhotoSelect`, `limparFoto`, `analisarFoto`).

- [ ] **Step 5: Remove the now-unused Photo CSS**

Delete the `/* ===== PHOTO TAB ===== */` block (`.photo-drop`, `.photo-drop:hover`, `.photo-drop.has-image`, `.photo-preview`, `.photo-placeholder`, `.photo-placeholder .icon`).

- [ ] **Step 6: Manual verification**

1. Reload the app. Only two tabs are visible: "Trocas Alimentares" and "Escanear Produto".
2. Click "Escanear Produto", then click back to "Trocas Alimentares" — active tab highlight (pink underline) moves correctly each time (this exercises the fixed `switchTab`).
3. DevTools console shows no errors on load or during tab switches.
4. `grep -c "foto" index.html` (case-insensitive) returns 0 matches outside of unrelated words — run `grep -ni "foto" index.html` and confirm nothing Photo-tab-related remains.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "refactor: remove non-functional Photo do Prato tab, fix tab-switching to not rely on window.event"
```

---

## Task 3: Replace the food `<select>` with a searchable combobox

**Files:**
- Modify: `index.html` (HTML ~lines 462–469, CSS — add new rules near `/* ===== FORMS ===== */`, JS `DOMContentLoaded` handler, `atualizarUnidadeHelper`, and the food-id lookup inside `calcularSubstituicoes` from Task 1)

**Interfaces:**
- Produces: hidden input `#food-select-value` holding the selected food's numeric id as a string (empty string when nothing selected) — this is what `calcularSubstituicoes()` and `atualizarUnidadeHelper()` read from now instead of a `<select>`.
- Produces: `selecionarAlimento(id)`, `renderizarSugestoes(termo)`, `normalizarTexto(txt)` — reusable in Task 4 if needed (not required there).
- Consumes: existing global `DATABASE`.

- [ ] **Step 1: Replace the `<select>` markup with the combobox markup**

Replace:

```html
<div class="form-group">
  <label for="food-select">Alimento</label>
  <select id="food-select" onchange="atualizarUnidadeHelper()">
    <option value="">Escolha um alimento...</option>
  </select>
</div>
```

with:

```html
<div class="form-group food-combobox">
  <label for="food-search">Alimento</label>
  <input type="text" id="food-search" placeholder="Digite para buscar (ex: frango, arroz, aveia...)" autocomplete="off" role="combobox" aria-expanded="false" aria-autocomplete="list" aria-controls="food-search-list">
  <input type="hidden" id="food-select-value" value="">
  <ul id="food-search-list" class="food-search-list" role="listbox"></ul>
</div>
```

- [ ] **Step 2: Add combobox CSS**

Insert this block right after the existing `/* ===== FORMS ===== */` block's closing rule (after the `.unit-helper` rule):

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

- [ ] **Step 3: Replace the `DOMContentLoaded` select-population code with combobox init**

Replace:

```js
document.addEventListener('DOMContentLoaded', function() {
  const select = document.getElementById('food-select');
  const grupos = ['PROTEÍNA', 'CARBOIDRATO', 'GORDURA'];
  grupos.forEach(grupo => {
    const optgroup = document.createElement('optgroup');
    optgroup.label = grupo === 'PROTEÍNA' ? '🥩 PROTEÍNAS' : grupo === 'CARBOIDRATO' ? '🍚 CARBOIDRATOS' : '🥑 GORDURAS';
    DATABASE.filter(f => f.grupo === grupo)
      .sort((a, b) => a.nome.localeCompare(b.nome))
      .forEach(food => {
        const option = document.createElement('option');
        option.value = food.id;
        option.textContent = food.nome;
        optgroup.appendChild(option);
      });
    select.appendChild(optgroup);
  });
});
```

with:

```js
document.addEventListener('DOMContentLoaded', function() {
  inicializarBuscaAlimento();
});
```

- [ ] **Step 4: Add the combobox JS logic**

Insert this new section right after the `// ========== UNIT HELPER ==========` block (after `converterParaGramas`):

```js
// ========== FOOD COMBOBOX ==========
let comboboxAtivo = false;
let comboboxIndex = -1;

function inicializarBuscaAlimento() {
  const input = document.getElementById('food-search');
  input.addEventListener('input', function() {
    document.getElementById('food-select-value').value = '';
    renderizarSugestoes(input.value);
  });
  input.addEventListener('focus', function() { renderizarSugestoes(input.value); });
  input.addEventListener('keydown', navegarSugestoes);
  document.addEventListener('click', function(e) {
    if (!e.target.closest('.food-combobox')) fecharSugestoes();
  });
}

function normalizarTexto(txt) {
  return txt.normalize('NFD').replace(new RegExp('[\\u0300-\\u036f]', 'g'), '').toLowerCase();
}

function renderizarSugestoes(termo) {
  const lista = document.getElementById('food-search-list');
  const termoNorm = normalizarTexto(termo.trim());
  const resultados = termoNorm
    ? DATABASE.filter(f => normalizarTexto(f.nome).includes(termoNorm)).slice(0, 8)
    : [];
  if (!resultados.length) { fecharSugestoes(); return; }
  lista.innerHTML = resultados.map(function(f) {
    return '<li role="option" data-id="' + f.id + '" class="food-search-item">' +
      '<span class="food-search-name">' + f.nome + '</span>' +
      '<span class="food-search-group">' + f.grupo + '</span>' +
    '</li>';
  }).join('');
  Array.prototype.forEach.call(lista.querySelectorAll('.food-search-item'), function(li) {
    li.addEventListener('mousedown', function() { selecionarAlimento(parseInt(li.dataset.id)); });
  });
  comboboxIndex = -1;
  abrirSugestoes();
}

function abrirSugestoes() {
  document.getElementById('food-search-list').classList.add('show');
  document.getElementById('food-search').setAttribute('aria-expanded', 'true');
  comboboxAtivo = true;
}

function fecharSugestoes() {
  document.getElementById('food-search-list').classList.remove('show');
  document.getElementById('food-search').setAttribute('aria-expanded', 'false');
  comboboxAtivo = false;
}

function selecionarAlimento(id) {
  const alimento = DATABASE.find(function(f) { return f.id === id; });
  if (!alimento) return;
  document.getElementById('food-search').value = alimento.nome;
  document.getElementById('food-select-value').value = id;
  fecharSugestoes();
  atualizarUnidadeHelper();
}

function navegarSugestoes(e) {
  if (!comboboxAtivo) return;
  const itens = document.querySelectorAll('.food-search-item');
  if (!itens.length) return;
  if (e.key === 'ArrowDown') {
    e.preventDefault();
    comboboxIndex = Math.min(comboboxIndex + 1, itens.length - 1);
    destacarItem(itens);
  } else if (e.key === 'ArrowUp') {
    e.preventDefault();
    comboboxIndex = Math.max(comboboxIndex - 1, 0);
    destacarItem(itens);
  } else if (e.key === 'Enter') {
    e.preventDefault();
    if (comboboxIndex >= 0) selecionarAlimento(parseInt(itens[comboboxIndex].dataset.id));
  } else if (e.key === 'Escape') {
    fecharSugestoes();
  }
}

function destacarItem(itens) {
  Array.prototype.forEach.call(itens, function(li, i) {
    li.classList.toggle('highlighted', i === comboboxIndex);
  });
  itens[comboboxIndex].scrollIntoView({ block: 'nearest' });
}
```

- [ ] **Step 5: Update `atualizarUnidadeHelper` to read the hidden input**

Replace:

```js
function atualizarUnidadeHelper() {
  const foodId = parseInt(document.getElementById('food-select').value);
  const helper = document.getElementById('unit-helper');
  if (!foodId) { helper.textContent = ''; return; }
  const alimento = DATABASE.find(f => f.id === foodId);
  if (alimento) helper.textContent = '1 ' + alimento.unidadeNome + ' = ' + alimento.unidadeGramas + 'g';
}
```

with:

```js
function atualizarUnidadeHelper() {
  const foodId = parseInt(document.getElementById('food-select-value').value);
  const helper = document.getElementById('unit-helper');
  if (!foodId) { helper.textContent = ''; return; }
  const alimento = DATABASE.find(f => f.id === foodId);
  if (alimento) helper.textContent = '1 ' + alimento.unidadeNome + ' = ' + alimento.unidadeGramas + 'g';
}
```

- [ ] **Step 6: Update `calcularSubstituicoes` to read the hidden input**

In `calcularSubstituicoes` (from Task 1), change the first line:

```js
  const foodId = parseInt(document.getElementById('food-select').value);
```

to:

```js
  const foodId = parseInt(document.getElementById('food-select-value').value);
```

- [ ] **Step 7: Manual verification**

1. Reload the app. Click into the "Alimento" field — no dropdown yet (empty input shows nothing).
2. Type "frang" — a dropdown appears below the input listing foods containing "frang" (e.g. "Peito de frango grelhado"), each showing its group.
3. Type "acucar" (no cedilla/accent) — results still include "açúcar"-named items (accent-insensitive match confirmed).
4. Press ArrowDown twice, then Enter — the highlighted item fills the input and the dropdown closes.
5. With a food selected, change the text in the input without picking a new suggestion, then click "Calcular Trocas" — expect the "Selecione um alimento e informe uma quantidade!" alert, since `food-select-value` was cleared on typing (confirms stale-selection guard works).
6. Click outside the combobox while the dropdown is open — dropdown closes.
7. Test on a narrow viewport (DevTools device toolbar, e.g. iPhone SE 375px) — dropdown does not overflow the screen horizontally, list items are tappable (min 44px touch target already provided by existing `.form-group` padding — confirm visually).

- [ ] **Step 8: Commit**

```bash
git add index.html
git commit -m "feat: replace food select dropdown with a searchable combobox"
```

---

## Task 4: Add local swap history

**Files:**
- Modify: `index.html` (HTML — insert history panel inside `#tab-trocas`, CSS — new `.history-*` rules, JS — new history functions, hook into `calcularSubstituicoes`/`calcularSubstituicoesEscaneado` from Task 1)

**Interfaces:**
- Produces: `salvarNoHistorico(entrada)`, `renderizarHistorico()`, `carregarHistorico()`, `refazerDoHistorico(index)`.
- Consumes: `montarValoresOriginal`/`calcularSubstituicoes`/`calcularSubstituicoesEscaneado` (Task 1), `switchTab` (Task 2), `atualizarUnidadeHelper` (existing).
- Storage: `localStorage` key `fgt_historico`, JSON array, newest first, max 10 entries. Entry shape:
  - Manual: `{ tipo: "manual", nome, quantidade, unidade, foodId, timestamp }`
  - Scanner: `{ tipo: "scanner", nome, quantidade, unidade: "g", barcode, timestamp }`

- [ ] **Step 1: Add the history panel markup**

In the `#tab-trocas` div, right after the closing `</div>` of the calculator `.card` and before `<div class="original-food-display" id="original-display">`, insert:

```html
<div class="history-panel" id="history-panel" style="display:none;">
  <div class="history-label">🕒 Últimas trocas</div>
  <div class="history-list" id="history-list"></div>
</div>
```

- [ ] **Step 2: Add history CSS**

Insert this block right after the `/* ===== FILTER CHIPS ===== */` block:

```css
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

- [ ] **Step 3: Add the history JS functions**

Insert this new section right after the `// ========== CALCULAR SUBSTITUIÇÕES ==========` section ends (after `criarBadge`), before `// ========== SCANNER ==========`:

```js
// ========== HISTÓRICO ==========
const HISTORICO_KEY = 'fgt_historico';
const HISTORICO_MAX = 10;

function carregarHistorico() {
  try {
    return JSON.parse(localStorage.getItem(HISTORICO_KEY)) || [];
  } catch (e) {
    return [];
  }
}

function salvarNoHistorico(entrada) {
  let historico = carregarHistorico();
  historico.unshift(entrada);
  historico = historico.filter(function(h, i, arr) {
    return arr.findIndex(function(x) { return x.nome === h.nome && x.quantidade === h.quantidade && x.unidade === h.unidade; }) === i;
  });
  localStorage.setItem(HISTORICO_KEY, JSON.stringify(historico.slice(0, HISTORICO_MAX)));
  renderizarHistorico();
}

function renderizarHistorico() {
  const historico = carregarHistorico();
  const painel = document.getElementById('history-panel');
  const lista = document.getElementById('history-list');
  if (!historico.length) { painel.style.display = 'none'; return; }
  painel.style.display = 'block';
  lista.innerHTML = historico.map(function(h, i) {
    return '<button type="button" class="history-chip" data-index="' + i + '">' + h.nome + ' — ' + h.quantidade + h.unidade + '</button>';
  }).join('');
  Array.prototype.forEach.call(lista.querySelectorAll('.history-chip'), function(btn) {
    btn.addEventListener('click', function() { refazerDoHistorico(parseInt(btn.dataset.index)); });
  });
}

function refazerDoHistorico(index) {
  const historico = carregarHistorico();
  const h = historico[index];
  if (!h) return;
  if (h.tipo === 'manual') {
    switchTab('trocas', document.querySelector('.tab-btn[data-tab="trocas"]'));
    document.getElementById('food-search').value = h.nome;
    document.getElementById('food-select-value').value = h.foodId;
    document.getElementById('quantity').value = h.quantidade;
    document.getElementById('unit').value = h.unidade;
    atualizarUnidadeHelper();
    calcularSubstituicoes();
  } else {
    switchTab('scanner', document.querySelector('.tab-btn[data-tab="scanner"]'));
    document.getElementById('barcode-input').value = h.barcode;
    onScanSuccess(h.barcode);
  }
}
```

- [ ] **Step 4: Call `renderizarHistorico()` on load**

In the `DOMContentLoaded` handler (from Task 3), change:

```js
document.addEventListener('DOMContentLoaded', function() {
  inicializarBuscaAlimento();
});
```

to:

```js
document.addEventListener('DOMContentLoaded', function() {
  inicializarBuscaAlimento();
  renderizarHistorico();
});
```

- [ ] **Step 5: Save history entries from the calc functions**

In `calcularSubstituicoes` (Task 1), add a call right after `exibirResultadoTroca(valores);`:

```js
  exibirResultadoTroca(valores);
  salvarNoHistorico({ tipo: 'manual', nome: alimento.nome, quantidade: quantidade, unidade: unidade, foodId: alimento.id, timestamp: Date.now() });
```

In `calcularSubstituicoesEscaneado` (Task 1), add a call right after `exibirResultadoTroca(valores);`:

```js
  exibirResultadoTroca(valores);
  salvarNoHistorico({ tipo: 'scanner', nome: produtoEscaneado.nome, quantidade: q, unidade: 'g', barcode: produtoEscaneado.barcode, timestamp: Date.now() });
```

- [ ] **Step 6: Manual verification**

1. Clear site data in DevTools (Application → Storage → Clear site data) to start from an empty history, reload.
2. Confirm the "🕒 Últimas trocas" panel is **not visible** yet (empty state).
3. Calculate a manual troca (e.g. "Peito de frango grelhado", 120g). The history panel appears with one chip: "Peito de frango grelhado — 120g".
4. Calculate a second, different troca. History panel now shows 2 chips, most recent first.
5. Reload the page (F5) — history panel still shows both chips (confirms `localStorage` persistence).
6. Click the older chip — form repopulates and results recalculate to match that chip's food/quantity.
7. Scan a product via barcode (Task 1's manual test barcode) and calculate substitutions — a new chip is added; clicking it switches to the Scanner tab and re-fetches the product.
8. Repeat step 3 with the exact same food/quantity twice — confirm the history list does not show a duplicate entry (dedup works), only updates its position to the top.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feat: add local swap history with localStorage persistence"
```

---

## Task 5: Extract TACO Tabela 1 macro data

**Files:**
- Create: `data/taco-raw.json`

**Interfaces:**
- Produces: `data/taco-raw.json`, an array of objects `{ numero, nome, cal, prot, gord, carb }` (numbers, not strings; `numero` is the TACO food number as printed in the "Número do Alimento" column).

The source PDF is `05_MATERIAIS/Tabela-TACO_2011.pdf` (absolute path from the FGT root, two levels up from this repo: `../../05_MATERIAIS/Tabela-TACO_2011.pdf`). It is a **scanned/image PDF with no text layer** (confirmed: `pdftotext` produces empty output). Data must be read visually, page by page, using the Read tool's PDF page-rendering (each page renders as an image you can read directly).

The relevant data lives in "Tabela 1. Composição de alimentos por 100 gramas de parte comestível: Centesimal, minerais, vitaminas e colesterol", which alternates across PDF pages: one page shows Umidade/Energia/Proteína/Lipídeos/Colesterol/Carboidrato/Fibra/Cinzas/Cálcio/Magnésio for a range of ~31 food numbers, the next page shows further minerals/vitamins for the *same* range, then the pattern repeats for the next range. **Only the macro pages matter** for this task (Energia, Proteína, Lipídeos, Carboidrato columns).

- [ ] **Step 1: Confirm the page pattern and read the first macro page**

Read PDF page 29 of `Tabela-TACO_2011.pdf` (use the Read tool with `pages: "29"`). Confirm it shows "Tabela 1..." with a "Número do Alimento" column starting at 1. This page covers food numbers 1–31, category "Cereais e derivados". Transcribe it — for cross-check, here is the confirmed correct transcription of this exact page (verify your own reading matches this before continuing; if it doesn't, re-examine the image before trusting your reading of later pages):

```json
[
  {"numero": 1, "nome": "Arroz, integral, cozido", "cal": 124, "prot": 2.6, "gord": 1.0, "carb": 25.8},
  {"numero": 2, "nome": "Arroz, integral, cru", "cal": 360, "prot": 7.3, "gord": 1.9, "carb": 77.5},
  {"numero": 3, "nome": "Arroz, tipo 1, cozido", "cal": 128, "prot": 2.5, "gord": 0.2, "carb": 28.1},
  {"numero": 4, "nome": "Arroz, tipo 1, cru", "cal": 358, "prot": 7.2, "gord": 0.3, "carb": 78.8},
  {"numero": 5, "nome": "Arroz, tipo 2, cozido", "cal": 130, "prot": 2.6, "gord": 0.4, "carb": 28.2},
  {"numero": 6, "nome": "Arroz, tipo 2, cru", "cal": 358, "prot": 7.2, "gord": 0.3, "carb": 78.9},
  {"numero": 7, "nome": "Aveia, flocos, crua", "cal": 394, "prot": 13.9, "gord": 8.5, "carb": 66.6},
  {"numero": 8, "nome": "Biscoito, doce, maisena", "cal": 443, "prot": 8.1, "gord": 12.0, "carb": 75.2},
  {"numero": 9, "nome": "Biscoito, doce, recheado com chocolate", "cal": 472, "prot": 6.4, "gord": 19.6, "carb": 70.5},
  {"numero": 10, "nome": "Biscoito, doce, recheado com morango", "cal": 471, "prot": 5.7, "gord": 19.6, "carb": 71.0},
  {"numero": 11, "nome": "Biscoito, doce, wafer, recheado de chocolate", "cal": 502, "prot": 5.6, "gord": 24.7, "carb": 67.5},
  {"numero": 12, "nome": "Biscoito, doce, wafer, recheado de morango", "cal": 513, "prot": 4.5, "gord": 26.4, "carb": 67.4},
  {"numero": 13, "nome": "Biscoito, salgado, cream cracker", "cal": 432, "prot": 10.1, "gord": 14.4, "carb": 68.7},
  {"numero": 14, "nome": "Bolo, mistura para", "cal": 419, "prot": 6.2, "gord": 6.1, "carb": 84.7},
  {"numero": 15, "nome": "Bolo, pronto, aipim", "cal": 324, "prot": 7.2, "gord": 12.7, "carb": 47.9},
  {"numero": 16, "nome": "Bolo, pronto, chocolate", "cal": 410, "prot": 6.2, "gord": 18.5, "carb": 54.7},
  {"numero": 17, "nome": "Bolo, pronto, coco", "cal": 333, "prot": 5.7, "gord": 11.3, "carb": 52.3},
  {"numero": 18, "nome": "Bolo, pronto, milho", "cal": 311, "prot": 4.8, "gord": 12.4, "carb": 45.1},
  {"numero": 19, "nome": "Canjica, branca, crua", "cal": 358, "prot": 7.2, "gord": 1.0, "carb": 78.1},
  {"numero": 20, "nome": "Canjica, com leite integral", "cal": 112, "prot": 2.4, "gord": 1.2, "carb": 23.6},
  {"numero": 21, "nome": "Cereais, milho, flocos, com sal", "cal": 370, "prot": 7.3, "gord": 1.6, "carb": 80.8},
  {"numero": 22, "nome": "Cereais, milho, flocos, sem sal", "cal": 363, "prot": 6.9, "gord": 1.2, "carb": 80.4},
  {"numero": 23, "nome": "Cereais, mingau, milho, infantil", "cal": 394, "prot": 6.4, "gord": 1.1, "carb": 87.3},
  {"numero": 24, "nome": "Cereais, mistura para vitamina, trigo, cevada e aveia", "cal": 381, "prot": 8.9, "gord": 2.1, "carb": 81.6},
  {"numero": 25, "nome": "Cereal matinal, milho", "cal": 365, "prot": 7.2, "gord": 1.0, "carb": 83.8},
  {"numero": 26, "nome": "Cereal matinal, milho, açúcar", "cal": 377, "prot": 4.7, "gord": 0.7, "carb": 88.8},
  {"numero": 27, "nome": "Creme de arroz, pó", "cal": 386, "prot": 6.9, "gord": 1.2, "carb": 83.9},
  {"numero": 28, "nome": "Creme de milho, pó", "cal": 333, "prot": 4.8, "gord": 1.6, "carb": 86.1},
  {"numero": 29, "nome": "Curau, milho verde", "cal": 78, "prot": 2.4, "gord": 1.6, "carb": 13.9},
  {"numero": 30, "nome": "Curau, milho verde, mistura para", "cal": 402, "prot": 2.2, "gord": 13.4, "carb": 79.8},
  {"numero": 31, "nome": "Farinha, de arroz, enriquecida", "cal": 363, "prot": 1.3, "gord": 0.3, "carb": 85.5}
]
```

Write this array as the initial content of `data/taco-raw.json`.

- [ ] **Step 2: Read subsequent macro pages and append**

The macro-data pages follow a 2-page cycle (macro page, then a vitamins/minerals page for the same food range, then the next macro page). Starting from page 29, try page 31 next. Read it and check the "Número do Alimento" column: it should start at 32 (continuing right after page 29's last item, 31). Transcribe all rows into the same array format, appending to `data/taco-raw.json`.

Continue to pages 33, 35, 37, 39, ... (every odd page from 29 onward) — after reading each page, verify the food-number range is contiguous with the previous macro page's last number (e.g. if the last transcribed number was 93, the next macro page should start at 94). If a page doesn't show the expected range (e.g. it's a vitamins/minerals page instead of macros, or the range doesn't match), try the adjacent page (±1) and adjust the step pattern accordingly — the exact page numbering may drift slightly across the document.

Keep going until you reach the last food number in Tabela 1 (the table ends with a summary/notes page — you'll recognize it because the next page no longer has the "Tabela 1..." header or the number sequence stops increasing). Do not guess remaining values — every entry in the final JSON must come from a page you actually read.

- [ ] **Step 3: Verify the extraction**

Run:

```bash
node -e "
const data = require('./data/taco-raw.json');
console.log('total items:', data.length);
console.log('unique numeros:', new Set(data.map(d => d.numero)).size);
const bad = data.filter(d => typeof d.cal !== 'number' || typeof d.prot !== 'number' || typeof d.gord !== 'number' || typeof d.carb !== 'number' || !d.nome);
console.log('items with missing/invalid fields:', bad.length);
if (bad.length) console.log(JSON.stringify(bad.slice(0, 5), null, 2));
"
```

Expected: `total items` and `unique numeros` are equal (no duplicate food numbers) and roughly in the 500–600 range; `items with missing/invalid fields` is 0.

Spot-check 3 random entries from the middle and end of the file against the actual PDF pages they came from (re-open that specific page with the Read tool and compare numbers by eye) to catch transcription drift.

- [ ] **Step 4: Commit**

```bash
git add data/taco-raw.json
git commit -m "data: extract TACO 2011 Tabela 1 macro data (energia, proteína, lipídeos, carboidrato)"
```

---

## Task 6: Reconcile TACO data into the app's DATABASE

**Files:**
- Modify: `index.html` (the `const DATABASE = [ ... ];` array)
- Reads: `data/taco-raw.json` (from Task 5)

**Interfaces:**
- Consumes: `data/taco-raw.json` entries `{ numero, nome, cal, prot, gord, carb }`.
- Produces: final `DATABASE` array where every entry has a `fonte` field (`"TACO 2011"` or `"Rótulo do fabricante"`), matched/updated items keep their original `id`, `unidadeGramas`, `unidadeNome` (and `densidadeMl` where present), and new TACO-only items are appended with auto-classified `grupo`.

This task is an editorial merge, not a mechanical string match — food names in the current `DATABASE` (e.g. "Peito de frango grelhado") don't literally match TACO's naming convention (e.g. "Frango, peito, sem pele, grelhado"), so matching requires judgment about what food + preparation state each entry actually refers to. Do not auto-match by fuzzy string similarity alone; confirm each match makes sense (same food, same cooking method/state) before applying it.

- [ ] **Step 1: Add the group-classification helper**

Add this function to `index.html`, right after `const DATABASE = [ ... ];` and before `// ========== STATE ==========`:

```js
function classificarGrupoPorMacros(prot, carb, gord) {
  const protCal = prot * 4;
  const carbCal = carb * 4;
  const gordCal = gord * 9;
  if (protCal >= carbCal && protCal >= gordCal) return 'PROTEÍNA';
  if (gordCal >= carbCal && gordCal >= protCal) return 'GORDURA';
  return 'CARBOIDRATO';
}
```

(This generalizes the ad-hoc classification logic already used in `onScanSuccess` for scanned products — leave `onScanSuccess`'s own inline classification as-is for now, it is out of scope for this task.)

- [ ] **Step 2: Update matched items in `DATABASE`**

For each existing `DATABASE` entry, search `data/taco-raw.json` for a TACO food describing the same food and preparation state. When you find a confident match, update that entry's `cal`, `prot`, `carb`, `gord` to the TACO values and add `fonte: "TACO 2011"`.

Worked example — entry `{ id: 102, nome: "Arroz integral cozido", grupo: "CARBOIDRATO", cal: 123, prot: 2.6, carb: 25.8, gord: 1, unidadeGramas: 100, unidadeNome: "porção" }` matches TACO number 1 ("Arroz, integral, cozido": cal 124, prot 2.6, gord 1.0, carb 25.8). Update it to:

```js
{ id: 102, nome: "Arroz integral cozido", grupo: "CARBOIDRATO", cal: 124, prot: 2.6, carb: 25.8, gord: 1.0, unidadeGramas: 100, unidadeNome: "porção", fonte: "TACO 2011" },
```

Apply the same process to every entry with a clear TACO match. Leave entries with no confident TACO match (all supplements: whey, caseína, albumina, proteína vegetal em pó; and any clearly branded/industrialized item TACO doesn't cover) untouched except for adding `fonte: "Rótulo do fabricante"`.

- [ ] **Step 3: Append unmatched TACO items as new entries**

For every `data/taco-raw.json` entry that had no match in Step 2, append a new `DATABASE` entry. Use a new id range starting at `1000` (well above the existing max id, `295`, to avoid collisions) plus the TACO `numero` (e.g. TACO number 50 → id `1050`) so ids stay stable and traceable back to the TACO number. Example, for a TACO item with no existing match:

```js
{ id: 1050, nome: "Berinjela, cozida", grupo: classificarGrupoPorMacros(0.7, 4.5, 0.1), cal: 19, prot: 0.7, carb: 4.5, gord: 0.1, unidadeGramas: 100, unidadeNome: "porção", fonte: "TACO 2011" },
```

(`grupo` is computed once at authoring time by calling `classificarGrupoPorMacros` — either evaluate it mentally/with a quick Node snippet and hardcode the resulting string literal, or leave the function call in place; either works since `classificarGrupoPorMacros` is defined above `DATABASE` — but a literal string is preferred for readability and to match the existing style of every other entry in the array.)

- [ ] **Step 4: Verify no id collisions and no orphaned matches**

Run:

```bash
node -e "
const fs = require('fs');
const html = fs.readFileSync('index.html', 'utf8');
const match = html.match(/const DATABASE = (\[[\s\S]*?\]);/);
const DATABASE = eval(match[1]);
console.log('total DATABASE items:', DATABASE.length);
const ids = DATABASE.map(d => d.id);
console.log('unique ids:', new Set(ids).size);
console.log('items missing fonte:', DATABASE.filter(d => !d.fonte).length);
console.log('items missing grupo:', DATABASE.filter(d => !d.grupo).length);
"
```

Expected: `total DATABASE items` equal to `unique ids` (no collisions), `items missing fonte` is 0, `items missing grupo` is 0. Total item count should be noticeably larger than the original ~300 (roughly 550+, depending on how many TACO entries were skipped as irrelevant research-only preparations per the design spec).

- [ ] **Step 5: Manual verification**

1. Serve the app (`python3 -m http.server 8000`), reload.
2. Search "arroz integral cozido" — select it, quantity 100g, calculate. Confirm displayed calories show **124** (not the old 123), confirming the TACO value took effect.
3. Search for a food that should now exist only because of the TACO expansion (e.g. "berinjela") — confirm it appears in the search results and can be selected and calculated.
4. Search "whey" — confirm the whey protein entries are still present, still have their original curated portion sizes (e.g. "1 scoop = 30g"), unaffected by the migration.
5. Calculate a troca for a protein food and confirm the substitutions list is still sensibly protein-only (the expanded database didn't break group filtering).

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "data: migrate DATABASE to TACO 2011 values, expand food coverage"
```

---

## Task 7: Full regression pass

**Files:** none (verification only)

- [ ] **Step 1: Fresh-eyes manual regression checklist**

Serve the app (`python3 -m http.server 8000`) and, in a private/incognito window (clean `localStorage`):

1. Search and select a food, calculate a troca with each filter chip ("Equivalente nutricional", "Menos calorias", "Mais proteína", "Menos carboidrato") — confirm result counts/content change per filter and the original food never appears in its own results.
2. Confirm the swap history panel fills in and a chip correctly replays a past search.
3. Scan/search a barcode product, calculate substitutions, confirm history records it and replay works.
4. Confirm only 2 tabs exist and both switch correctly with the pink active-underline following the click.
5. Resize to a mobile width (375px) and repeat steps 1–4 — no horizontal overflow, all buttons/inputs are comfortably tappable.
6. In DevTools → Network, set to "Offline", reload the page — app still loads (service worker cache).
7. Check the browser console throughout — zero errors at any point.

- [ ] **Step 2: Update the design spec status (optional but recommended)**

Add a one-line note at the top of `docs/superpowers/specs/2026-08-04-ux-taco-design.md` marking it implemented, e.g. `> Status: implementado em <data>.`

- [ ] **Step 3: Final commit**

```bash
git add -A
git commit -m "chore: final regression pass for UX + TACO migration"
```
