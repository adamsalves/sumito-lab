# ADR-0006: Busca determinística (seed, ordering, repetição, deadline)

- **Status:** Aceito (2026-12-30)

## Contexto

Um dojo precisa de comportamento reproduzível: mesmos inputs ⇒ mesmo lance
(testes, E2E, bug reports). Sem seed, o `noise_cp` torna cada busca única e
inviabiliza testes determinísticos. Sem move ordering, a poda alpha-beta
não entrega o orçamento de perf. Sem tratamento de repetição, bots fazem
shuffling infinito.

## Decisão

1. **Determinismo:** `SEARCH_BEST_MOVE` recebe `seed`; mesmo
   `(fen, weights, seed, depth)` ⇒ mesmo lance. `noise_cp` = ruído uniforme
   `[−noise, +noise]` aplicado **1× ao score final na raiz**, semeado por
   `hash(posição) ⊕ seed ⊕ ply`.
2. **Move ordering:** lance da TT → lances com captura → killers → history.
3. **Iterative deepening + TT** (política de substituição fixada, flag de
   exatidão); deadline por `time_ms` com devolução do **melhor parcial**
   (`completed: false`) — nunca estoura o orçamento.
4. **Repetição no caminho da busca = score 0** (anti-shuffle). O empate de
   jogo por 3 repetições é decisão do nível de estado (RULES.md R-28).
5. **Sem scores de mate no MVP** — `missed_win` usa limiar de cp (ADR-0008).
6. **Calibração:** CLI de self-play no core (`selfplay --games N --depth D`)
   gera matriz de win-rate entre presets; ferramenta de dev para tuning
   (presets com perfis distintos devem se separar estatisticamente).
7. **Budgets de perf** (medidos, nunca publicados sem metodologia):
   `LEGAL_MOVES`/`EVALUATE_POS` < 5 ms p95; busca casual decide dentro do
   `time_ms`; `perft(4)` < 1 s release. Bench via criterion no core.

## Consequências

- ✅ E2E e testes reprodutíveis com seed fixa; tuning guiado por dados.
- ✅ Bot nunca "dança" no lugar (repetição penalizada).
- ⚠️ Repetição via histórico de hashes custa memória O(profundidade) — OK.
- **Referências:** RULES.md §6, §8 · ADR-0002, ADR-0005, ADR-0009 · M1.
