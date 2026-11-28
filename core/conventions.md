# Convenções

> ASE 0.1.0-alpha. Nomenclatura, identificadores, artefatos e leituras por fase.
> Os caminhos concretos de spec, tickets, glossário e ADRs são da integração (`integrations/<conjunto>.md` §1). Aqui ficam só os nomes lógicos e os caminhos que pertencem ao ASE.

## 1. Nomenclatura em inglês (ADR-0007)

| Elemento | Regra |
|---|---|
| Código, identificadores, contratos públicos | Inglês |
| Nomes de teste | Inglês, descrevendo comportamento com o vocabulário do glossário. O padrão sintático é do perfil |
| Arquivos e diretórios | Inglês, `kebab-case` (exceto onde a linguagem exigir outro formato) |
| Branches | `<type>/<spec-id>-<slug>` (ex.: `feat/001-context-lifecycle`) |
| IDs, status e severidades | Inglês (§2) |
| Prosa de specs, ADRs e relatórios | Idioma do projeto, declarado nas instruções do agente |

## 2. Identificadores e status

| ID | Significado | Artefato |
|---|---|---|
| `SPEC-NNN` | Spec de feature | Spec |
| `US-NN` | User story | Spec |
| `QA-NN` | Atributo de qualidade (cenário) | Adendo da spec |
| `CON-NN` | Restrição | Adendo da spec |
| `NN` | Ticket | Ticket |
| `AC-NN` | Critério de aceitação, único dentro da spec | Ticket |
| `ADR-NNNN` | Decisão | ADR |
| `review-NN` | Ciclo de revisão (01 = primeira revisão) | Um relatório por ciclo, nunca sobrescrito |
| `ASE-FINDING-NNN` | Finding da metodologia | `docs/ase/findings/` |

- **Status de spec:** `draft → approved → implementing → review → done`.
- **Status de ticket:** o vocabulário da integração, mais as extensões do ASE: `in-review` (código entregue, aguardando revisão ou aceite) e `done` (G4 cumprido).
- **Veredito de revisão:** `APPROVED` ou `REJECTED`.
- **Severidades:** `BLOCKER`, `HIGH`, `MEDIUM`, `LOW`.
- **Status de ADR:** `proposed`, `accepted`, `deprecated` ou `superseded`.

## 3. Caminhos que pertencem ao ASE

| Caminho no consumidor | Conteúdo |
|---|---|
| `.ase/` | O ASE, fixado numa versão, somente leitura |
| `docs/architecture/` | Diagramas C4 versionados |
| `docs/standards/` | Padrões complementares apontados pelo documento de padrões (opcional) |
| `docs/ase/log.md` | Registro do piloto (`templates/pilot-log.md`), quando houver piloto |
| `docs/ase/findings/` | `ASE-FINDING-NNN.md` |

## 4. O que cada fase lê

| Fase | Documentos do ASE |
|---|---|
| Discovery, Specification, Planning | `core/lifecycle.md` §1–2 e §5 (G1, G2), `core/architecture.md` §1–2, `templates/artifacts.md` §1–2 |
| Implementation | `core/lifecycle.md` §3.2, §4 e §5 (G2 conferido, G3), perfil §2–4 |
| Review | `core/lifecycle.md` §3.3 e §5 (G3, G4), `templates/artifacts.md` §3. Os padrões chegam pelo documento de padrões |
| Delivery, Retrospective | `core/lifecycle.md` §1 e §5 (G4), `templates/artifacts.md` §4, `templates/finding.md`, `templates/pilot-log.md` |

As skills de cada fase estão no bloco ASE das instruções do agente. `integrations/` só é lido no setup ou em caso de dúvida.
