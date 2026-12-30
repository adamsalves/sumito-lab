# ADR-0008: Telemetria por lance, tags de erro e privacidade

- **Status:** Aceito (2026-12-30)

## Contexto

O diagnóstico do dojo (severidade, tags, puzzles pessoais) precisa de
definições determinísticas — thresholds soltos geram tags não reprodutíveis
e puzzles inválidos. O prompt v1 nomeava severidades/tags sem valores.
Telemetria num produto local-first também exige regra de privacidade
explícita.

## Decisão

1. **Versionamento obrigatório:** `schema_version`, `engine_version`,
   `ruleset_version` em todo batch; Δcp medido com o **mesmo motor/weights**
   nas duas pontas (engine_version fixado por replay).
2. **Por lance:** ply, fen_before, move_played, best_move, eval_before/after/
   delta_cp, severity, think_time_ms, quadrant, error_tags, breakdown_delta,
   best_enemy_reply.
3. **Severidade** (perda = max(0, antes − depois), do lado a mover):
   `best` (perda < 30), `inaccuracy` ≥ 50, `mistake` ≥ 120, `blunder` ≥ 300;
   `missed_win`: antes ≥ +300 e depois < +100. Final = mais grave.
4. **`quadrant`** = setor radial da casa de destino relativo a E5
   (`E/NE/NW/W/SW/SE` ou `center`).
5. **Tags determinísticas** com thresholds fixos no código (calibráveis):
   missed_sumito_out, missed_sumito (swing ≥ 100), allowed_sumito_out
   (swing ≥ 100), edge_exposure (≥ 2 peças a 1 casa da borda, atacáveis),
   overextension (edge_risk +15 cp sem compensação), broken_cohesion
   (cohesion ≤ −16 cp), passive_broadside, time_pressure_slip
   (think_time < 1/3 da mediana móvel), tunnel_vision (3º lance na mesma
   região com opção distinta ≥ 150 cp).
6. **Blunder/missed_win derivam candidato de puzzle** sujeito ao pipeline de
   validação (ADR-0010).
7. **Privacidade:** telemetria é **100% local por padrão**; sai do
   dispositivo apenas com opt-in explícito (settings) via `sync_queue`.
   Fase 2: ingestão no backend com `idempotency_key`.

## Consequências

- ✅ Diagnóstico reprodutível e auditável; puzzles nascem de evidência.
- ⚠️ Thresholds iniciais são hipóteses — calibrar com dados, nunca no escuro.
- **Referências:** prompt v2 §4.D · ADR-0006 (seed/determinismo), ADR-0007
  (sync_queue), ADR-0010 · M3 (coleta), M5 (consumo).
