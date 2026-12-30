# ADR-0002: Crate core puro + glue WASM (Rust)

- **Status:** Aceito (2026-12-30)

## Contexto

O motor precisa ser determinístico, testável sem browser e profileável
nativamente; a borda WASM é só transporte. Compilar tudo num crate único
misturaria lógica de jogo com serialização e impediria bench/cargo-test
nativo limpos. (Prompt v2 §3.1.)

## Decisão

1. **Dois crates** no workspace:
   - `crates/sumito-core` — puro e determinístico: regras (RULES.md),
     bitboards, Zobrist, busca, heurística, `perft`, bench e CLI de
     self-play. Sem dependência de WASM nem de serialização.
   - `crates/sumito-wasm` — cola fina `wasm-bindgen`: parse/render de FEN e
     notação **na borda**, mapeamento request/response do protocolo
     (ADR-0005). Zero lógica de jogo.
2. **Serialização JSON apenas na borda** do WASM — nunca dentro dos loops
   de busca.
3. Bitboards `black: u64` / `white: u64`, bit `i` = casa de índice `i`
   (RULES.md R-05); bits 61–63 sempre 0 (invariante testado); tabelas
   pré-computadas de vizinhos e bordas.
4. Zobrist com sementes **constantes versionadas no código** (determinismo
   entre builds); turno incluído no hash (RULES.md R-37).

## Consequências

- ✅ `cargo test`/`cargo bench`/self-play rodam nativos, rápidos, sem browser.
- ✅ Mutação/perft/perf medidos no core, onde a métrica é estável.
- ⚠️ Duplicação mínima de parsing (core testa estruturas, wasm testa borda).
- **Referências:** RULES.md §2, §8 · ADR-0003, ADR-0005, ADR-0006 · M0–M2.
