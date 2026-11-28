# 02: Contrato de perfil e perfil Java com nomenclatura em inglês

**What to build:** um contrato que qualquer stack (backend ou front-end) possa seguir, e o perfil `java-spring-boot` reescrito nesse contrato.

**Blocked by:** 01

**Status:** in-review

- [x] AC-05: `profiles/README.md` define as seções §1 a §6 obrigatórias, notas para front-end e o modelo de perfil.
- [x] AC-06: O perfil Java segue o contrato, usa nomes de teste em inglês (`given<Context>_when<Action>_then<Outcome>`) e inclui a checagem de arquitetura (§2.4).
- [x] AC-07: Um perfil novo não exige mudança em `core/` (QA-02).

## Evidence

- Covers: US-05, US-06 · AC-05 a AC-07
- AC-06: os cabeçalhos `## 1. Stack` … `## 6. Diagrams` do `profile.md` correspondem ao contrato. As regras do original sobre testes estão todas presentes (busca de termos, ticket 04).
- AC-07: nenhum arquivo de `core/` referencia `profiles/<stack>`. Só o padrão genérico `profiles/<perfil>/`.
