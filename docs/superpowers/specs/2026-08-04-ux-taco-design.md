# FG Mapa de Trocas — Melhoria de UX + Migração para TACO

> Status: implementado em 2026-08-05.

Data: 2026-08-04

## Contexto

FG Mapa de Trocas é um PWA de página única (`index.html`, sem build) usado
pelos alunos da FGT para calcular substituições alimentares equivalentes por
macronutrientes, sozinhos, no próprio celular. Hoje tem três abas: Trocas
Alimentares (calculadora manual), Escanear Produto (código de barras via
Open Food Facts) e Foto do Prato (não funcional).

## Objetivo

Melhorar a UX para uso autônomo pelo aluno (sem o professor por perto) e dar
credibilidade aos dados nutricionais, migrando a base de alimentos para a
Tabela Brasileira de Composição de Alimentos (TACO, 4ª edição, 2011).

## Fora de escopo nesta rodada

- TBCA (USP) — fica para uma etapa futura.
- Aba "Foto do Prato" com IA de visão — removida por enquanto.
- Compartilhar/exportar resultado (WhatsApp, PDF, etc.).
- Qualquer mudança de arquitetura de build (continua HTML/CSS/JS único).

## Arquitetura

Mantém o padrão atual: um único `index.html` com CSS e JS inline, sem
dependências novas além da já existente (`html5-qrcode` via CDN). Isso é
deliberado — o projeto é publicado por upload manual no GitHub, e um arquivo
único evita o risco de subir arquivos dessincronizados. O service worker
(`service-worker.js`) continua cacheando o app para uso offline; não precisa
mudar, exceto se o nome dos assets cacheados mudar.

## 1. Migração de dados para TACO

### Fonte e extração

`05_MATERIAIS/Tabela-TACO_2011.pdf` é um PDF escaneado (sem camada de texto
— confirmado via `pdftotext`, saída vazia). Os dados serão extraídos
visualmente, página por página, da "Tabela 1. Composição de alimentos por
100 gramas de parte comestível: Centesimal, minerais, vitaminas e
colesterol", que traz Energia (kcal), Proteína (g), Lipídeos (g) e
Carboidrato (g) — os 4 macros que o app usa.

Essa tabela está organizada em páginas alternadas do PDF (macros / minerais
e vitaminas), com ~31 alimentos por página de macros, cobrindo os ~597
alimentos numerados da TACO. As páginas de macro relevantes começam na
página 29 do PDF (itens 1–31) e seguem de 2 em 2 páginas.

Cada alimento é transcrito com: número TACO, nome, energia, proteína,
lipídeos, carboidrato. Durante a transcrição, entradas de preparações
excessivamente específicas de pesquisa (nomes técnicos que não ajudam um
aluno a montar uma troca prática) são omitidas; a lista final de omissões,
se houver, é registrada no commit da migração para poder ser revisada.

### Esquema de dados (novo campo)

Cada item de `DATABASE` ganha um campo `fonte`:

```js
{ id, nome, grupo, cal, prot, carb, gord, unidadeGramas, unidadeNome, fonte: "TACO 2011" }
```

Suplementos e industrializados sem equivalente TACO mantêm seus valores
atuais com `fonte: "Rótulo do fabricante"`.

### Reconciliação com a base atual

- **Item já existe e tem equivalente claro na TACO** (por nome/descrição):
  atualiza `cal/prot/carb/gord` para o valor oficial da TACO, **mantém**
  `unidadeGramas`/`unidadeNome` curados manualmente (a TACO não traz porção
  prática, só "por 100g").
- **Item da TACO sem equivalente atual**: adicionado como novo item.
  `unidadeGramas: 100`, `unidadeNome: "porção"` como padrão, já que não há
  dado de porção prática na fonte.
- **Item atual sem equivalente na TACO** (suplementos, industrializados de
  marca): mantido como está.

Resultado esperado: base cresce de ~300 para a casa de ~550–590 alimentos
(descontando sobreposições e itens irrelevantes para troca alimentar).

### Classificação automática de grupo

