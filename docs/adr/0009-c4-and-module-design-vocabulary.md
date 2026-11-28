---
status: accepted
---

# Vocabulário de C4 e de design de módulos, lado a lado

O ASE adota o C4 model e o package by component de Simon Brown, em que **componente** é o termo central. A skill `codebase-design` pede para evitar "component" e usar module, interface, seam, depth e adapter.

**Decisão:** manter os dois vocabulários com um mapeamento explícito (`core/architecture.md` §5):

- todo componente C4 é um módulo profundo na escala de componente;
- a interface do componente é o seam de teste.

C4 vale em diagramas e documentos de arquitetura. Design de módulos vale em discussões de design e em achados de revisão.

**Alternativa considerada:** adotar só um dos vocabulários. Perderia o C4 ou entraria em conflito com a skill a cada uso.
