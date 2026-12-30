# ADR-0001: Arquitetura local-first client-heavy

- **Status:** Aceito (2026-12-30)

## Contexto

O Sumito Lab é um jogo de treino deliberado (dojo) que exige computação
determinística de alta frequência (movegen, busca, overlays por lance) com
UI sempre responsiva, e persistência que sobreviva offline. Um backend
tradicional oneraria latência, custo e privacidade sem agregar valor no
MVP. Decisões herdam do prompt v2 (§3) aprovado pelo dono.

## Decisão

1. **O motor roda 100% no cliente**: Rust→WASM dentro de um Web Worker;
   a UI nunca espera rede para jogar.
2. **IndexedDB é a fonte de verdade local** (replays, puzzles, settings,
   telemetria). Sincronização é opcional e futura.
3. **Backend Go + PostgreSQL é Fase 2 incremental** e fica **fino**: auth,
   sync de replays, entrega de puzzles curados e ingestão idempotente de
   telemetria. WebSockets apenas para PvP futuro.
4. **Adaptação/ML (Python) é Fase 2 offline/batch** — nunca no caminho do
   lance.
5. Frontend: SvelteKit + TypeScript + SVG em camadas; áudio via Web Audio API.

## Consequências

- ✅ Jogo e dojo funcionam offline; latência de lance = custo local.
- ✅ Privacidade por padrão: telemetria só sai com opt-in (ADR-0008).
- ⚠️ Dois contratos para manter sincronizados (Rust↔TS) — mitigado por
  codegen (ADR-0004).
- ⚠️ Sync multi-dispositivo fica para Fase 2; conflitos resolvíveis pela
  natureza apend-only da árvore de replay (ADR-0007).
- **Referências:** RULES.md · prompt v2 §3 · milestones M0–M5 (Fase 1),
  "Fase 2" (backend/Python).
