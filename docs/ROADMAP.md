# ROADMAP — Sumito Lab

> Marcos da Fase 1 (MVP local-first) e Fase 2. Fonte: prompt v2 (§7) aprovado
> pelo dono em 2026-12-30. Cada marco tem issues próprias no GitHub; PRs
> pequenos (commits atômicos, checkpoint verde por bloco).

## Fase 1 — MVP local-first

| Marco | Conteúdo | Demo / DoD |
|---|---|---|
| **M0** | `RULES.md` + `sumito-core`: coordenadas, Aba-FEN v2, movegen, `perft` pinado, propriedades, fuzz | Suíte de regras + perft verdes (T-01..T-16) |
| **M1** | Motor: breakdown, alpha-beta + ordering, ID + TT + deadline, determinismo seeded, presets, self-play | Bench dentro dos budgets; presets separados no self-play |
| **M2** | WASM + Worker + protocolo: contratos codegenados, glue completo, envelope/generation/lanes | E2E determinístico no browser com seed fixa |
| **M3** | Tabuleiro SVG + modo Jogar: interação (ADR-0011), autosave, retomada, telemetria local | Partida completa vs bot até 6 capturas, zero ilegalidade; reload retoma |
| **M4** | Dojo: replay DAG (fork/undo/anotações), overlays reais (`ANALYZE_THREATS`), heatmap, breakdown, presets | Fork/undo/anotação sobrevivem a reload; overlays = saída do engine |
| **M5** | Puzzles: geração por blunder, validação, Leitner, tela de treino, onboarding | Ciclo completo gera→valida→treina→agenda |

## DoD do MVP (checklist de aceite)

- [ ] Fuzz seeded de 10k jogos vs 3 presets sem violação de regra.
- [ ] Reload no meio da partida retoma estado exato.
- [ ] Overlays do Dojo = saída real do engine (não desenhados à mão).
- [ ] Replay: fork, undo e anotação sobrevivem a reload; DAG sem clonar.
- [ ] Blunder ⇒ puzzle gerado, validado e agendado (Leitner).
- [ ] Contratos gerados idênticos (gate de CI verde).
- [ ] Budgets de perf medidos e anotados (com metodologia).
- [ ] Telemetria 100% local por padrão.

## M6 — Publicação web (pós-MVP, pré-Fase 2)

| Marco | Conteúdo | Demo / DoD |
|---|---|---|
| **M6** | Build estático (`wasm-pack` + SvelteKit `adapter-static`) e deploy contínuo em hospedagem gratuita (GitHub Pages; Cloudflare Pages como alternativa) | URL pública jogável: partida vs bot completa, retomada de partida funcionando; CI de deploy verde; custo R$ 0 |

> Publicar é deploy de site estático — a arquitetura local-first (ADR-0001)
> não exige backend na publicação; telemetria continua 100% local (ADR-0008).

## Fase 2 — pós-MVP (incremental, só depois do MVP)

- **Backend Go + PostgreSQL:** auth, sync idempotente de replays, ingestão de
  `TelemetryBatch` com `idempotency_key`, entrega de puzzles curados,
  scaffold de WebSocket para PvP.
- **Batch Python:** telemetria → `weights_json` (deltas clampados ±0.30) +
  puzzles pessoais adicionais — sempre pelo pipeline de validação do M5.

## Fluxo de trabalho

Issues seguem o fluxo do projeto: evidências (measurer) → plano postado na
issue → **aprovação do dono** → implementer → commits atômicos. Nenhuma
issue começa sem plano aprovado. Documentação de decisões: `docs/adr/`.
