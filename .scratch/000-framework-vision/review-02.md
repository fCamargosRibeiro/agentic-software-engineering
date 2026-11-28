# Review — SPEC-000

| Field | Value |
|---|---|
| Baseline | working tree, sem commit (o diretório não é um repositório Git: `git status` → "not a git repository") |
| Reviewer | Claude (mesma família do executor), sessão nova: sim |
| Subagents used | não |
| ASE / skills version | ASE 0.1.0-alpha · mattpocock-skills 1.3.2 (`bbadaa6`, repositório; instalação não listada) |
| Verdict | **REJECTED** |

Limitações declaradas (`core/lifecycle.md` §3.3):

- O revisor é da mesma família de modelo do executor.
- Não há Git. Por isso não existe diff contra um ponto fixo, e a skill `code-review` não pôde ser usada como prevê o seu passo 1 ("Pin the fixed point"). A revisão foi feita à mão, nos eixos Standards, Spec e Evidence.
- O original de `baseline-agents.md` não está disponível para `cmp`. Assumi que o arquivo é fiel ao AGENTS.md original.
- Não verifiquei os arquivos em `<workspace>/` (premissa A4), que estão fora deste ambiente.

## Standards

Fontes: `AGENTS.md` do repositório (regras de desenvolvimento do ASE), `core/` e as próprias regras do ASE. Não há código, então o baseline de code smells não se aplica.

- **Neutralidade do `core/` (`AGENTS.md:13`, spec "Implementation Decisions"): NOK.** O `core/conventions.md` cita o conjunto de skills pelo nome (`:4`, "Matt Pocock Skills"), os labels de triagem da skill (`:31`, `ready-for-agent`, `ready-for-human`), o tracker e o setup das skills (`:21`, `:25`, `:43`, `:49`, `:56`), e ferramentas (`git`, `submodule`, `:53`; `git diff --stat` em `lifecycle.md:111`). O grep do ticket 01 não pegava "Matt Pocock" nem os labels (F-04).
- **Sem duplicação de procedimentos (`AGENTS.md:14`, QA-03): OK, com ressalvas leves.** Nenhum procedimento de skill foi copiado passo a passo. Algumas regras de skill aparecem reescritas em vez de apontadas:
  - `lifecycle.md:63` ("um seam, um teste, a menor implementação") repete a regra "One slice at a time" do `tdd`;
  - `lifecycle.md:67` repete "Refactoring is not part of the loop";
  - `architecture.md:95` traduz os três critérios de ADR do `domain-modeling`.

  É pouco e não chega a ser passo a passo, mas são três pontos que vão divergir se a skill mudar.
- **Coerência entre documentos (`AGENTS.md:15`): NOK.** Ver F-05, F-07, F-08, F-13, F-14, F-15 e F-17.
- **Formato curto de ADR (`AGENTS.md:16`): OK.** Mas ADRs aceitos dependem de premissas ainda não confirmadas (F-05).

## Spec

### User stories

| US | Situação | Observação |
|---|---|---|
| US-01 | Parcial | O bloco do consumidor diz o que ler por fase, mas só cita duas skills (`tdd`, `code-review`). Para saber qual skill recomendar na Discovery, Specification, Planning, Delivery e Retrospective, é preciso abrir `integrations/` (`templates/consumer-AGENTS.md:9`, `:16-17`). O Review Agent também não é levado ao formato do relatório (F-08). No Claude Code, o caminho de instalação não está descrito (F-06) |
| US-02 | Atendida | Capacidades e integração separadas; sem cópia de procedimentos |
| US-03 | Atendida | G1, G2 e seams acordados (`lifecycle.md:62`, `:97`, `:104`) |
| US-04 | Parcial | O G1 exige ACs na spec, mas os ACs nascem nos tickets, depois do G1 (F-07). Evidência declarada de AC-11 não se reproduz (F-19) |
| US-05 | Parcial | Um perfil novo é possível só com o contrato. Faltam o caso full-stack (mais de um perfil no consumidor) e algumas neutralidades de template (F-11, F-16, F-18) |
| US-06 | Atendida | `architecture.md` §3–4 e perfil Java §2.4 (ArchUnit) |
| US-07 | Atendida | ADR-0008, `templates/pilot-log.md`, `templates/finding.md` |
| US-08 | Atendida | `review-v1.md`, ADRs 0001–0009 e o histórico da spec estão no repositório |

