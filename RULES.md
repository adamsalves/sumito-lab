# RULES.md — Regras do Sumito (Abalone)

> **ruleset_version: `sumito-1.1`** · Fonte canônica das regras do Sumito Lab.
> Toda implementação (motor, UI, puzzles) valida contra este documento.
> Rastreabilidade: **R-XX** = regra · **T-XX** = teste (matriz na §9).
> Criado em 2026-12-30 a partir do prompt v2 (§2). `sumito-1.1` (2026-12-30):
> pinagem de R-33/R-34 contra fontes primárias (layouts daisy) — nenhuma
> regra alterada. Alterações exigem novo `ruleset_version` e revisão dos
> golden files.

## 1. Tabuleiro e material

- **R-01** — Tabuleiro hexagonal de **61 casas** (hexágono de lado 5: anéis de
  1+6+12+18+24 casas em torno do centro).
- **R-02** — Cada jogador tem **14 mármores**: `black` (b) e `white` (w).
- **R-03** — Na posição padrão, **black ocupa o topo** (linhas I–G) e white a
  base (linhas A–C). **Black joga primeiro**; alternância estrita.

## 2. Coordenadas (canônicas)

- **R-04 Notacional** — linhas `I` (topo, 5 casas) até `A` (base, 5 casas);
  números `1..9` por linha, da esquerda para a direita. `E5` é o centro.
- **R-05 Linear (bitboard)** — índices `0..60`, row-major I→A, esquerda→direita:

  | Linha | Casas      | Índices |
  |-------|------------|---------|
  | I     | I5–I9 (5)  | 0–4     |
  | H     | H4–H9 (6)  | 5–10    |
  | G     | G3–G9 (7)  | 11–17   |
  | F     | F2–F9 (8)  | 18–25   |
  | E     | E1–E9 (9)  | 26–34   |
  | D     | D1–D8 (8)  | 35–42   |
  | C     | C1–C7 (7)  | 43–49   |
  | B     | B1–B6 (6)  | 50–55   |
  | A     | A1–A5 (5)  | 56–60   |

  `I5 = 0` (topo-esquerda), `A5 = 60` (baixo-direita), **`E5 = 30`** (bit central).
- **R-06 Axial/cúbica** — `(q, r, s)` com `q + r + s = 0`, `E5 = (0,0,0)`,
  `max(|q|,|r|,|s|) ≤ 4`. Conversão: `q = n − 5`; `r` por linha:
  I=−4, H=−3, G=−2, F=−1, E=0, D=+1, C=+2, B=+3, A=+4; `s = −q − r`.
- **R-07 Direções** — **exatamente 6**: `E, W, NE, NW, SE, SW`. **Não existem
  N/S puros** (linhas escalonadas). Deltas axiais:

  | Direção | Significado             | Delta (dq, dr, ds) |
  |---------|-------------------------|--------------------|
  | `E`     | leste (número +1)       | (+1, 0, −1)        |
  | `W`     | oeste (número −1)       | (−1, 0, +1)        |
  | `NE`    | cima-direita (n +1)     | (+1, −1, 0)        |
  | `SW`    | baixo-esquerda (n −1)   | (−1, +1, 0)        |
  | `NW`    | cima-esquerda (n igual) | (0, −1, +1)        |
  | `SE`    | baixo-direita (n igual) | (0, +1, −1)        |

- **R-08** — As três representações (notacional, linear, axial) são **bijetivas**
  sobre as 61 casas; a fonte da verdade é o teste T-01 (contratos do motor).

## 3. Notação de posição — Aba-FEN v2

- **R-09 Gramática** — `<board> <turn> <captured_b>:<captured_w> <ply>
  <setup_tag> [quiet_plies]`
  - `<board>`: 9 linhas I→A separadas por `/`; `b`/`w` para mármores e dígitos
    `1..9` para sequências de casas vazias.
  - `<turn>`: `b` ou `w` (lado a mover).
  - **R-10** — `captured_b` = **peças pretas perdidas** (empurradas para fora
    pelo oponente); `captured_w` idem para brancas. Cruzamento obrigatório:
    `captured_b == 14 − popcount(black)` (T-05).
  - `<ply>`: número de lances jogados desde o início (0 na posição inicial).
  - `<setup_tag>`: `std` | `belgian_daisy` | `french_daisy` | `custom` (§7).
  - **R-11** — `[quiet_plies]` (opcional, default 0): plies consecutivos sem
    captura, `0..50`; zera após qualquer captura (R-30). FENs de 5 campos
    permanecem válidas (retrocompatível).
- **R-12** — Posição inicial padrão:
  `bbbbb/bbbbbb/2bbb2/8/9/8/2www2/wwwwww/wwwww b 0:0 0 std 0`
