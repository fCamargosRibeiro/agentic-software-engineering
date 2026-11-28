# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Versionamento semântico.

## [0.1.0-alpha] — não publicado

### Adicionado

- Núcleo neutro de stack e de fornecedor:
  - `core/principles.md`;
  - `core/lifecycle.md`, com fases, capacidades, papéis e gates G1 a G4 com evidência tipada;
  - `core/architecture.md`: drivers, risk-storming, C4, package by component, architecturally-evident coding;
  - `core/conventions.md`: nomenclatura em inglês, IDs e layout.
- Contrato de perfil, com notas para front-end, e o perfil `java-spring-boot`.
- Integração com mattpocock-skills 1.3.2: capacidades, acionamento verificado, bloqueios e skills não mapeadas.
- Templates: blocos de artefato (spec, ticket, revisão), `AGENTS.md` e `CODING_STANDARDS.md` do consumidor, finding, log de piloto.
- Plano do piloto 001, com o AGENTS.md original como baseline do braço B.
- `GLOSSARY.md` e ADRs 0001 a 0009.

### Histórico de design

- Uma primeira versão, que repetia os procedimentos das skills, foi rejeitada na revisão independente (`.scratch/000-framework-vision/review-01.md`) e redesenhada como camada de governança (ADR-0001).
- A v2 foi rejeitada na segunda revisão (`review-02.md`) por regras perdidas e falta de neutralidade do núcleo. Depois das correções: rastreabilidade regra a regra (`baseline-traceability.md`), suporte ao Claude Code e multi-perfil, skills nativas do Codex mapeadas e catálogo do Codex conferido.