### Quality attributes e constraints

| ID | Situação | Observação |
|---|---|---|
| QA-01 | Parcial | A leitura de implementação está limitada a `AGENTS.md`, `lifecycle.md` §3.2/§4 e perfil §2–4, sem `integrations/`. Mas o `lifecycle.md:62` e `:67` encadeiam leituras de `architecture.md` §3 e ADR-0003, e o bloco do consumidor põe `integrations/` como ponteiro de toda sessão (`consumer-AGENTS.md:9`). É uma afirmação de projeto, não um cenário executado |
| QA-02 | Atendida | `grep -rn "profiles/" core/` → só o padrão genérico `profiles/<perfil>/` (`architecture.md:4`) |
| QA-03 | Atendida, com ressalvas | Ver Standards |
| CON-01 | Atendida | `find . -type f ! -name '*.md'` → só `./LICENSE`; `find . -name SKILL.md` → nada |
| CON-02 | **Não atendida** | F-01 e F-02 |
| CON-03 | Atendida | Não há Git, então não houve commit, push nem publicação |

### O que falta, o que sobra, o que está errado

- **Falta:** a listagem do catálogo instalado (AC-09), agora em dois agentes (Codex e Claude Code); as regras do baseline listadas em F-01/F-02; uma regra para revisão depois de refatoração (F-10); e o caso de consumidor com mais de uma stack (F-11).
- **Sobra:** o `review.md` pede que os achados apareçam nas seções Standards e Spec **e** de novo na tabela Findings (ver Optional suggestions).
- **Errado:** a descrição do `grilling` (F-03), as consequências do `prototype` (F-09), a neutralidade do `core/` (F-04), o G1 (F-07) e a evidência declarada de AC-01, AC-11 e AC-12 (F-02, F-04, F-19).

## Evidence