- **R-13** — Round-trip obrigatório: `FEN → posição → FEN` idêntico byte a byte
  (golden files, T-04).

## 4. Notação de lances (lossless)

- **R-14 Gramática:**

  ```ebnf
  lance    = unico | grupo ;
  unico    = casa, ":", casa ;              (* 1 mármore; destino define distância 1–3 *)
  grupo    = span, ">", dir, [dist], ["x"] ;
  span     = casa, "-", casa ;              (* extremos do grupo: 2 ou 3 mármores contíguos *)
  dist     = "2" | "3" ;                    (* apenas inline; omitida = 1 *)
  ```

- **R-15 Desambiguação** — span **paralelo** a `dir` ⇒ inline; **perpendicular**
  ⇒ broadside; um único mármore ⇒ formato `:`.
- **R-16** — Exemplos válidos:
  - `G3:E4` — 1 mármore de G3 a E4 (2 casas, via F4).
  - `G3-G5>E` — grupo de 3, inline, 1 casa.
  - `G3-G5>E2` — grupo de 3, inline, 2 casas (caminho vazio).
  - `C3-C5>NE` — broadside de 3 (span perpendicular a NE).
  - `E7-E8>Ex` — grupo de 2 empurra a peça em E9 para fora (captura).
- **R-17** — Round-trip obrigatório: `lance → string → lance` idêntico
  (golden files, T-12). Exemplos de sintaxe que não correspondem a posição
  legal **não** entram em golden files.

## 5. Lances legais

- **R-18 Grupo** — todo lance move um grupo de **1 a 3 mármores da mesma
  cor, contíguos e em linha reta**. Direção de movimento: uma das 6 (R-07).
- **R-19 Inline sem contato** — o grupo avança **1 a 3 casas ao longo do
  próprio span**; **todas** as casas do caminho devem estar vazias.
  **Proibido saltar** sobre qualquer mármore (próprio ou inimigo).
- **R-20 Inline com contato (sumito)** — a frente do grupo encosta uma
  **cadeia inimiga contígua** de `k` mármores no mesmo eixo; exige
  **superioridade estrita**: `k < n` (n = tamanho do grupo). 2 empurram 1;
  3 empurram 1 ou 2; 1 não empurra nada.
- **R-21 Casa atrás da cadeia** — a casa imediatamente à frente do último
  mármore da cadeia (na direção do empurrão) deve estar **vazia ou fora do
  tabuleiro**. Se contém **qualquer** mármore (próprio ou inimigo), o lance
  é **ilegal**.
- **R-22 Empurrão avança 1 casa** — grupo e cadeia deslizam juntos
  **exatamente 1 casa**. **Não existe empurrão em lance de 2–3 casas**: lance
  longo exige caminho 100% vazio.
- **R-23 Expulsão (captura)** — o último mármore da cadeia empurrado para
  fora do tabuleiro é **capturado**: incrementa `captured` do lado que
  perdeu e zera `quiet_plies`.
- **R-24 Broadside** — grupo de **2 ou 3** mármores move **exatamente 1
  casa** **perpendicular** ao span, para casas todas **vazias**.
- **R-25 Broadside nunca empurra e nunca captura.**
- **R-26 Proibições gerais** — saltar qualquer mármore; empurrar mármore
  próprio; empurrar cadeia com `k ≥ n`; broadside com destino ocupado;
  mover mármores do oponente; mover grupo não contíguo ou fora de linha.

## 6. Fim de jogo

- **R-27 Vitória** — primeiro a **capturar 6 mármores** do oponente
  (`captured_b ≥ 6` ⇒ white vence; `captured_w ≥ 6` ⇒ black vence).
- **R-28 Empate por repetição** — a mesma **posição** (configuração de
  mármores + lado a mover) pela **3ª vez** ⇒ empate.
- **R-29 Empate por quietude** — `quiet_plies ≥ 50` ⇒ empate (limite padrão,
  configurável em settings).
- **R-30 Reset de quietude** — qualquer captura zera `quiet_plies`.
- **R-31 Resign** — encerra com derrota do resignador; registrado no meta
  do replay (`result`).

## 7. Setups (`setup_tag`)

- **R-32 `std`** — posição clássica (R-12): black com linhas cheias I–H e
  nariz central em G5–G7; white espelhado na base. 14 por cor.
