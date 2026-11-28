# Ciclo de vida

> ASE 0.1.0-alpha. Fases, capacidades, papéis, documentação, relatórios e gates.
> Os procedimentos ficam nas skills. Este documento diz **quando** cada capacidade entra e **o que o ASE exige a mais**.
> O mapeamento capacidade → skill e o layout concreto de arquivos estão em `integrations/<conjunto>.md`.

## 1. Fluxo

```text
Setup → Discovery → Specification ─G1→ Planning ─G2→ Implementation ─G3→ Review ⟲ ─G4→ Delivery → Retrospective
```

| Fase | Papel | Capacidade | O ASE acrescenta | Aprovação humana |
|---|---|---|---|---|
| Setup | Humano | Configuração das skills | Instalar o ASE; criar o bloco ASE nas instruções do agente e o documento de padrões | Sim |
| Discovery | Spec Architect | Entrevista, modelagem de domínio, pesquisa, protótipo | Drivers arquiteturais e riscos (`architecture.md` §1) | Não |
| Specification | Spec Architect | Síntese de spec | Adendo ASE da spec (`templates/artifacts.md` §1) | **G1** |
| Planning | Spec Architect | Fatiamento em tickets | ACs com ID e bloco de evidência por ticket (`templates/artifacts.md` §2) | **G2** (pode ser junto com o G1) |
| Implementation | Software Engineer | Ciclo test-first, design de módulos, diagnóstico de bugs | Seams = interfaces de componente. Evidência registrada no ticket | Seams |
| Review | Review Agent | Revisão em dois eixos | Eixo de evidência, checagens obrigatórias e veredito (`templates/artifacts.md` §3) | Não |
| Delivery | Software Engineer | Corpo de PR | Adendo do PR (`templates/artifacts.md` §4). Nada sem autorização | **G4** |
| Retrospective | Humano + agente | Retrospectiva | Saídas viram findings, nunca edições diretas | Sim, decide quais findings aceitar |

Capacidades usadas a qualquer momento:

- **Handoff:** continuidade entre sessões.
- **Análise arquitetural:** as propostas viram ADR `proposed` ou spec, nunca refatoração direta.

Papéis não exigem agentes paralelos. Tudo pode rodar em sessões sequenciais. A revisão deve rodar numa **sessão nova** (§3.3). Se isso for impossível, a limitação vai declarada no relatório e o humano decide o aceite no G4 ciente dela.

## 2. Capacidades

| Capacidade | O que entrega | Procedimento alternativo (skill ausente, dispensada ou tarefa simples) |
|---|---|---|
| Configuração das skills | Tracker, glossário e ADRs configurados | Criar à mão o layout da integração |
| Entrevista | Ambiguidades resolvidas | Perguntas com recomendação e trade-offs, uma por vez ou em rodadas |
| Modelagem de domínio | Glossário e ADRs, criados quando necessários | Atualizar o glossário à mão |
| Pesquisa | Arquivo com fontes primárias citadas | Pesquisa manual com referências |
| Protótipo | Código descartável que responde a uma pergunta | Registrar a dúvida como questão aberta |
| Síntese de spec | Spec da feature | Problem, solution, user stories, decisions, testing, out of scope, mais o adendo (`artifacts.md` §1) |
| Fatiamento em tickets | Fatias verticais, uma por arquivo, com bloqueios e ACs | Igual, à mão |
| Ciclo test-first | Red → green por seam | §3.2 |
| Design de módulos | Módulos profundos com interfaces pequenas | `architecture.md` §3 |
| Revisão em dois eixos | Relatório Standards × Spec | §3.3, feita à mão |
| Revisão de defeitos | Defeitos de correção, segurança e performance no diff | Parte do eixo Spec, à mão |
| Diagnóstico de bugs | Loop de feedback, causa e teste de regressão | Reproduzir → teste falha → causa → menor correção → regressão |
| Corpo de PR | Resumo, evidência, risco de merge | `artifacts.md` §4 |
| Retrospectiva | Melhorias do ambiente | `templates/finding.md` |
| Handoff | Documento para a próxima sessão | Spec, ticket atual, último comando e versão do ASE |
| Análise arquitetural | Oportunidades de aprofundar módulos | Análise manual que termina num ADR `proposed` |

## 3. Papéis

### 3.1 Spec Architect

- **Pode:** pesquisar e ler código sem modificá-lo; discutir alternativas; editar specs, tickets, glossário e documentação de arquitetura; propor ADRs e diagramas C4.
- **Não pode:**
  - escrever código de produção ou testes;
  - decidir sozinho arquitetura, segurança ou compatibilidade;
  - publicar em tracker remoto sem autorização;
  - levar decisões de um protótipo para o código real. Isso só acontece pela spec e pelos tickets.
- **No 0.1.0:** acumula o papel de arquiteto (C4, ADRs, drivers, riscos), com aprovação humana.
- **Relata:** a spec, as questões abertas, as decisões e os tickets.

### 3.2 Software Engineer

**Antes de codificar, confirmar:**

- comportamento atual;
- spec aprovada (G1), **fatiamento aprovado (G2)** e ticket desbloqueado;
- componente correto e contrato;
- menor mudança;
- teste adequado e seams **acordados com o humano**, preferindo as interfaces públicas dos componentes;
- isolamento e compatibilidade;
- ausência de requisitos extras.