| AC | Teste (comando que reexecutei) | Resultado | OK/NOK |
|---|---|---|---|
| AC-01 | O grep do ticket 01 → 1 ocorrência (`principles.md:7`, "TDD"). Depois, `grep -rnoiE "matt pocock\|codex\|AGENTS\.md\|\bgit\b\|submodule\|\.scratch\|ready-for-agent\|triage\|setup das skills" core/` | O grep declarado se reproduz, mas está incompleto. O grep ampliado acha "Matt Pocock" (`conventions.md:4`), os labels `ready-for-agent`/`ready-for-human` e "triage" (`:31`), "setup das skills" (`:43`, `:56`), `.scratch` (`:21`, `:25`, `:49`, `:56`), git/submodule (`:53`; `lifecycle.md:111`) | **NOK** |
| AC-02 | Leitura de `core/lifecycle.md` §2 (13 linhas) e comparação com as capacidades citadas em §1 e em `integrations/…` §2 | 13 capacidades têm fallback de uma linha. "Análise arquitetural" (`lifecycle.md:24`, mapeada em `integrations:48`) e "Configuração das skills" (`lifecycle.md:15`) não têm linha nem fallback. O fallback de "Síntese de spec" aponta só para o adendo (F-12) | NOK (parcial) |
| AC-03 | Leitura de `core/architecture.md` §1–6 | Drivers (§1), risk-storming (§1), C4 com 4 níveis e 3 diagramas suplementares (§2), package by component (§3), architecturally-evident (§4) e mapeamento (§5) estão presentes. Há imprecisões factuais menores (F-17) | OK |
| AC-04 | Leitura de `lifecycle.md` §4 | Evidência tipada ✓; consistência interna no G1 ✓ (`:95`); G2 "pode ser junto com o G1" ✓ (`:104`); glossário "se houver" ✓ (`:96`). Mas o item do G1 exige ACs, que só existem depois do G2 (F-07) | OK (com F-07) |
| AC-05 | Leitura de `profiles/README.md` | Seções §1–§6 com conteúdo obrigatório, notas de front-end e modelo ✓ | OK |
| AC-06 | `grep -n "^## \|^### " profiles/java-spring-boot/profile.md` e comparação com o modelo | Cabeçalhos 1–6 e 2.1–2.4, 3.1–3.3 batem; `given<Context>_when<Action>_then<Outcome>` em `:68`; §2.4 ArchUnit ✓. Contradição com o template de `CODING_STANDARDS.md` (F-14) | OK |
| AC-07 | `grep -rn "profiles/" core/` | Só `profiles/<perfil>/profile.md` (`architecture.md:4`). Nenhum perfil concreto é citado | OK |
| AC-08 | `git -C /home/claude/ext/mp log -1` → `bbadaa6`. Leitura de `.claude-plugin/plugin.json` → 1.3.2, 27 skills. `grep -c 'disable-model-invocation: true'` em cada SKILL.md. Comparação com `integrations/` §2–§5 | O acionamento confere nas 26 skills das tabelas (usuário: grill-with-docs, grill-me, to-spec, to-tickets, retro, handoff, improve-codebase-architecture, implement, implement-spec, wayfinder, triage, ask-matt, teach, to-questionnaire, wait-what; agente: grilling, domain-modeling, research, prototype, tdd, codebase-design, diagnosing-bugs, code-review, pr, wizard, writing-for-agents). A 27ª, `setup-matt-pocock-skills`, está só no §1. Pela regra literal do §5, ela "não é usada" (F-13). Os comportamentos de `grilling` e `prototype` estão descritos de forma imprecisa (F-03, F-09) | OK (com F-03, F-09, F-13) |
| AC-09 | Busca de listagem: `grep -rn "listagem\|installed\|instalad" .scratch integrations` | Não há listagem. O usuário afirma ter o "plugin completo" no Codex e no Claude Code, mas não há saída de comando, data nem versão de nenhum dos dois. A v1 registrou 1.3.1 (`49dd158`) no Claude Code, diferente do 1.3.2 conferido agora | **NOK** |
| AC-10 | Leitura de `templates/artifacts.md` | §1 adendo, §2 bloco de evidência e §3 relatório de revisão ✓ | OK |
| AC-11 | `wc -c templates/consumer-AGENTS.md` → **1822**. Leitura do bloco | O ticket declara 1.692 bytes, e a evidência não se reproduz (F-19). O bloco cobre todas as fases e lista só `tdd` e `code-review` como obrigatórias ✓ | OK no conteúdo, NOK na evidência |
| AC-12 | Comparação regra a regra de `baseline-agents.md` §1–§11 com a v2, e `grep` de cada regra que achei ausente (`merge`, `destrutiv`, `bootstrap`, `concorr`, `seguran`, `performance`, `exemplos`, `mecanicamente`, `depend`, `observáve`, `como testar`, `tarefas simples`, `arquivos alterados`, `comportamento atual`) | Várias regras sem destino nem justificativa (F-01, F-02). A evidência declarada ("35 termos-chave… todos encontrados") é uma busca por palavra-chave, sem a lista dos termos, e não demonstra preservação | **NOK** |
| AC-13 | Conferência de cada linha da tabela do ticket 04 contra os arquivos citados | NC-01 continua aberto (AC-09). NC-05 está só parcialmente resolvido: "tarefas simples" segue perdida. As demais linhas conferem (`principles.md:48`, `conventions.md` §3, `project-rules.md:13`, `integrations` §6, `artifacts.md` §3, ADR-0007, ADR-0008, `GLOSSARY.md`, `pilot.md:54`). A4 (`<workspace>/_arquivo/`) não é verificável aqui | NOK (parcial) |
| AC-14 | `find . -type f` (35 arquivos) e `grep -rnE "framework/\|tasks\.md\|AGENTS\.original\|project-context"` | Nenhuma referência a caminhos da v1. Todos os arquivos têm consumidor declarado | OK |
| AC-15 | `find . -type f ! -name '*.md'` → `./LICENSE`; `find . -name SKILL.md` → vazio | Só Markdown e licença | OK |

