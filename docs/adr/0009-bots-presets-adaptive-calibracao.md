# ADR-0009: Bots — presets de pesos, adaptive clampado e calibração

- **Status:** Aceito (2026-12-30)

## Contexto

O prompt v1 fixava os pesos dos três presets mas deixava o `adaptive` com
"deltas limitados" sem valor, sem definir a base e sem nenhuma forma de
provar que os presets de fato diferem em estilo/força.

## Decisão

1. **Presets** (pesos iniciais fixos):
   - `bunker`: material 1.15, pressure 0.65, center 0.85, cohesion 1.80,
     edge_risk 1.75, noise 5
   - `aggressor`: material 1.35, pressure 1.70, center 1.00, cohesion 0.75,
     edge_risk 0.80, noise 18
   - `positional`: material 1.20, pressure 1.15, center 1.50, cohesion 1.25,
     edge_risk 1.20, noise 8
2. **Fórmulas do breakdown** (cp, lado a mover) fixadas no core com teste
   golden: material = 100 × Δpeças; pressure = 12 × Δsumitos disponíveis;
   center = 6 × Σ(4 − max(|q|,|r|,|s|)); cohesion = 8 × Δpares de vizinhos
   mesma cor; edge_risk = 18 cp por peça própria exposta a captura em 1-ply.
   Calibráveis depois — mas sempre com teste golden atualizado.
3. **`adaptive`:** parte de um preset base (padrão `positional`, escolhível
   em settings) e aplica **deltas por componente clampados a ±0.30**,
   derivados das `error_tags` (ADR-0008). Fase 2: deltas vêm do batch Python.
4. **Calibração:** self-play CLI no core (ADR-0006) gera matriz de win-rate;
   presets com perfis distintos devem se separar estatisticamente
   (~200 jogos, mesma depth); se não separar, pesos mal calibrados.
   Ferramenta de dev — não gate de CI.

## Consequências

- ✅ Presets têm identidade mensurável; adaptive tem caixa definida.
- ✅ Deltas limitados impedem que a adaptação destrua o preset.
- ⚠️ Fórmulas iniciais são hipóteses de tuning; golden files acompanham.
- **Referências:** prompt v2 §4.C · RULES.md · ADR-0006 · M1.