- **R-33 `belgian_daisy`** — layout de torneio desde 1999 (Federação Belga de
  Abalone): **4 hexágonos de 7 mármores** (centro + 6 vizinhas), cores
  alternadas nos pares diagonais — **preto em NE-SW** (centros `h8`/`b2`),
  **branco em NW-SE** (centros `h5`/`b5`); linhas F–D vazias. FEN:

  ```
  ww1bb/wwwbbb/1ww1bb1/8/9/8/1bb1ww1/bbbwww/bb1ww b 0:0 0 belgian_daisy 0
  ```

  Fontes: diagrama rotulado do Abalone Online (21/02/2015) · foto oficial do
  site Abalone S.A. ("Belgian Daisy", Federação Belga) · PlayStrategy (fork
  lichess), Abalassembly e gym-abalone — idênticos célula a célula.
  Simétrica a 180° com cores conservadas; troca cores sob espelho horizontal
  (os campos partem de formas isomorfas — justa).
- **R-34 `french_daisy`** — "marguerite française" (Abalone Online, 2018):
  idem R-33 (4 hexágonos de 7), formato "trèfle" — **preto ao Norte e ao
  Sul** (centros `g6`/`c4`), **branco a Oeste e a Este** (centros `e3`/`e7`);
  linhas I e A vazias. FEN:

  ```
  5/2bb2/2bbb2/1wwbbww1/1www1www1/1wwbbww1/2bbb2/2bb2/5 b 0:0 0 french_daisy 0
  ```

  Fontes: diagrama rotulado do Abalone Online (26/01/2018, ilustrando os 8
  sumitos 3v2 do início — 4 por campo) · Abalassembly (validada pelo rejeu
  integral da partida MiGs n. 31299: 31 lances Aba-Pro, todos legais, 6-5) ·
  gym-abalone (célula a célula; único erro, `g4`, desmentido pelas 3
  simetrias). Simetrias: 180°, espelho horizontal (e1-e9) e vertical
  (i7-g6-e5-c4-a3), todas conservando cores — a posição é a mesma sob
  qualquer orientação; os dois campos partem de formas diferentes.
- **R-35 `custom`** — qualquer posição válida com 14 mármores por cor
  (sandbox/laboratório), validada pelos invariantes de material.

## 8. Estado determinístico

- **R-36 Capturas deriváveis** — `captured_x = 14 − popcount(cor)`; o campo
  do FEN é redundante e serve de cross-check (T-05).
- **R-37 Hash de posição** — Zobrist inclui **turno**; sementes são
  **constantes versionadas** (determinismo entre builds). Repetição (R-28)
  é detectada pelo histórico de hashes do estado/replay — **não** vai no FEN.

## 9. Matriz de rastreabilidade regra → teste

| Teste  | Valida                                          | Regras          |
|--------|-------------------------------------------------|-----------------|
| T-01   | 61 casas bijetivas notacional↔linear↔axial      | R-04, R-05, R-06, R-08 |
| T-02   | Vizinhança: 6 vizinhos por casa interna         | R-07            |
| T-03   | Direções ↔ deltas bijetivos; ausência de N/S    | R-07            |
| T-04   | Aba-FEN round-trip golden (std, daisies, quiet_plies) | R-09..R-13, R-33, R-34 |
| T-05   | Capturas ↔ popcount (cross-check)               | R-10, R-36      |
| T-06   | Inline sem contato 1–3 casas, caminho vazio     | R-18, R-19      |
| T-07   | Proibição de salto                              | R-19, R-26      |
| T-08   | Broadside legal/ilegal                          | R-24, R-25, R-26 |
| T-09   | Sumito legal (k<n, contato, casa atrás)         | R-20, R-21, R-22 |
| T-10   | Sumito ilegal (k=n, atrás ocupado, própria)     | R-20, R-21, R-26 |
| T-11   | Expulsão: captured + reset de quiet_plies       | R-23, R-30      |
| T-12   | Notação de lances round-trip golden             | R-14..R-17      |
| T-13   | Simetria 180°: legal↔legal (proptest)           | §5 todo         |
| T-14   | Perft std pinado (d1–d4)                        | §5 todo         |
| T-15   | Fim de jogo: 6 capturas, 3 repetições, 50 quiet, resign | R-27..R-31 |
| T-16   | Fuzz + replays de referência (10k jogos seeded) | todas           |

Testes T-01..T-16 são implementados em **M0** (issues do milestone
"M0 — Núcleo de regras") e rodam no gate de CI.

## 10. Glossário

- **Inline** — lance ao longo do eixo do span do grupo.
- **Broadside** — lance perpendicular ao span (1 casa, nunca empurra).
- **Sumito** — empurrão de cadeia inimiga com superioridade estrita (`k < n`).
- **Cadeia** — sequência contígua de mármores inimigos na frente do grupo.
- **Expulsão/captura** — mármore empurrado para fora do tabuleiro.
- **Span** — extensão do grupo (extremos `from-to` na notação).
- **Quiet plies** — lances consecutivos sem captura (contador de quietude).
- **Dojo** — modo de treino do Sumito Lab (sparring, puzzles, sandbox).
