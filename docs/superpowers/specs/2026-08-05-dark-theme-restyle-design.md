# FG Mapa de Trocas — Padronização Visual (Tema Escuro FGT)

> Status: implementado em 2026-08-05.

Data: 2026-08-05

## Contexto

O Mapa de Trocas usa hoje um tema claro (fundo gradiente rosa-escuro no header, cards brancos, fundo de página cinza-claro). O outro produto da FGT Assessoria Fitness, [FG-Higiene-do-Sono](https://fgt-cmd.github.io/FG-Higiene-do-Sono/), usa um tema escuro editorial consistente com a marca (mesma cor rosa `#E91E90`, mesmas fontes DM Serif Display + Manrope). O objetivo desta mudança é levar o Mapa de Trocas para o mesmo sistema visual, para que os dois produtos pareçam parte da mesma marca.

**Este é um reskin puramente visual.** Nenhuma mudança de funcionalidade, estrutura de dados, lógica de cálculo ou comportamento. Todo o trabalho de UX/dados feito na migração anterior (busca combobox, histórico local, base TACO 2011, correções de bugs) permanece intacto — só muda CSS e, pontualmente, o markup do cabeçalho/navegação.

## Referência

Tokens extraídos de `https://fgt-cmd.github.io/FG-Higiene-do-Sono/`:

```css
--bg: #0D0D0D;
--surface: #151515;
--surface2: #1B1B1B;
--line: #292929;
--pink: #E91E90;         /* já é a cor atual do Mapa de Trocas, sem mudança */
--pink-soft: rgba(233,30,144,.12);
--pink-line: rgba(233,30,144,.35);
--text: #F4F4F4;
--muted: #9A9A9A;
--muted2: #6C6C6C;
--green: #3ECf7f;
--green-bg: rgba(62,207,127,.10);
--green-line: rgba(62,207,127,.30);
--red: #F0616D;
--red-bg: rgba(240,97,109,.09);
--red-line: rgba(240,97,109,.28);
--r: 16px;
```

Estilo de componente validado com o usuário via mockup: **"flat editorial"** — bordas finas de 1px, sem sombra, sem glow/gradiente nos elementos ativos (rejeitada a variante "soft glow" que mantinha o brilho rosa atual).

## Mapeamento de tokens (`:root`, `index.html:19-41`)

O bloco `:root` atual mistura papéis de cor (`--pink`, `--black`, `--gray-*`, `--white`, `--green`, `--red`, `--blue`) com decisões de tema (fundo branco, sombra clara). A troca é: manter os *nomes* de variável que já são usados em dezenas de lugares no arquivo (evita reescrever cada regra CSS), mas trocar seus *valores* para o novo tema, e adicionar os que faltam:

| Variável atual | Novo valor | Papel |
|---|---|---|
| `--pink` | `#E91E90` | inalterado |
| `--pink-dark` | `#C41675` | inalterado (ainda usado em contextos pontuais, ex. ícones) |
| `--pink-light` | `rgba(233,30,144,.12)` | era fundo rosa claro sólido → vira `--pink-soft` da referência |
| `--pink-glow` | *(remover usos de glow no estilo "flat"; manter a variável para não quebrar referências, valor `rgba(233,30,144,.12)`)* | |
| `--black` | `#0D0D0D` | vira o novo `--bg` (fundo da página) |
| `--gray-900` | `#151515` | vira `--surface` (cards) |
| `--gray-800` | `#1B1B1B` | vira `--surface2` (inputs, superfícies internas) |
| `--gray-700` | `#292929` | vira `--line` (bordas) |
| `--gray-600` | `#6C6C6C` | texto terciário (era texto secundário no tema claro) |
| `--gray-400` | `#9A9A9A` | texto secundário/muted |
| `--gray-200`, `--gray-100`, `--gray-50` | mapear para tons de superfície/borda mais claros que `--surface2` conforme o uso real de cada um (ex. hover states) — decidir caso a caso durante a implementação, mantendo a hierarquia clara→escuro invertida do tema claro para o escuro |
| `--white` | `#F4F4F4` | vira o texto principal (era fundo branco) |
| `--green` | `#3ECf7f` | ajustado ao tom da referência |
| `--red` | `#F0616D` | ajustado ao tom da referência |
| `--blue` | inalterado (`#3b82f6`) — não aparece na referência, mantém como está, só usado se algum lugar do app precisar | |
| `--radius` | `16px` | inalterado |
| `--shadow`, `--shadow-lg` | remover/neutralizar (estilo flat não usa sombra) — pode reduzir a `none` ou uma sombra quase imperceptível (`0 1px 2px rgba(0,0,0,.4)`) só onde ajudar a separar camadas (ex. dropdown de busca sobre a lista) | |

A implementação deve auditar cada uso de `--white`, `--black` e `--gray-*` no arquivo (são usados tanto para *fundo* quanto para *texto* em lugares diferentes, já que era tema claro) e confirmar que a nova cor faz sentido semântico em cada local — não é uma substituição 1:1 automática. Isso é trabalho da fase de implementação, não desta spec.

## Componentes

**Cabeçalho (`.hero`, `.hero-brand`, `.hero-content`, `.hero-sub`, `index.html` topo do `<body>`)**
Troca o banner grande gradiente (atualmente com o badge "FG SQUAD — MAPA DE TROCAS") pelo cabeçalho enxuto da referência: `position: sticky; top:0` com `backdrop-filter: blur(14px)` e fundo semi-transparente sobre `--bg`; wordmark "FGT" pequeno em DM Serif Display na cor `--pink`, subtítulo "MAPA DE TROCAS" em caixa alta pequena `--muted2`; título da página (`h1`) em DM Serif Display abaixo. Remove o badge pill "FG SQUAD" — não existe equivalente na referência.

**Navegação por abas (`.tabs`, `.tabs-container`, `.tab-btn`)**
Vira nav horizontal de pílulas, igual ao `.nav`/`.nav a` da referência: inativa = `background:var(--surface); border:1px solid var(--line); color:var(--muted)`; ativa (`.active`) = `background:var(--pink); border-color:var(--pink); color:#fff`. Mesmo comportamento de clique (`switchTab`) — só o CSS muda. Como só há 2 abas (não rola horizontalmente como na referência), não precisa do `overflow-x:auto`/scrollbar-hiding da referência, mas não faz mal manter por consistência caso uma 3ª aba seja adicionada no futuro.

**Cards e formulários (`.card`, `.form-group`, inputs, `<select>`, `.food-combobox`, `.food-search-list`, `.food-search-item`)**
`.card` vira `background:var(--surface); border:1px solid var(--line); border-radius:var(--radius); box-shadow:none` (estilo flat aprovado). Inputs e o campo de busca (`#food-search`) usam `background:var(--surface2); border:1px solid var(--line); color:var(--text)`, com foco em `border-color:var(--pink)`. O dropdown de sugestões (`.food-search-list`) usa `background:var(--surface)` com borda `var(--line)` (não mais borda rosa grossa) e uma sombra leve para se destacar da lista de baixo (`.food-search-item.highlighted`/`:hover` vira `background:var(--surface2)`).

**Chips (`.filter-chip`, `.history-chip`)**
Mesmo tratamento de pílula do nav: inativo = contorno `var(--line)` sobre `var(--surface)`, ativo/selecionado = `var(--pink)` sólido, texto branco. Sem glow (estilo flat aprovado no mockup).

**Botões (`.btn`, `.btn-primary`, `.btn-outline`, `.btn-secondary`)**
`.btn-primary` vira `background:var(--pink); color:#fff; box-shadow:none` (aprovado — sem gradiente, sem glow). `.btn-outline`/`.btn-secondary` seguem o padrão contorno-sobre-superfície dos chips inativos.

**Card de resultado de substituição (`.substitution-card`, `.substitution-macros`, `.sub-macro`, `.difference-badge`, `.diff-positive`/`.diff-negative`/`.diff-neutral`)**
Estilo validado no mockup: card `var(--surface)` + borda `var(--line)`; badges de macro (`.sub-macro`) em `var(--surface2)` com valor em destaque e label pequeno `var(--muted2)`; badges de diferença usam os pares verde/vermelho da referência (`--green`/`--green-bg`/`--green-line` para ganho de proteína etc., `--red`/`--red-bg`/`--red-line` para perda) em vez das cores atuais de `.diff-positive`/`.diff-negative`. `.diff-neutral` usa `var(--muted)`.

**Exibição do alimento original (`.original-food-display`, `.macros-display`, `.macro-box`)**
Mesmo tratamento de card + macro-box que os cards de substituição, para consistência visual entre "original" e "opções".

**Aba do scanner (`.scanned-product`, `.product-header`, `.product-macros`, `.success-message`, `.error-message`, `.barcode-input-group`)**
Mesmo card escuro; `.success-message` usa os tokens verdes da referência (`--green`/`--green-bg`/`--green-line`), `.error-message` usa os vermelhos (`--red`/`--red-bg`/`--red-line`) — hoje essas mensagens provavelmente usam fundo sólido claro, precisam virar fundo translúcido sobre `--bg`.

**Estado vazio (`.empty-state`, `.empty-icon`)**
Mesmo texto/ícone, cores adaptadas ao tema escuro (`--muted` para o texto secundário).

**Painel de histórico (`.history-panel`, `.history-label`, `.history-list`)**
`.history-label` no padrão "eyebrow" da referência (`color:var(--pink); text-transform:uppercase; letter-spacing:0.12em; font-size:0.68rem; font-weight:800`) em vez do estilo atual.

## PWA (`manifest.json`)

Atualizar `theme_color` e `background_color` para `#0D0D0D`, para a tela de splash/instalação do PWA já nascer no tema escuro. Ícones (`icon-192.png`, `icon-512.png`) ficam como estão — fora de escopo.

## Fora de escopo

- Qualquer mudança de funcionalidade, dados (`DATABASE`, `taco-raw.json`), ou lógica de cálculo/filtro.
- Redesenho dos ícones do PWA.
- Adoção do padrão de tabela com cabeçalho rosa da referência (não há tabelas no Mapa de Trocas hoje).
- Mudança na estrutura de arquivos — continua tudo em `index.html` único, sem build, sem novas dependências.
- Service worker (`service-worker.js`) — nenhuma mudança na lista de cache; a troca de CSS/markup já está dentro do `index.html` cacheado existente.

## Restrições globais (herdadas do trabalho anterior, continuam valendo)

- Sem ferramentas de build, sem bundler, sem novas dependências npm/CDN.
- Um único arquivo `index.html` — não separar em `.js`/`.css`.
- Todo texto de interface em português (pt-BR) — sem mudanças de copy nesta spec, só de estilo.
- Deve continuar funcionando offline via o service worker existente, sem alterações na lista de URLs cacheadas.
- Sem framework de testes automatizado — verificação manual, em navegador (a app já tem um histórico de testes via Playwright ao vivo nesta mesma sessão/projeto, reaproveitável).
