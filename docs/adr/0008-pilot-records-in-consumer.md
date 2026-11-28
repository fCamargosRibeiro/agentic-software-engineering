---
status: accepted
---

# Registros de piloto ficam no projeto consumidor

A revisão da primeira versão mostrou uma contradição: o G4 exigia escrever o log do piloto dentro do repositório do ASE, que no consumidor é `.ase/`, somente leitura.

**Decisão:**

- Durante o piloto, o log e os findings ficam no consumidor, em `docs/ase/log.md` e `docs/ase/findings/`.
- O repositório do ASE guarda o plano (`pilots/<NNN>/pilot.md`).
- Na retrospectiva, o resumo e os findings aceitos são transcritos para o ASE, em `results.md`.

**Consequência:** o G4 pode ser cumprido sem tocar em `.ase/`.