Gate G3 (adaptado a documentação):

- [x] [cmd] Suíte: não se aplica, pois não há código.
- [ ] [file] RED/GREEN por ticket: não se aplica. A evidência declarada nos tickets falhou na reprodução em AC-01, AC-11 e AC-12.
- [x] [file] Rastreabilidade US → ticket → AC: todas as US têm ticket (01: US-01–04, 06; 02: US-05, 06; 03: US-01–03; 04: US-07, 08).
- [ ] [cmd] Diff limitado ao escopo: impossível sem Git.
- [x] [file] Documentação atualizada: README, CHANGELOG e GLOSSARY estão coerentes com a estrutura v2, com exceção do F-06 (Claude Code).

## Findings

| ID | Sev. | Local | Problema | Requisito |
|---|---|---|---|---|
| F-01 | HIGH | `core/principles.md:34`, `core/lifecycle.md:21`, `templates/consumer-AGENTS.md:21` | O baseline proíbe "commit, push, **merge**, publicação, criação de PR ou **mudanças destrutivas** sem autorização explícita" (`baseline-agents.md:149`). A v2 lista só commit, push, PR, publicação e tracker remoto. **Merge** e **mudanças destrutivas** sumiram sem justificativa. É uma regra de segurança de toda sessão | CON-02; AC-12 |
| F-02 | HIGH | Vários; ticket 04:17 | Outras regras do baseline ficaram sem destino nem justificativa. A evidência por palavra-chave não as detectou: (a) o Review Agent deixou de revisar **contratos, segurança, concorrência, performance e ADRs** (`baseline:115`), e os eixos de `lifecycle.md:74-77` não os citam; (b) o achado deixou de registrar **impacto** (`baseline:115`; `artifacts.md` §3 não tem a coluna); (c) a spec deixou de ter **dependências** e critérios **observáveis e verificáveis, com Given/When/Then quando útil** (`baseline:101`); (d) "durante o bootstrap, criar só os documentos necessários **após autorização**" (`baseline:62`); (e) o conteúdo mínimo da documentação (visão, fluxo, entradas, saídas, exemplos, configurações, limitações) e "não criar documentos redundantes para atender o modelo mecanicamente" (`baseline:147`); o G3 (`lifecycle.md:112`) também perdeu "integração" e "decisão arquitetural" como gatilhos; (f) o PR perdeu "por que", "como testar" e "testes adicionados/alterados" quando a skill `pr` é usada, pois o template da skill só tem Summary, Evidence e Merge Danger (`baseline:149`); (g) "para tarefas simples, aplicar o procedimento equivalente" (`baseline:50`); (h) o relatório do Software Engineer deixou de incluir arquivos alterados, riscos e gaps (`baseline:155`); (i) a verificação antes de codificar perdeu "comportamento atual", "isolamento" e "compatibilidade" (`baseline:157` × `lifecycle.md:56-62`) | CON-02; AC-12; AC-13 (NC-05) |
| F-03 | MEDIUM | `core/lifecycle.md:32`, `core/principles.md:44`, `integrations/matt-pocock-skills.md:34-35` | O ASE diz que a entrevista resolve as ambiguidades "uma por vez" e que o fallback faz "perguntas uma a uma". A skill `grilling`, que `grill-with-docs` e `grill-me` chamam, faz o contrário: "Ask the whole frontier in one round: number each question" (`grilling/SKILL.md`). A regra do baseline ("uma por vez", `baseline:99`) entra em conflito com a skill, e a integração não registra a restrição nem aceita o desvio | Exatidão sobre as skills (item 3); CON-02 |
| F-04 | MEDIUM | `core/conventions.md:4`, `:21`, `:25`, `:31`, `:43`, `:49`, `:53`, `:56`; `core/lifecycle.md:111`; ticket 01:17 | O `core/` cita o nome do conjunto de skills, os labels de triagem da skill, o tracker e o setup das skills, além de ferramentas (git, submodule). O AC-01 está marcado `[x]` com um grep que não cobria esses termos. A própria `conventions.md:4` admite que o layout é da integração: ele deveria estar em `integrations/`, ou o AC deveria declarar a exceção | AC-01; spec "Implementation Decisions"; `AGENTS.md:13` |
| F-05 | MEDIUM | `docs/adr/0007-…:2`, `docs/adr/0008-…:2`, `.scratch/000-framework-vision/spec.md:78`, `:101-109`; `core/architecture.md:95` | Os ADR-0007 e 0008 estão `accepted`, mas as premissas que os sustentam (A1 e A2) estão "aguardando confirmação". O próprio ASE diz que ADRs não aprovados ficam `proposed`. O `Approved:` da spec é condicional e não cobre as decisões específicas dos ADRs 0002–0009 | `architecture.md` §6; G1 [human]; pilar 05 |
| F-06 | MEDIUM | `integrations/matt-pocock-skills.md:9-12`, `:28`; `README.md:55`, `:73`; `templates/consumer-AGENTS.md:2` | O usuário usa o plugin também no Claude Code. A integração só traz os comandos do Codex e pressupõe `AGENTS.md`. A skill `setup-matt-pocock-skills` (passo 4) grava o bloco em `CLAUDE.md` se ele existir, e só depois em `AGENTS.md`. Nesse caso, o bloco ASE ("cole abaixo do bloco do setup") e o bloco das skills podem ir parar em arquivos diferentes. Não está descrito como o bloco ASE chega ao Claude Code | US-01; exatidão sobre as skills; AC-09 |
| F-07 | MEDIUM | `core/lifecycle.md:94`; `core/conventions.md:26`; `templates/artifacts.md` §1 | O G1 exige "Spec com o adendo ASE completo: … **ACs** …". Mas os ACs ficam nos tickets (`conventions.md:26`), criados no Planning, depois do G1, e o adendo não tem seção de ACs nem de drivers. Como escrito, o G1 não pode ser cumprido, e a própria SPEC-000 não o cumpre | US-04; AC-04 |
| F-08 | MEDIUM | `core/conventions.md:64`; `templates/consumer-AGENTS.md:31`; `core/lifecycle.md:72-79` | O Review Agent lê `lifecycle.md` §3.3 e §4, mas o formato do `review.md` (`templates/artifacts.md` §3: cabeçalho, eixo Evidence, Findings) só é citado na tabela do §1, que ele não lê. As métricas M3 e M5 do piloto dependem desse formato | US-01; AC-11; NC-10 da v1 (mesma classe de problema) |
| F-09 | MEDIUM | `integrations/matt-pocock-skills.md:38`; `core/lifecycle.md:51` | O `prototype` é acionável pelo agente e, no passo 6, "commit it to a throwaway branch" e "Fold any validated decision into the real code". A integração diz "branch descartável", mas não restringe o commit nem a escrita em código real. O protótipo cai na Discovery, cujo papel (Spec Architect) "não pode escrever código de produção" | Exatidão sobre as skills; pilar 05; `lifecycle.md` §3.1 |
| F-10 | MEDIUM | `core/lifecycle.md:67`; `docs/adr/0003-…:9` | A refatoração acontece "depois da revisão, guiada pelos achados". Não está dito se uma refatoração feita após um `APPROVED` (por exemplo, por smells marcados como sugestão) exige nova revisão. O G4 pede só "regressão depois da última correção" (`lifecycle.md:117`), o que deixa um caminho para código não revisado chegar a `done` | US-04; ADR-0003 |
| F-11 | MEDIUM | `templates/consumer-AGENTS.md:10`; `templates/CODING_STANDARDS.md:10`; `profiles/README.md` | O consumidor declara um único perfil. Um repositório com backend e front-end (o caso típico da diretriz 2) não tem como aplicar dois perfis, nem definir qual vale para qual pasta ou container, nem rodar dois conjuntos de comandos de evidência no G3 | Diretriz 2; US-05 |
| F-12 | LOW | `core/lifecycle.md:15`, `:24`, `:36` | "Análise arquitetural" e "Configuração das skills" são capacidades sem linha nem fallback no §2. O fallback de "Síntese de spec" aponta para `artifacts.md` §1, que só tem o adendo, não a estrutura da spec (problem, solution…) | AC-02; QA-03 |
| F-13 | LOW | `integrations/matt-pocock-skills.md:20`, `:79` | O §1 manda rodar `setup-matt-pocock-skills`, mas a skill não aparece nas tabelas, e o §5 diz que "qualquer skill fora das tabelas acima… não é usada" | AC-08; coerência interna |
| F-14 | LOW | `templates/CODING_STANDARDS.md:10`; `profiles/java-spring-boot/profile.md:94` | O template declara normativos os §2, §3 e §5 do perfil. O §5 do perfil diz que entram só o §2.2 e o §3.3 | Coerência entre documentos |
| F-15 | LOW | `integrations/matt-pocock-skills.md:35`, `:75`, `:61` | Algumas restrições contradizem chamadas internas das skills: (a) `grilling` "só na Discovery ou via `grill-with-docs`", mas `grill-me` e `improve-codebase-architecture` (passo 3) também a chamam; (b) `writing-for-agents` "só ao editar AGENTS.md…", mas `retro` (passo 1) sempre a chama; (c) `implement` chama `code-review` na mesma sessão, o que não atende a "sessão nova", e isso não está dito | Exatidão sobre as skills |
| F-16 | LOW | `templates/artifacts.md:62` | `Tests: <Class>#<method>` é notação Java num template neutro de stack | QA-02; diretriz 2 |
| F-17 | LOW | `core/architecture.md:3`, `:19`, `:23-28`, `:38`, `:71`; `core/lifecycle.md:24` | Imprecisões nos conceitos: (a) "architecturally-evident coding style" é um termo de George Fairbanks (*Just Enough Software Architecture*), que Simon Brown cita, mas o cabeçalho o atribui a Brown; (b) para Brown, o diagrama Component é opcional ("só se agregar valor"), e o ASE o exige para cada container sem dizer que isso é uma escolha do ASE; (c) o risk-storming omite a identificação **independente** dos riscos antes da convergência, que é o ponto central da técnica; (d) "cenários de falha testáveis" confunde o cenário de atributo de qualidade (estímulo → resposta medida) com um cenário de falha. O template (`artifacts.md:27`) está certo; (e) "ADR PROPOSED" (`lifecycle.md:24`) contra `proposed` no resto | Fidelidade conceitual (item 7) |
| F-18 | LOW | `profiles/README.md:26-31` | As notas de front-end não cobrem suítes e2e, visuais e de acessibilidade em §3 e §4. O nome de suíte "Component" do perfil Java colide com "componente de UI", e o contrato não pede que o perfil resolva isso nos nomes de suíte | Diretriz 2; US-05 |
| F-19 | LOW | `.scratch/000-framework-vision/issues/03-…:19` | A evidência declarada para AC-11 (1.692 bytes) não se reproduz: `wc -c` dá 1822. O arquivo mudou depois de a evidência ser registrada | Pilar 06; G3 |

