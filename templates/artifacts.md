# Artefatos ASE

> Blocos que o ASE acrescenta aos artefatos gerados pelas skills. Copie o bloco correspondente para o final do artefato.

## 1. Adendo da spec

Vai no final da spec. A síntese de spec já produz problem statement, solution, user stories, implementation decisions, testing decisions, out of scope e further notes. Se a skill não estiver disponível, escreva essas seções à mão antes do adendo.

```markdown
## ASE

| Field | Value |
|---|---|
| ID | SPEC-NNN |
| Status | draft |
| ASE version | |
| Skills version | |
| Approved | <!-- preenchido pelo humano: AAAA-MM-DD, nome --> |
| Related ADRs | |

### User stories
<!-- Numerar as user stories como US-01, US-02… -->

### Quality attributes
| ID | Fonte · estímulo · ambiente | Resposta | Medida |
|---|---|---|---|
| QA-01 | | | |

### Constraints
| ID | Restrição |
|---|---|
| CON-01 | |

### Dependencies
- <Specs, componentes, serviços ou decisões de que esta spec depende>

### Error cases
- <Entrada inválida, falha de dependência, configuração inválida → comportamento esperado>

### Risks
| Risco | Prob. | Impacto | Mitigação / aceito |
|---|---|---|---|

### Open questions
| # | Questão | Bloqueante? | Resolução |
|---|---|---|---|

### History
| Data | Mudança | Aprovada por |
|---|---|---|
```

## 2. Bloco de evidência do ticket

Os critérios de aceitação do ticket recebem ID e são observáveis e verificáveis, com Given/When/Then quando útil. Exemplo: `- [ ] AC-03: Given …, when …, then …`. O bloco abaixo vai no final de cada ticket.

```markdown
## Evidence

- Covers: US-NN / QA-NN · AC-NN, AC-NN
- Seams agreed: <interface do componente> (aprovado por <nome>, AAAA-MM-DD)
- RED: `<comando>` → falhou: <motivo esperado>
- GREEN: `<comando>` → passou
- Regression: `<comando>` → <N testes, 0 falhas>
- Tests: `<identificador do teste>` → AC-NN
```

## 3. Relatório de revisão

Um arquivo por ciclo (`review-NN`). O ciclo 01 é a base das métricas de "primeira revisão" do piloto. As seções Standards e Spec reproduzem a saída da revisão em dois eixos, sem fundir nem reordenar os achados. O ASE anota cada achado em linha com `[SEV · arquivo:linha · impacto · requisito]` e acrescenta as checagens obrigatórias, o eixo Evidence e o veredito.

```markdown
# Review NN — SPEC-NNN

| Field | Value |
|---|---|
| Baseline | <ref> @ <sha> · inclui trabalho sem commit: sim/não |
| Reviewer | <agente / modelo>, sessão nova: sim/não |
| Subagents used | sim/não (somente leitura) |
| ASE / skills version | |
| Verdict | APPROVED / REJECTED |
| Conformity | OK / NOK |

## Standards
<!-- saída da skill + anotação [SEV · local · impacto · requisito] em cada achado -->

## Spec
<!-- idem -->

## Mandatory checks
| Checagem | Resultado | Achados |
|---|---|---|
| Contratos e compatibilidade | | |
| ADRs | | |
| Segurança | | |
| Concorrência | | |
| Performance | | |
| Escopo | | |
| Testes | | |

## Evidence
| AC | Teste | Comando | Resultado | OK/NOK |
|---|---|---|---|---|

Gate G3: <checklist com evidência>

## Risks
## Optional suggestions
```

## 4. Adendo do PR

Vai depois da saída da capacidade de corpo de PR, que já traz summary, evidence (antes e depois) e merge danger. Sem a skill, escreva também essas três seções.

```markdown
## Why
<Motivação, com ligação para SPEC-NNN>

## Changes
- <Alterações e impactos>

## How to test
1. <Passos ou comandos>

## Tests added / changed
- <identificador do teste> → AC-NN
```
