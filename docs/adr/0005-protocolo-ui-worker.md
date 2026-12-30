# ADR-0005: Protocolo UI ↔ Web Worker (envelope, generation, lanes)

- **Status:** Aceito (2026-12-30)

## Contexto

O worker é single-thread: enquanto a busca roda, `CANCEL` não é processado
— a "flag atômica" do prompt v1 só funciona com SharedArrayBuffer/Atomics
(que exige COOP/COEP, fora do MVP). Sem um contrato de mensagens versionado,
cada lado inventaria shapes e o overlay poderia travar a busca do usuário.

## Decisão

1. **Envelope versionado** em toda mensagem:
   `{ v: 1, type, request_id, generation, payload }`. `generation` incrementa
   a cada lance/undo/branch e **descarta respostas obsoletas na UI**.
2. Requests: `INIT`, `LEGAL_MOVES`, `EVALUATE_POS`, `SEARCH_BEST_MOVE`,
   `ANALYZE_THREATS`, `CANCEL`. Responses: `READY`, `LEGAL_MOVES_RESULT`,
   `EVAL_RESULT`, `BEST_MOVE_RESULT`, `THREATS_RESULT`, `CANCELLED`, `ERROR`.
   Payloads por tipo fixados no prompt v2 §4.B e gerados pelo codegen
   (ADR-0004); `ERROR` com enum de códigos (`INVALID_FEN`, `ILLEGAL_STATE`,
   `BUSY`, `MALFORMED`, `INTERNAL`).
3. **Convenções de eval:** `cp` sempre **do lado a mover**, clamp ±1500,
   sem scores de mate no MVP.
4. **Cancelamento honesto:** `CANCEL` é best-effort (checado entre iterações
   de aprofundamento e contra deadline). **A garantia de corretude é o
   descarte por `generation`** — pior caso é CPU desperdiçada, nunca
   comportamento errado. SAB/Atomics fica como melhoria futura opcional.
5. **Lanes:** busca iniciada pelo usuário **preempta** overlays em background
   (fila priorizada ou duas lanes fast/deep). Overlays pausam durante busca
   do usuário.
6. **Recuperação:** `onerror` do worker ⇒ re-`INIT` (confere
   `engine_version`), repede `LEGAL_MOVES`; nunca estado zumbi.
7. `SEARCH_BEST_MOVE` leva `seed` (determinismo, ADR-0006) e `time_ms`;
   estourou deadline ⇒ devolve melhor parcial com `completed: false`.

## Consequências

- ✅ UI nunca aplica lance obsoleto; resiliência a crash de worker.
- ✅ Overlays não atrasam a jogada do usuário.
- ⚠️ Cancelamento não economiza 100% da CPU do trabalho em curso (aceito).
- **Referências:** prompt v2 §4.B · ADR-0002, ADR-0004, ADR-0006 · M2.
