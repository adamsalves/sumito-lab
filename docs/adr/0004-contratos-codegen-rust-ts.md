# ADR-0004: Contratos Rust→TS por codegen (sem espelho manual)

- **Status:** Aceito (2026-12-30)

## Contexto

O guardrail original pedia tipos "espelhados" à mão entre
`contracts.rs` e `contracts.ts`. Espelho manual deriva silenciosamente
(mudança em Rust não quebra TS até produção) — bug clássico de borda WASM.
Prompt v2 (§4.0) substitui o espelho por geração.

## Decisão

1. `crates/sumito-core/src/contracts.rs` é a **fonte única** dos tipos do
   protocolo e dos payloads (ADR-0005).
2. TypeScript em `web/src/lib/engine/contracts.ts` é **GERADO** — escolher
   **uma** ferramenta e fixar: `ts-rs` (derive direto) ou
   `schemars` → JSON Schema → TS. Critério: menor atrito no derive e saída
   estável para diff.
3. **Gate de CI:** script regenera os artefatos e falha com
   `git diff --exit-code` — drift quebra o gate, nunca chega a produção.
4. Arquivo gerado leva banner "GERADO — não editar".
5. Contrato antes do código: mudança de contrato entra como issue própria
   (PR pequeno) antes do PR que a consome.

## Consequências

- ✅ Drift impossível de passar despercebido; refatorações de contrato baratas.
- ✅ Um único lugar para alterar um payload.
- ⚠️ Dependência de mais uma crate/ferramenta de geração.
- ⚠️ Tipos TS gerados têm estilo próprio (sem refinamentos manuais) — aceito.
- **Referências:** prompt v2 §4.0 · ADR-0005 · M2.1.
