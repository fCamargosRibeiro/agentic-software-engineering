# Rastreabilidade regra a regra — AGENTS.md original → ASE v2

> Evidência do AC-12 (CON-02). Fonte: `pilots/001-context-aware-observability/baseline-agents.md`, citado por número de linha.
>
> - **Destino:** onde a regra vive agora. A abreviação `int` = `integrations/matt-pocock-skills.md`.
> - **Mudou (justificado):** a regra foi alterada de propósito, com o ADR ou a diretriz que justifica.

| L | Regra do original | Destino na v2 |
|---|---|---|
| 5 | SDD, TDD e Package-by-Component adotados | `principles` pilares 01–03 |
| 5 | Specs aprovadas definem o comportamento; código e testes demonstram | `principles` Autoridade |
| 5 | Não alterar comportamento sem spec válida e aprovação humana | `principles` pilar 01 |
| 5 | Sistema, desenvolvedor e usuário prevalecem | `principles` Autoridade 1 |
| 5 | Skills não alteram requisitos, permissões ou gates | `principles` Autoridade |
| 5 | Conflito spec × ADR × implementação → interromper e apresentar | `principles` Autoridade |
| 5 | Não modificar specs para justificar código | `principles` Autoridade |
| 9–11 | Java 25+, Spring Boot, Gradle KTS, Wrapper, JUnit 5, Mockito, Lombok, SLF4J | `profile` §1 |
| 11 | Micrometer e Tracing opcionais, conforme spec | `profile` §1; `project-rules` Architecture |
| 12 | Validar compatibilidade; não introduzir dependências sem justificativa | `profile` §1; `principles` Decisões do humano |
| 13 | Código em inglês, docs em português | ADR-0007; `conventions` §1 |
| 13 | Nomes de teste em português | **Mudou (justificado):** ADR-0007, diretriz 3 do usuário |
| 14 | Não introduzir Python | `profile` §1; `AGENTS.md` do ASE |
| 18–25 | Referência e comandos de instalação | `int` §1 |
| 27 | Não copiar para `.agents/skills`; uma distribuição | `int` §1 |
| 27 | Plugin se atualiza; verificar catálogo antes do uso; registrar versão | `int` §1 e §7; `principles` Medições e versões |
| 27 | Não instalar nem atualizar por conta própria | `int` §1; `int` §5 (`skill-installer` bloqueada) |
| 27 | Não presumir skill executada por ser citada | `principles` Skills |
| 29 | Setup acionado pelo usuário, com tracker local, specs versionadas, glossário, ADRs | `int` §1; ADR-0002 |
| 29 | ADRs em `docs/architecture/adr/` | **Mudou (justificado):** `docs/adr/`, o padrão das skills (ADR-0001, diretriz 1) |
| 29 | Setup com outro layout → apresentar antes de alterar | `int` §1 (a skill mostra o rascunho; ajustar antes de aprovar) |
| 31–48 | Matriz fase × skill × acionamento | `int` §2 a §6, verificada no 1.3.2 |
| 50 | Skills do usuário: recomendar, não simular | `principles` pilar 04; bloco do consumidor |
| 50 | Tarefas simples, ou usuário não aciona → procedimento equivalente | `principles` Skills; `lifecycle` §2; bloco do consumidor |
| 50 | Skill falta ou muda → informar e usar fallback, sem pular gates | `principles` Skills; `int` §7 |
| 50 | Skills do agente só na fase; informar as usadas | `principles` pilar 04 e Skills |
| 50 | Não executar `implement`, `implement-spec`, `wayfinder`, `triage` automaticamente; limitar ao escopo; nada de commit, publicação ou tracker por instrução implícita | `int` §3 |
| 50 | Não iniciar subagentes sem autorização quando ampliarem escopo ou permissões | `principles` Subagentes; ADR-0005 |
| 56–60 | Glossário, specs/tasks, arquitetura (c4, adr), `docs/standards/`, README | `int` §1 (layout); `conventions` §3 |
| 62 | Não pressupor que os arquivos existam | Comportamento das skills (`domain-modeling` cria quando necessário) e `principles` Documentos |
| 62 | Bootstrap: propor e criar só o necessário, após autorização | `principles` Documentos |
| 62 | AGENTS.md com regras mínimas autossuficientes | Bloco do consumidor; ADR-0004 |
| 62 | Não carregar todas as specs | `principles` Documentos; `conventions` §4 |
| 62 | Verificar o Git; preservar alterações do usuário | `principles` Trabalho do usuário |
| 66 | Componente coeso; encapsulado | `architecture` §3 |
| 66 | Só `api` público; package-private; públicos exigidos pelo Spring sem virar API | `profile` §2.2 |
| 66 | Proibido acessar internos de outro componente | `architecture` §3; `profile` §2.2 e §2.4 |
| 66 | Módulos profundos, interfaces pequenas, sem abstração prematura | `architecture` §3 e §5; `principles` Escopo |
| 66 | Core independente de Spring, MDC e transporte | `project-rules` Architecture |
| 66 | Não criar módulos por antecipação; justificar fronteiras | `architecture` §3 |
| 68–78 | Estrutura ilustrativa | `profile` §2.3 |
| 80 | Repository, Consumer… opcionais | `profile` §2.3 |
| 80 | Preservar contratos; parâmetro novo opcional com fallback legado | `principles` Contratos; `profile` §2.3 |
| 80 | Mudança incompatível exige aprovação e documentação | `principles` Contratos |
| 82 | C4: contexto, containers, componentes, dinâmico | `architecture` §2 |
| 82 | Não confundir módulos Gradle com containers | `architecture` §2 |
| 82 | ADR com contexto, alternativas, decisão, consequências, status | **Mudou (justificado):** formato curto da skill `domain-modeling`, com seções opcionais (ADR-0001) |
| 82 | Não impor ferramenta de diagramas antes de decisão | `architecture` §2 |
| 86–93 | Fluxo em 8 passos | `lifecycle` §1 |
| 95 | Papéis não são processos independentes | `lifecycle` §1 |
| 95 | Revisão em sessão separada; mesma sessão → declarar | `lifecycle` §1 e §3.3 |
| 95 | Não avançar silenciosamente entre features | `principles` Aprovação |
| 99 | Spec Architect: pesquisa, analisa sem modificar, discute, edita requisitos; não escreve código nem testes | `lifecycle` §3.1 |
| 99 | Ambiguidades uma por vez, com alternativas, recomendação e trade-offs | **Mudou (justificado):** "uma por vez **ou em rodadas numeradas**", porque a `grilling` usa rodadas (diretriz 1); `principles` Decisões do humano |
| 99 | Glossário e ADRs registram decisões; ADR não aprovado = proposed | `architecture` §6; `int` §2 (`domain-modeling`) |
| 99 | Não inventar requisitos; não decidir sozinho arquitetura, segurança, compatibilidade | `principles` Decisões do humano; `lifecycle` §3.1 |
| 101 | Spec: ID, status, objetivo, contexto, regras, RF, RNF, CA, erros, dependências, fora de escopo, ADRs | `to-spec` (problem, solution, user stories, decisions, out of scope) + adendo (ID, status, QA, CON, dependencies, error cases, ADRs). CA nos tickets (`artifacts` §2) |
| 101 | Regras de negócio como seção própria | **Mudou (justificado):** viram user stories e implementation decisions da `to-spec` (diretriz 1) |
| 101 | Critérios observáveis e verificáveis; Given/When/Then quando útil, sem Cucumber | `artifacts` §2; `lifecycle` §5 G2 |
| 101 | Status DRAFT…DONE | `conventions` §2 (em inglês minúsculo) |
| 101 | Mudança substantiva após aprovação → nova aprovação; status e evidência sem | `principles` Aprovação |
| 103 | Tasks com ID, spec, RF/RNF/CA, dependências, resultado esperado, status, evidências | `to-tickets` (what to build, blocked by, status, ACs) + `artifacts` §2 (covers, evidence) |
| 103 | Fatias verticais, não camadas | `to-tickets` (regra da skill) |
| 103 | Tracker local; não publicar issues sem autorização | ADR-0002; `principles` Autorização |
| 107 | Ler spec, tasks, contratos, ADRs, padrões; confirmar critérios e dependências | `lifecycle` §3.2 |
| 107 | Lacuna → suspender e encaminhar ao Spec Architect | `principles` Decisões do humano |
| 107 | Não editar conteúdo normativo de specs e ADRs; pode atualizar tasks e status | `lifecycle` §3.2 |
| 109 | Implementar só o aprovado com `tdd` e `codebase-design` quando disponíveis | **Mudou (justificado):** `tdd` obrigatória; `codebase-design` chamada pela `tdd` quando o design estiver em questão (`int` §2, bloco do consumidor; diretriz 1) |
| 109 | RED → GREEN → REFACTOR por fatia | **Mudou (justificado):** refatoração depois da revisão (ADR-0003, `proposed` até a sua confirmação) |
| 109 | Regressão e evidências por fatia | `lifecycle` §3.2; `artifacts` §2 |
| 109 | Não criar todos os testes antes | `tdd` (anti-padrão "horizontal slicing") |
| 109 | RED impossível → explicar; refatoração mantém verdes; nunca enfraquecer testes | `lifecycle` §3.2 |
| 111 | Evitar duplicação, overengineering, fora de escopo, features ocultas | `principles` Escopo |
| 111 | Bugs: reproduzir, confirmar falha, causa, menor correção, sucesso e regressão | `lifecycle` §2 (diagnóstico); `diagnosing-bugs` |
| 111 | Sem testes frágeis em detalhes internos | `profile` §3.3; `tdd` (anti-padrão "implementation-coupled") |
| 115 | Review: só leitura e verificações; não corrigir | `lifecycle` §3.3 |
| 115 | `code-review`; diff contra baseline, spec, ADRs, padrões | `lifecycle` §3.3; `int` §2 |
| 115 | Revisar critérios, contratos, arquitetura, testes, segurança, concorrência, performance, escopo | `lifecycle` §3.3 (checagens obrigatórias); `artifacts` §3 |
| 115 | Achado com arquivo/linha, impacto, severidade, requisito; sugestões separadas | `lifecycle` §3.3; `artifacts` §3 |
| 115 | APPROVED/REJECTED; não aprovar sem critério demonstrado; voltar para correção | `lifecycle` §3.3 |
| 115 | Informar se a revisão independente não foi possível | `lifecycle` §1 |
| 119–122 | Suítes unit, integration, component, commons | `profile` §3.1 |
| 124 | Source sets e `check` | `profile` §3.1 |
| 124 | JUnit 5; Mockito em fronteiras; `MockitoExtension` | `profile` §3.3 |
| 124 | Given/When/Then; nomes `dado_quando_deve` | `profile` §3.2 (**nomes mudaram:** ADR-0007) |
| 124 | Asserts de valor; evitar `ArgumentCaptor`; proibidos `lenient()`, stubs não usados, estado compartilhado, `assertNotNull` isolado | `profile` §3.3 |
| 124 | Cobrir happy path, erros, fallback, legado e novo; `assertThrows`; concorrência determinística | `profile` §3.3 |
| 126 | Gradle Wrapper `check`; registrar comandos, resultados e bloqueios | `profile` §4 |
| 126 | Não declarar sucesso sem execução; não alterar config para esconder falhas | `principles` pilar 06; `lifecycle` §3.2 |
| 130–139 | Guardrails de observabilidade e segurança da POC | `project-rules` Guardrails |
| 143 | Visão inicial da POC | `project-rules` Initial vision |
| 147 | Atualizar docs para feature, integração, configuração, fluxo, componente, decisão | `lifecycle` §4 |
| 147 | Conteúdo: visão, fluxo, entradas, saídas, exemplos, configurações, observações, limitações | `lifecycle` §4 |
| 147 | Diagramas e ADRs consistentes; sem documentos redundantes | `lifecycle` §4; `principles` Documentos |
| 149 | Sem commit, push, merge, publicação, PR ou mudança destrutiva sem autorização | `principles` Autorização; bloco do consumidor |
| 149 | Preservar alterações; não reverter | `principles` Trabalho do usuário |
| 149 | PR: o quê, por quê, alterações, impactos e riscos, como testar, testes, antes/depois, risco de merge; skill `pr` | `pr` (summary, evidence, merge danger) + `artifacts` §4 (why, changes, how to test, tests) |
| 153 | DoD: critérios, testes, regressão, CA → task → teste, contratos, escopo, docs, revisão, aceite; bloqueio mantém status | `lifecycle` §5 G3 e G4 |
| 155 | Relatórios do Spec Architect, do Software Engineer e do Review Agent | `lifecycle` §3.1, §3.2 e §3.3 ("Relata") |
| 155 | Objetivo; sem código integral; nunca afirmar sem evidência | `lifecycle` §6 |
| 157 | Antes de codificar: comportamento atual, spec, componente, contrato, menor mudança, teste, isolamento, compatibilidade, sem requisitos extras | `lifecycle` §3.2 |
| 157 | Após a sessão, sugerir o próximo passo sem iniciar | `lifecycle` §6 |
| 157 | `retro` e `handoff` conforme a matriz | `int` §2 |

**Total:** 103 linhas de regra. 95 estão preservadas e 8 mudaram com justificativa. Nenhuma foi removida sem destino.
