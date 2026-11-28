---
status: accepted
---

# Refatoração fora do ciclo red → green

O AGENTS.md original prescrevia RED → GREEN → REFACTOR em cada fatia. A skill `tdd` define o ciclo como red → green, um seam por vez, e põe a refatoração na etapa de revisão, onde o revisor tem menos pressão de contexto e aplica o baseline de code smells.

**Decisão:** adotar o modelo da skill. A refatoração acontece depois da revisão, guiada pelos achados, sempre com os testes verdes.

**Consequências:**

- O implementador fica focado no comportamento.
- O código pode ficar "feio" entre o GREEN e a revisão. Por isso a revisão é obrigatória antes do `done`.
- Este é um desvio deliberado em relação ao original, e o piloto deve observar se gera retrabalho.
