# ADR-0011: Gramática de interação e acessibilidade

- **Status:** Aceito (2026-12-30)

## Contexto

Num jogo de empurrões, o lance depende de grupo + direção + distinção
inline/broadside + efeito de empurrão — a camada SVG do prompt v1 descrevia
o **desenho**, não a **interação**. Sem gramática de interação explícita,
cada tela reinventaria o gesto. Dojo também exige acessibilidade real
(teclado, leitores de tela, daltonismo).

## Decisão

1. **Fluxo de lance único em todo o app:** toque/clique em mármore próprio ⇒
   seleção (casas-alvo nas 6 direções iluminadas) ⇒ arrastar na direção ou
   clicar a seta ⇒ **preview fantasma do resultado** (mostrando peças que
   cairiam) ⇒ confirmar (clique/Enter) ou cancelar (ESC/toque fora).
2. **Touch:** hitboxes generosas (camada 3), alvo efetivo ≥ 40 px lógicos;
   tabuleiro utilizável em 360 px de largura.
3. **Teclado (requisito: partida completa sem mouse):** setas/Tab movem foco
   entre casas; Enter seleciona/confirma; teclas dedicadas para as 6
   direções; ESC cancela.
4. **ARIA:** label por casa ("E5, vazia|preta|branca"); live region para
   lances e capturas; foco gerenciado em modais.
5. **Contraste WCAG AA**; heatmap com escala colorblind-safe (viridis/
   cividis) **sempre com legenda textual** (nunca só cor).
6. **`prefers-reduced-motion`:** sem animação de empurrão (snap) nem pulsos.
7. **Áudio:** Web Audio API, init lazy após o primeiro gesto (autoplay
   policy), toggle e volume em settings.
8. **Overlays são toggles do Dojo** e nunca aparecem no modo Jogar
   (prompt v2 §1); overlays pausam durante busca do usuário (ADR-0005).

## Consequências

- ✅ Uma única gramática de gesto para Jogar e Dojo; curva de aprendizado baixa.
- ✅ Acessível de verdade (não "depois a gente vê").
- ⚠️ Preview fantasma precisa da movegen de resultados — acopla UI ao motor
  via `LEGAL_MOVES` (nunca reimplementar regras na UI).
- **Referências:** prompt v2 §6 · RULES.md · ADR-0005 · M3 (Jogar), M4 (Dojo).
