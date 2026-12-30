# ADR-0007: Persistência IndexedDB (stores, migrations, DAG de replay)

- **Status:** Aceito (2026-12-30)

## Contexto

O prompt v1 listava 3 stores mas não tinha onde guardar puzzles (que o
próprio fluxo gera) nem settings; faltavam migrations, `meta` de replay e o
propósito do `annotations_index`. Autosave e retomada de partida exigem
escrita por lance barata.

## Decisão

DB `sumito_lab_db` com **migrations versionadas** (upgrade paths testados
com dados sintéticos; upgrades aditivos) e 5 stores:

1. **`replays`** — `ReplayTreeDoc`: `id`, `meta` (mode, result,
   `origin: live|imported|dojo|puzzle`, players, engine/ruleset_version,
   datas), `nodes[]` (DAG normalizado: id, parent_id, ply, fen v2, move
   estruturado, origin, comment, eval_cp, breakdown, error_tags), `mainline_id`.
   A partida em andamento é um doc com `origin: live`, `result: ongoing`.
2. **`annotations_index`** — denormalização para listagem global de lances
   anotados/tagueados entre replays; rebuild **idempotente** em upgrade e
   sob demanda.
3. **`puzzles`** — fen, solution_line, avoid_move, theme_tags, source
   (curated|auto), verified, SRS Leitner (box 1–5, interval, due_at, lapses,
   ease); índices por `due_at` e `source`.
4. **`settings`** — chave/valor: preset base do adaptive, prefs de UI/áudio,
   opt-in de telemetria, limites de empate.
5. **`sync_queue`** — outbox idempotente: idempotency_key, kind
   (telemetry|replay|puzzle_result), payload, attempts, next_retry_at;
   backoff exponencial (teto 1 h); > 10 tentativas ⇒ `quarantined`
   (nunca descarte silencioso).

Autosave: cada lance confirmado grava em transação curta; reload retoma a
partida exata.

## Consequências

- ✅ Offline-first real; retomada de partida e de treino.
- ✅ Puzzles têm casa própria com estado de SRS.
- ⚠️ Migrations exigem disciplina (teste com dados sintéticos a cada versão).
- ⚠️ DAG normalizado evita clonar histórico mas exige joins na renderização.
- **Referências:** prompt v2 §5 · ADR-0003 (FEN v2), ADR-0008, ADR-0010 ·
  M3, M4.