Contagem: 0 BLOCKER, 2 HIGH, 9 MEDIUM, 8 LOW.

Situação dos achados da review-v1 (tabela do ticket 04):

| v1 | Situação |
|---|---|
| NC-01 | **Aberto** (AC-09; agora também no Claude Code) |
| NC-02, NC-03, NC-04, NC-06, NC-07, NC-08, NC-09, NC-11, NC-12 | Resolvidos (conferido nos arquivos citados) |
| NC-05 | Parcial: "tarefas simples" continua perdida (F-02 g). Os demais itens foram restaurados |
| NC-10 | Resolvido para Delivery e Retrospective, mas a mesma classe de problema reaparece na Review (F-08) |
| Burocracia 1–3, M1/M6 | Resolvidos |
| Contradição "SPEC-000 não passaria no G1" | Reaparece por outro motivo (F-07) |
| AGENTS.md antigo em `<workspace>/` | Não verificável neste ambiente (premissa A4) |

## Risks

- **Divergência de versões entre agentes.** A v1 registrou 1.3.1 (`49dd158`) no Claude Code. Esta revisão confere o repositório em 1.3.2. Sem listagem, não se sabe qual versão está em cada agente, e o plugin se atualiza sozinho.
- **Metadados do `tdd` contraditórios.** A `description` do SKILL.md e o `agents/openai.yaml` ("Test-driven red-green-refactor") ainda falam em refactor, enquanto o corpo diz que refatorar não faz parte do ciclo. Um agente que lê só a descrição pode refatorar dentro do ciclo, contra o ADR-0003.
- **Subagentes disparados por skills.** `research` (agente em background), `grilling` (subagentes para buscar fatos), `improve-codebase-architecture` e `codebase-design` (design-it-twice) abrem subagentes. A regra de `principles.md:41` só os proíbe "quando ampliarem escopo ou permissões", o que deixa a decisão ao agente.
- **`wizard` grava segredos.** A skill escreve em `.env` e em `gh secret`. A restrição "só quando pedido" não trata de segredos.
- **Sem Git no repositório do ASE.** Não há baseline para o G3 ("diff limitado ao escopo"), e a revisão desta spec não pôde usar o `code-review` como a skill prevê.
- **Viés de avaliação.** Executor e revisor são da mesma família de modelo.
- **Burocracia (H08).** O volume é moderado. Os pesos principais são: o diagrama Component obrigatório por container, a aprovação de seams registrada por ticket com nome e data, a regressão completa três vezes (ticket, G3, G4) e o achado repetido no `review.md`. Vale medir no piloto antes de cortar.

