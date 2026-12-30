# ADR-0003: Coordenadas canônicas, Aba-FEN v2 e notação de lances lossless

- **Status:** Aceito (2026-12-30)

## Contexto

O prompt v1 deixava implícitos três contratos que causam bugs caros em
movegen: a tabela linear/axial, o sentido de `captured_b` e uma notação de
lances que **perdia a distância** de grupos multi-casa (`G3-G5>E` podia ser
1, 2 ou 3 casas). Também faltavam vitória/empate no formato. A fonte canônica
agora é o RULES.md (ruleset `sumito-1`).

## Decisão

1. **Coordenadas pinadas** (RULES.md §2): linear índice 0 = I5 … 60 = A5,
   `E5 = bit 30`; axial `q = n − 5`, `r` por linha (I=−4 … A=+4);
   **6 direções** (E, W, NE, NW, SE, SW — não existe N/S puro) com deltas
   axiais tabelados. Testes T-01..T-03 garantem bijetividade.
2. **Aba-FEN v2** (RULES.md §3): `captured_b` = peças **perdidas** por aquela
   cor; 6º campo opcional `quiet_plies` (0–50, default 0, retrocompatível)
   para adjudicação de empate; `setup_tag` enumerado
   (`std`/`belgian_daisy`/`french_daisy`/`custom`). Repetição não vai no FEN
   (histórico de hashes no estado/replay).
3. **Notação de lances lossless** (RULES.md §4): peça única `<from>:<to>`
   (destino define distância 1–3); grupo `<from>-<to>><dir>[<dist>]` com
   token de distância para inline multi-casa; broadside sempre 1 casa;
   desambiguação por paralelismo do span com a direção; sufixo `x` = captura.
   Round-trip golden em ambos os formatos.
4. Exemplos de sintaxe sem posição legal correspondente (ex.: `E4-E6>Ex` da
   v1) **não** entram em golden files.

## Consequências

- ✅ FEN/notação são contratos verificáveis byte a byte (T-04, T-12).
- ✅ Empate por quietude adjudicável só com o FEN.
- ⚠️ Layouts das variantes daisy ficam pendentes de pinagem contra fonte
  oficial antes do golden (R-33, R-34).
- **Referências:** RULES.md §2–§4 · ADR-0002 · M0 (issues de coordenadas,
  FEN, notação).
