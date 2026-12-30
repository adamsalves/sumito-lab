# ADR-0010: Puzzles auto-gerados — validação, dedupe e Leitner

- **Status:** Aceito (2026-12-30)

## Contexto

Puzzles derivados de blunders do próprio usuário só valem se a solução for
verdadeiramente única e verificada — um puzzle com segunda solução ou
diagnóstico raso ensina errado. O prompt v1 gerava puzzles sem pipeline de
qualidade e sem casa na persistência.

## Decisão

1. **Gatilho:** `severity ∈ {blunder, missed_win}` (ADR-0008) ⇒ candidato
   `(fen_before, best_move, avoid_move)`; lado a mover = o jogador.
2. **Validação antes de entrar na fila:**
   - `solution_line` verificada em **busca profunda** (≥ 2× a profundidade
     do diagnóstico, ou 3 s).
   - **Unicidade:** 2º melhor lance ≥ 100 cp pior; senão flag
     `multi_solution` → descartado por padrão.
   - **Dedupe** por hash da posição; máx. 3 puzzles por partida.
3. **Repetição espaçada (Leitner):** box 1–5, interval_days, due_at, lapses,
   ease; acerto escala o intervalo, falha volta e sobe revisão. Estado mora
   na store `puzzles` (ADR-0007); fila do dia = índice por `due_at`.
4. **Onboarding:** 6–10 puzzles curados + 1 replay demo embutidos como seed
   data do build — primeira execução nunca vazia.
5. Fase 2: o batch Python pode **gerar** candidatos adicionais, mas o
   pipeline de validação (este ADR) é **o mesmo** para origem manual ou
   automática.

## Consequências

- ✅ Puzzles confiáveis; treino com valor pedagógico comprovado.
- ⚠️ Validação profunda custa CPU — roda em background (lane deep, ADR-0005).
- ⚠️ Dedupe conservador pode descartar puzzles legítimos parecidos — aceito.
- **Referências:** prompt v2 §5.3 · RULES.md · ADR-0005, ADR-0007, ADR-0008 ·
  M5.