Alimentos novos vindos da TACO não têm o campo `grupo`
(PROTEÍNA/CARBOIDRATO/GORDURA) usado pela lógica de substituição. Classifica
automaticamente pelo macro que mais contribui em calorias:

```js
protCal = prot * 4
carbCal = carb * 4
gordCal = gord * 9
grupo = maior entre os três → PROTEÍNA, CARBOIDRATO ou GORDURA
```

Mesma lógica já usada hoje para classificar produtos escaneados via Open
Food Facts (`onScanSuccess`), só que consistente e reaproveitada como
função única em vez de duplicada.

## 2. Busca de alimento por texto

Substitui o `<select>` com ~300+ `<option>` por um combobox customizado
(vanilla JS, sem lib nova):

- Campo de texto que filtra a lista conforme o aluno digita (busca por
  substring, sem acento-sensibilidade — "acucar" encontra "açúcar").
- Lista de sugestões abaixo do campo, agrupada por categoria
  (PROTEÍNA/CARBOIDRATO/GORDURA), com no máximo ~8 resultados visíveis por
  vez (scroll para o resto).
- Funciona por toque (mobile) e teclado (setas + Enter), com `role="combobox"`
  e atributos ARIA básicos para leitor de tela.
- Ao selecionar, preenche o campo com o nome do alimento e guarda o `id`
  internamente (mesma lógica atual que hoje lia `food-select.value`).

Rejeitei `<datalist>` nativo pelo suporte inconsistente em Safari/iOS, e uma
lib externa (ex. Choices.js) por adicionar dependência de CDN sem
necessidade real dado o tamanho do problema.

## 3. Histórico de trocas recentes

- Cada cálculo de troca bem-sucedido (manual ou via scanner) salva uma
  entrada no `localStorage` (`fgt_historico`): nome do alimento, quantidade,
  unidade, timestamp. Mantém as últimas 10, mais recente primeiro.
- Exibido como uma lista compacta (chips ou cards pequenos) próxima à
  calculadora. Tocar numa entrada repreenche o formulário e recalcula.
- Sem histórico → seção não aparece (sem estado vazio feio).
- Puramente local ao aparelho; sem sincronização entre dispositivos.

## 4. Correções e limpeza (efeito colateral necessário do trabalho acima)

- **Bug do auto-match**: o alimento original nunca mais aparece na própria
  lista de substituições (hoje aparece porque o filtro por grupo não exclui
  o id de origem).
- **Remove a aba "Foto do Prato"** e todo o código morto associado
  (`analisarFoto`, `handlePhotoSelect`, etc.) — fica só Trocas e Scanner.
- **Unifica `calcularSubstituicoes` e `calcularSubstituicoesEscaneado`** em
  um único fluxo que recebe os valores já calculados, eliminando duplicação.
- **Troca `switchTab(tab)` que depende de `window.event` global** por uma
  versão que recebe o elemento clicado explicitamente — mais robusto entre
  navegadores.

## 5. Verificação

Sem framework de teste automatizado no projeto (nem faz sentido introduzir
um agora). Verificação manual no navegador, cobrindo:

- Calcular trocas com alimentos migrados da TACO e conferir que os valores
  batem com o PDF de origem (amostragem, não 100% dos itens).
- Confirmar que o alimento buscado nunca aparece na própria lista de
  resultados.
- Buscar alimento por texto parcial, com e sem acento, em viewport mobile
  estreito (ex. 375px).
- Repetir uma troca a partir do histórico e confirmar que os valores batem
  com o cálculo original.
- Recarregar a página offline (DevTools → Offline) e confirmar que o app
  ainda abre (service worker).
- Escanear/produto via código de barras continua funcionando após a
  unificação das funções de cálculo.

## Riscos conhecidos

- **Transcrição manual da TACO**: risco de erro humano ao ler ~590 linhas
  de tabela escaneada. Mitigação: amostragem de verificação cruzada com o
  PDF ao final: reler algumas linhas aleatórias.
- **Itens sem porção prática** (os novos vindos só da TACO) terão UX pior
  nesse campo específico (só "100g") até serem curados manualmente no
  futuro — aceito como trade-off consciente.