**Ciclo:** seguir a capacidade test-first. Registrar no ticket:

- o comando que falhou (RED) e o motivo;
- o comando que passou (GREEN);
- a regressão.

Se RED não puder ser demonstrado, explicar por quê.

**Refatoração:** fora do ciclo, depois da revisão, guiada pelos achados e com os testes verdes (ADR-0003). Toda mudança de código depois de um `APPROVED` exige revisão do delta antes do G4.

**Nunca:**

- enfraquecer testes;
- alterar a configuração para esconder falhas;
- editar o conteúdo normativo de specs e ADRs. Status e evidência podem ser atualizados.

**Relata:**

- spec, ACs e tickets atendidos;
- arquivos alterados;
- skills realmente usadas;
- comandos e resultados reais;
- riscos e lacunas.

### 3.3 Review Agent

- **Independência:** sessão nova, sem o contexto da implementação. De preferência outro modelo ou outro agente.
- **Permissões:** somente leitura e execução de verificações. Pode usar subagentes somente-leitura, declarados no relatório. Não corrige código.
- **Formato:** `templates/artifacts.md` §3. **Um relatório por ciclo** (`review-NN`), nunca sobrescrevendo o anterior.
- **Objeto:** o estado entregue. Se houver trabalho sem commit, a revisão inclui o diff da árvore de trabalho contra o baseline e os arquivos novos não rastreados.

**Eixos:**

1. **Standards:** documento de padrões, perfil e checagem de arquitetura. A estrutura do código bate com o diagrama Component?
2. **Spec:** o que falta, o que sobra, o que está errado.
3. **Checagens obrigatórias do ASE**, explícitas no relatório mesmo que "não se aplica":
   - contratos e compatibilidade;
   - ADRs;
   - segurança;
   - concorrência;
   - performance (quando houver QA);
   - escopo;
   - testes.
4. **Evidência:** cada AC tem um teste que passou? O G3 tem evidência real?

**Cada achado registra:** local (arquivo e linha), impacto, severidade (`BLOCKER`, `HIGH`, `MEDIUM` ou `LOW`) e o requisito violado. Sugestões opcionais ficam separadas.

**Veredito:** `APPROVED` ou `REJECTED`. Nunca APPROVED com AC sem evidência ou com BLOCKER ou HIGH aberto. Em REJECTED, volta para correção e nova revisão.

**Relata:** conformidade OK/NOK, ACs atendidos, achados, riscos, sugestões e veredito.

## 4. Documentação

Atualizar quando a feature mudar:

- contrato;
- integração;
- configuração;
- fluxo;
- componente;
- decisão arquitetural.

Cobrir, conforme aplicável: visão, fluxo, entradas, saídas, exemplos, configuração, observações e limitações. Manter diagramas e ADRs consistentes com o código. Não criar documento redundante só para preencher o modelo.

## 5. Gates

Tipos de evidência:

- **[cmd]:** saída de comando executado;
- **[file]:** arquivo existente;
- **[link]:** CI ou commit;
- **[human]:** aprovação com data e nome no próprio artefato.

O agente apresenta o checklist preenchido. Declarar que o gate passou não basta.

### G1 — Spec ready

- [ ] [file] Spec com o adendo ASE completo: status, user stories numeradas, quality attributes testáveis, restrições, dependências, casos de erro, riscos, fora de escopo e questões abertas.
- [ ] [file] Spec internamente consistente: nenhum requisito contradiz o escopo, a estrutura ou outro requisito.
- [ ] [file] Termos novos de domínio no glossário, **se houver**.
- [ ] [human] `Approved:` preenchido na spec.

### G2 — Tickets ready

- [ ] [file] Cada ticket tem ACs com ID (`AC-NN`), observáveis e verificáveis (Given/When/Then quando útil), e bloqueios declarados.
- [ ] [file] Toda user story e todo quality attribute têm pelo menos um ticket.
- [ ] [cmd] Baseline: suíte atual de cada perfil executada e resultado anotado, ou ausência de testes registrada.
- [ ] [human] Fatiamento aprovado. Pode ser junto com o G1.

### G3 — Review ready

- [ ] [cmd] Suíte completa de **cada perfil afetado** verde, com o resumo no ticket.
- [ ] [file] Cada ticket tem evidência de RED e GREEN, ou justificativa de por que RED não foi possível.
- [ ] [file] Rastreabilidade US/QA → ticket → AC → teste.
- [ ] [cmd] Diff contra o baseline limitado ao escopo.
- [ ] [file] Documentação atualizada conforme o §4.

### G4 — Done

- [ ] [file] Último ciclo de revisão `APPROVED`, sem BLOCKER ou HIGH aberto, cobrindo o último estado entregue.
- [ ] [cmd] Regressão depois da última mudança.
- [ ] [file] Contratos e compatibilidade preservados, ou mudança aprovada.
- [ ] [file] Riscos residuais e limitações registrados.
- [ ] [file] Registro da feature no log do piloto, quando houver piloto.
- [ ] [human] Aceite. Status `done`.

Se houver bloqueio, manter o status e informar. Não marcar `done` parcialmente.

## 6. Encerramento de sessão

- Sugerir o próximo passo sem iniciá-lo.
- Relatórios são objetivos e não reproduzem código integral sem necessidade.
- Nunca afirmar testes, delegações ou skills executados sem evidência.