## Optional suggestions

- No `review.md`, trocar a tabela Findings por severidade e local anotados dentro das seções Standards e Spec. Hoje o mesmo achado aparece duas vezes, e a skill pede para não fundir os eixos.
- Mover `core/conventions.md` §3 (layout) e o vocabulário de status de ticket para `integrations/matt-pocock-skills.md`. Deixar no `core/` só os identificadores (§2).
- Na integração, registrar o comportamento real do `grilling` (rodadas com a fronteira inteira) e decidir: aceitar, o que muda o fallback e o princípio, ou restringir.
- No adendo da spec, acrescentar `Dependencies` e uma linha de critérios ("observáveis e verificáveis; Given/When/Then quando útil"). No G1, trocar "ACs" por "user stories e QAs testáveis".
- Na Review do bloco do consumidor e em `conventions.md` §4, acrescentar `templates/artifacts.md` §3.
- Trocar o "fecha o model-code gap" por "reduz", em linha com Fairbanks. Citar Fairbanks como origem do architecturally-evident coding style.
- Substituir a evidência por palavra-chave de AC-12 por uma tabela regra a regra (seção do baseline → destino ou justificativa).

## O que depende do humano

1. **AC-09:** listar as skills instaladas no Codex e no Claude Code, com versão, data e divergências contra as 27 do 1.3.2. A afirmação "plugin completo" não basta como evidência.
2. Confirmar ou rejeitar as premissas A1–A5. Depois, aprovar os ADRs 0002–0009 ou passá-los para `proposed` (F-05).
3. Decidir sobre F-01 e F-02: restaurar cada regra ou registrar a justificativa da remoção.
4. Confirmar a A4 (mover os arquivos de `<workspace>/`), que não pode ser verificada aqui.
5. Depois das correções, uma nova revisão em sessão nova, de preferência com outro modelo.

## Verdict

**REJECTED.** Há dois HIGH abertos (F-01, F-02), e há ACs obrigatórios sem evidência ou com evidência que não se reproduziu: AC-09 (listagem do catálogo instalado ausente), AC-12 (regras perdidas), AC-01 (o grep não cobria os termos que aparecem no `core/`) e AC-13 (NC-01 aberto, NC-05 parcial).
