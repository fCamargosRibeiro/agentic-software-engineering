---
status: accepted
---

# O ASE é uma camada de governança sobre as skills

As skills do agente já executam entrevista, spec, tickets, TDD e revisão. Uma primeira versão do ASE repetia esses procedimentos, e a revisão encontrou duas fontes de verdade que divergem quando o plugin se atualiza.

**Decisão:** o ASE define só o que as skills não cobrem: autoridade, aprovações, evidência, gates, arquitetura e aprendizado. O núcleo se refere a **capacidades**, e cada integração liga uma capacidade a uma skill concreta. Cada capacidade tem um procedimento alternativo de uma linha, para quando a skill faltar.

**Consequências:**

- O ASE fica menor e mais estável.
- Outros conjuntos de skills podem ser integrados sem mudar o `core/`.
- O comportamento das skills passa a fazer parte do sistema: atualizações do plugin podem gerar findings.
