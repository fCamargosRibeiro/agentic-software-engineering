---
status: accepted
---

# Nomenclatura de código em inglês, prosa no idioma do projeto

O ASE será publicado para outras pessoas e outras stacks. O original usava identificadores em português (RF, RNF, CA) e nomes de teste em português (`dado_quando_deve`).

**Decisão:**

- Código, nomes de teste, arquivos, branches, IDs (`US`, `QA`, `CON`, `AC`), status e severidades ficam em inglês.
- A prosa de specs, ADRs e relatórios segue o idioma declarado no `AGENTS.md` do consumidor.
- O padrão sintático do nome de teste é do perfil. No Java: `given<Context>_when<Action>_then<Outcome>`.

**Consequências:**

- Consumidores de outras línguas usam o ASE sem traduzir convenções.
- A documentação do próprio ASE continua em português até haver uma decisão de tradução.
