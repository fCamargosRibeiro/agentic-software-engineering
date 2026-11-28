# Review — SPEC-000

| Field | Value |
|---|---|
| Baseline | Commit inicial de `main` @ `a318f4440352cafae8069c898b4c1860e13ea84b` |
| Reviewer | Codex (GPT-6), sessão nova: sim, 2026-11-28 |
| Subagents used | Sim. Três subagentes somente leitura, com contextos novos. Dois executaram os eixos Standards e Spec de `code-review` em paralelo. O terceiro aplicou a skill nativa `review-agent` às checagens obrigatórias. |
| ASE / skills version | ASE 0.1.0-alpha · mattpocock-skills 1.3.2 @ `bbadaa631c37af594e5a05c9cefacd9956136b18` · `review-agent` instalada em `~/.codex/skills/.system/`, sem versão declarada no SKILL.md |
| Verdict | **REJECTED** |
| Conformity | **NOK** |

**Objeto da revisão.** O commit inicial contém apenas o README. `git log a318f44..HEAD --oneline` e `git diff a318f44...HEAD` retornaram vazios. Para revisar a entrega real, os três revisores usaram a comparação com a árvore de trabalho. `git diff a318f44` cobriu três arquivos rastreados, inclusive o índice. `git ls-files --others --exclude-standard` identificou outros 35, lidos como adições. Os relatórios v1 e v2 foram usados como histórico.

## Standards

1. **Definir quem grava o resultado de uma pesquisa.** A integração classifica o subagente de `research` como somente leitura. Os passos 2 e 3 da skill instalada atribuem a ele a escrita do Markdown no repositório. A integração precisa indicar quem salva o retorno ou quando obter autorização de escrita. [HIGH · integrations/matt-pocock-skills.md:69 · a pesquisa pode escrever sem autorização ou terminar sem o artefato · ADR-0005]
2. **Preservar o conteúdo de um `CLAUDE.md` existente.** Nesse cenário, o setup grava nele o bloco das skills. A receita seguinte orienta deixá-lo com uma única importação, sem explicar como preservar o bloco e as instruções anteriores. [HIGH · integrations/matt-pocock-skills.md:41 · perda de regras do consumidor e de configuração do tracker · core/principles.md, Trabalho do usuário]
3. **Resolver a aprovação do ciclo de refatoração.** O núcleo exige que a refatoração ocorra depois da revisão. O ADR-0003 está `proposed` e o próprio campo de aprovação da spec ressalva essa decisão. [HIGH · core/lifecycle.md:85 · o consumidor aplica como obrigatória uma alteração do ciclo original ainda pendente de decisão · spec.md:78 e core/principles.md, Aprovação]
4. **Ancorar os caminhos no consumidor.** A tabela que será copiada para a raiz usa `core/` e `templates/` junto de `CODING_STANDARDS.md`. Os dois primeiros ficam sob `.ase/`, o terceiro na raiz. [MEDIUM · templates/consumer-AGENTS.md:36 · ponteiros podem falhar ou levar a um arquivo homônimo do projeto · ADR-0006 e US-01]
5. **Usar um status de ticket reconhecido.** Os tickets 03 e 04 usam `review`. O vocabulário de triagem configurado por padrão, acrescido de `done` pela integração, não inclui esse estado. [MEDIUM · .scratch/000-framework-vision/issues/03-skills-integration-and-templates.md:7 e 04-pilot-root-and-cleanup.md:7 · a triagem não distingue o estado desses tickets · core/conventions.md:31]
6. **Descrever o uso real do perfil Java.** O catálogo diz “Em uso no piloto 001”, enquanto o plano registra `planned` e identifica o consumidor como um repositório a criar. [MEDIUM · profiles/README.md:9 · o catálogo antecipa uma adoção ainda sem registro · core/principles.md, Medições e versões]

## Spec

1. **Incluir o trabalho sem commit na revisão obrigatória.** A integração exige a `code-review`, cujo passo inicial compara o baseline a `HEAD` e exige um diff não vazio. O comando padrão omitiu toda a entrega nesta revisão. Com commits parciais, ele pode retornar conteúdo e ainda omitir o estado final. [HIGH · integrations/matt-pocock-skills.md:76 · revisão incompleta ou interrompida antes dos dois eixos · US-04, spec.md:28 e G4]
2. **Vincular o encerramento dos tickets à evidência que o sustenta.** Os tickets 01 e 02 estão `done`, embora o último parecer anterior seja `REJECTED`. O histórico registra a autorização das correções. Falta evidência do encerramento, e a spec continua em `review`. [HIGH · .scratch/000-framework-vision/issues/01-neutral-core.md:7 e 02-profile-contract.md:7 · o status sugere aceite que os artefatos não demonstram · US-04, spec.md:28]
3. **Tornar a instalação descrita reproduzível.** O comando Bash contém `<usuario>`, interpretado pelo shell como redirecionamento. O checkout seguinte depende de `v0.1.0-alpha`. O inventário local de tags está vazio e o commit inicial contém apenas o README. A documentação precisa identificar a pré-condição de publicação e usar uma URL executável ou sinalizar a substituição necessária. [HIGH · README.md:47 · um consumidor que seguir a sequência não obtém a metodologia revisada · US-01, spec.md:25]
4. **Cobrir o setup em projetos que já usam Claude Code.** Se `CLAUDE.md` existir antes do setup, criar a importação posteriormente não move o bloco para `AGENTS.md`. O procedimento precisa contemplar esse estado inicial. [HIGH · integrations/matt-pocock-skills.md:36 · Codex pode ficar sem os ponteiros e Claude pode perder regras anteriores · US-01, spec.md:25]
5. **Incluir Setup na matriz do consumidor.** O ciclo define oito fases. A matriz começa em Discovery e cobre sete. [MEDIUM · templates/consumer-AGENTS.md:36 · falta a fase de configuração no bloco que promete orientar todas as fases · AC-11 e US-01]
6. **Cobrir a ausência ou mudança de uma skill obrigatória.** A regra entregue ao consumidor cobre dispensa e tarefa simples. Para uma skill ausente ou alterada, a spec exige aplicar o procedimento alternativo e registrar um finding. [MEDIUM · templates/consumer-AGENTS.md:44 · o implementador pode parar ou prosseguir sem registrar a divergência · spec.md:113, Error cases]
7. **Dar destino à regra original sobre design de módulos.** A matriz de rastreabilidade declara preservada a instrução de usar `tdd` e `codebase-design` quando disponíveis. A linha de Implementation do consumidor só indica `tdd`. O mapeamento da capacidade na integração não registra a mudança da condição de uso. [MEDIUM · .scratch/000-framework-vision/baseline-traceability.md:77 · uma regra do original deixa de chegar ao implementador sem justificativa · CON-02, spec.md:98 e AC-12]

**Síntese da code-review.** Standards teve 6 achados, com severidade máxima HIGH em permissões, preservação de instruções e aprovação. Spec teve 7 achados, com máxima HIGH em cobertura da revisão, encerramento de tickets e instalação.

## Mandatory checks

| Checagem | Resultado | Achados |
|---|---|---|
| Contratos e compatibilidade | NOK | A instalação em consumidores existentes pode perder instruções (Standards 2 e Spec 4). O contrato de comandos do perfil também falha no PowerShell padrão (C-07). A comparação entre código e diagrama Component não se aplica à entrega documental. |
| ADRs | NOK | Os status dos nove arquivos correspondem ao inventário em `spec.md:79`. O núcleo já aplica o ADR-0003 pendente (Standards 3). O procedimento de instalação também pode registrar uma revisão diferente da escolhida (C-04). |
| Segurança | NOK | A permissão de escrita da pesquisa diverge entre a integração e o ADR-0005 (Standards 1). Há ainda uma lacuna no tratamento de segredos (C-09). |
| Concorrência | Não se aplica | A mudança entrega documentação. O perfil Java prevê isolamento e testes determinísticos. Os três subagentes trabalharam somente em leitura. |
| Performance | Não se aplica a desempenho de software | QA-01 trata das leituras da sessão e foi examinado no AC-11. O piloto está planejado, sem medição de overhead ou ganho. |
| Escopo | NOK | O inventário corresponde à metodologia e à sua documentação. Há decisões pendentes tratadas como regras e uma restrição de formato incompatível com o inventário literal (Standards 3 e E-03). |
| Testes | NOK | Os testes previstos para esta spec são documentais. Há contraexemplos na matriz abaixo. O G3 permanece aberto. |

**Revisão complementar de defeitos (`review-agent`).** As prioridades P1 a P3 são as da skill. Cada item traz a severidade ASE correspondente.

- C-01 [P1] **Conferir o G2 ao iniciar a implementação.** Um ticket desbloqueado pode existir assim que termina o fatiamento. As pré-condições cobrem aprovação da spec e dos seams. A leitura indicada para a sessão de implementação omite o G2, que exige o aceite humano do fatiamento. [HIGH · core/lifecycle.md:70 · o primeiro teste pode começar antes da aprovação dos tickets · US-03, US-04 e core/lifecycle.md:163]
- C-02 [P1] **Incluir alterações sem commit.** O diff padrão vazio foi reproduzido nesta sessão (Spec 1). [HIGH · integrations/matt-pocock-skills.md:76 · entrega omitida da revisão · US-04 e G3/G4]
- C-03 [P1] **Preservar o arquivo de instruções existente.** O passo 4 do setup 1.3.2 confirma a preferência por `CLAUDE.md` quando já existe (Standards 2 e Spec 4). [HIGH · integrations/matt-pocock-skills.md:41 · perda de instruções locais · US-01]
- C-04 [P2] **Registrar no índice do consumidor a revisão escolhida do submódulo.** `git submodule add` prepara a referência inicial. Um checkout posterior dentro de `.ase/` não atualiza a referência já preparada no repositório pai. [MEDIUM · README.md:48 · se a tag divergir da ponta padrão, o próximo commit do índice pode fixar a versão errada · ADR-0006]
- C-05 [P2] **Atribuir a escrita da pesquisa a um papel autorizado.** A skill instalada atribui a gravação ao subagente (Standards 1). [MEDIUM · integrations/matt-pocock-skills.md:69 · a execução exige resolver um conflito de permissões · ADR-0005]
- C-06 [P2] **Preservar os ciclos de revisão para o piloto.** A coleta no G4 depende de um único `review.md`, cujo template guarda um veredito. Uma revisão posterior pode substituir os achados da primeira antes do registro de M3 e M5. [MEDIUM · pilots/001-context-aware-observability/pilot.md:59 · perde-se a base para apurar violações corrigidas e aceite na primeira revisão · US-07, H05, M3 e M5]
- C-07 [P2] **Usar o caminho do wrapper local no PowerShell.** Em um projeto com o wrapper apenas na raiz e fora do PATH, os comandos Windows precisam de `.\gradlew.bat`. [MEDIUM · profiles/java-spring-boot/profile.md:87 · baseline e regressão podem falhar antes de executar testes · AC-06 e contrato de perfil §4]
- C-08 [P3] **Apontar o log para o procedimento de catálogo.** O campo de baseline aponta para §6. A conferência e o registro de divergências estão no §7 da integração. [LOW · templates/pilot-log.md:13 · o operador chega à seção errada ao coletar evidência · US-07 e AC-09]

**Checagem adicional do revisor.** C-09. A restrição da `wizard` impede embutir valores no script. A skill instalada, em `wizard/SKILL.md:37`, também orienta persistir os valores capturados em execução. Um script pode satisfazer a restrição escrita e ainda gravar o segredo em `.env`. [HIGH · integrations/matt-pocock-skills.md:103 · um consumidor pode persistir credenciais em arquivo local · core/principles.md, Segredos]

## Evidence

Os caminhos curtos de spec, tickets e revisões históricas abaixo são relativos a `.scratch/000-framework-vision/`. “Inspeção” designa leitura dos arquivos. As verificações do perfil avaliam o documento entregue. Não houve execução de um aplicativo consumidor.

| AC | Teste | Comando | Resultado | OK/NOK |
|---|---|---|---|---|
| AC-01 | 01 · US-01/02 · independência do núcleo | Busca com `rg -ni` pelo vocabulário do ticket 01 em `core/` e leitura de `core/architecture.md` | Zero ocorrências do vocabulário de produtos, skills e tracker pesquisado. O núcleo menciona “build” nas linhas 53 e 63. Sob a redação literal da spec, a busca do ticket não demonstra a proibição inteira (E-02). | NOK |
| AC-02 | 01 · US-02/QA-03 · alternativas por capacidade | Inspeção de `core/lifecycle.md:35–50` e da integração | 16 capacidades, cada uma com uma linha de alternativa ou remissão ao procedimento. | OK |
| AC-03 | 01 · US-06 · cobertura de arquitetura | Inspeção de `core/architecture.md` §1–6 | Drivers, identificação independente de riscos, quatro níveis C4, três diagramas suplementares, organização por componente e vocabulário de módulos presentes. | OK |
| AC-04 | 01 · US-03/04 · conteúdo dos gates | Inspeção de `core/lifecycle.md` §5 | Quatro checklists tipados. G1 contempla consistência e glossário condicional. G2 permite aprovação conjunta. O consumo do G2 pelo implementador é tratado em C-01. | OK |
| AC-05 | 02 · US-05 · contrato de perfil | Inspeção de `profiles/README.md` §Contrato, notas de front-end e modelo | Seis seções ordenadas, modelo e orientação para front-end presentes. | OK |
| AC-06 | 02 · US-05/06 · aderência do perfil Java | Inspeção de `profiles/java-spring-boot/profile.md` §1–6 | Nome de teste em inglês e checagem ArchUnit encontrados. Os comandos Windows da seção obrigatória de evidência falham no cenário C-07. | NOK |
| AC-07 | 02 · US-05/QA-02 · extensão por perfil | `rg -n -e 'profiles/' -e 'java-spring-boot' core` e inspeção do modelo | O núcleo não seleciona a stack pelo nome. O modelo e a tabela por caminho permitem declarar um perfil sem editar o núcleo. | OK |
| AC-08 | 03 · US-01/02 · classificação do catálogo | Leitura de `.claude-plugin/plugin.json` e comparação dos nomes em `skills[]` com a integração §2–6 | Todos os 27 nomes do manifesto local 1.3.2 constam da integração. As restrições de execução têm achados próprios. | OK |
| AC-09 | 03 · US-01 · identidade da instalação Codex | Leitura de `.codex-marketplace-install.json`, do manifesto e da integração §7 | Revisão local `bbadaa631c37…` e versão 1.3.2 coincidem com o registro. As seis pastas de skills nativas também estavam presentes. Claude Code está fora do critério deste ticket. | OK |
| AC-10 | 03 · US-03/04 · artefatos | Inspeção de `templates/artifacts.md` §1–4 | Adendo da spec, evidência do ticket e relatório de revisão presentes. | OK |
| AC-11 | 03 · US-01/QA-01 · orientação por fase | Comparação das linhas de fase em `core/lifecycle.md` e `templates/consumer-AGENTS.md` | Implementação aponta ao lifecycle e perfil §2–4. O arquivo mede 2.457 bytes, mas a matriz cobre sete das oito fases e omite Setup (Spec 5). | NOK |
| AC-12 | 04 · CON-02 · preservação do original | `git rev-parse :AGENTS.md`, `git hash-object pilots/001-context-aware-observability/baseline-agents.md` e leitura da matriz | Os dois blobs coincidem em `379c245…`. Há 103 linhas de mapeamento. A regra do original na linha 109 fornece um contraexemplo à preservação declarada (Spec 7). | NOK |
| AC-13 | 04 · US-04/08 · resolução da review-v1 | Leitura de `review-v1.md`, ticket 04 e destinos indicados | As 12 NCs têm linhas de resolução. A NC-10 apontava que a leitura de Implementation omitia a seção de documentação exigida pelo G3. A matriz atual ainda manda ler §3.2 e §5, enquanto o G3 remete ao §4. O ticket registra apenas a inclusão de Delivery e Retrospective. A entrada de NC-01 ainda chama a verificação Codex de pendente apesar do ticket 03. | NOK |
| AC-14 | 04 · US-08 · limpeza da v1 | `git ls-files --others --cached --exclude-standard`, mapa de AGENTS.md e evidência histórica em `review-v2.md:81` | Os caminhos legados identificados na revisão anterior estão ausentes. O inventário atual conserva o baseline, o plano e os pareceres históricos com função documentada. A inspeção cobre o estado presente do repositório. | OK |
| AC-15 | 04 · CON-01 · ausência de código ou skill copiada | `git ls-files --others --cached --exclude-standard` | Antes deste relatório, 36 arquivos Markdown, `LICENSE` e `.gitignore`. Nenhum código executável, CLI, Python ou `SKILL.md`. Ressalva sobre o texto literal da constraint em E-03. | OK |

**Achados do eixo Evidence**

- E-01. **Declarar as dependências da spec.** Entre Constraints e Error cases há apenas Assumptions. A seção exigida pelo adendo não aparece, embora as decisões adotadas dependam de ADRs e de uma versão das skills. [MEDIUM · .scratch/000-framework-vision/spec.md:101 · o artefato em revisão não demonstra o item de dependências do G1 · core/lifecycle.md:153 e templates/artifacts.md:34]
- E-02. **Conciliar a regra de neutralidade com o teste do AC-01.** A spec proíbe citar “build”, o núcleo exige checagem de arquitetura “no build” e o teste busca nomes concretos. Se a intenção for proibir tecnologias específicas, o núcleo atende à busca reexecutada, mas a redação permite dois vereditos. [MEDIUM · .scratch/000-framework-vision/spec.md:37 · revisor e implementador podem aplicar critérios diferentes · AC-01 e consistência interna do G1]
- E-03. **Conciliar “só Markdown” com o inventário.** A afirmação do ticket 04 de que existem somente Markdown e licença omite `.gitignore`. O arquivo exclui apenas `/.idea/`; o problema é a afirmação de evidência e a ausência de exceção na constraint. [LOW · .scratch/000-framework-vision/issues/04-pilot-root-and-cleanup.md:18 · a saída registrada não demonstra CON-01 como redigida · spec.md:97 e pilar de evidência]

**Gate G3 — NOK**

- [ ] **[cmd] Suíte completa e resumo nos tickets.** Não se aplica uma suíte Java a esta entrega documental. As verificações documentais são a suíte prevista em `spec.md:42`. A matriz contém verificações com resultado NOK.
- [ ] **[file] RED/GREEN ou justificativa por ticket.** Os quatro blocos de evidência descrevem inspeções ou resultados. Faltam justificativas por ticket para a ausência de RED e há resultados que a leitura atual contradiz.
- [ ] **[file] US/QA → ticket → AC → teste.** Os tickets abrangem todas as oito stories e os três QAs. As linhas `Covers` agregam intervalos. AC-11 e AC-12 são exemplos em que a evidência indicada não demonstra o comportamento.
- [x] **[cmd] Delta inspecionado contra o baseline.** Três caminhos rastreados e 35 novos antes deste relatório. O delta contém a metodologia, histórico e arquivos auxiliares de repositório. A ressalva literal a CON-01 está em E-03.
- [ ] **[file] Documentação coerente com as mudanças.** Os documentos previstos existem. Restam divergências entre instruções de setup, gates, perfil e integração.

## Risks

- A aprovação registrada cobre as cinco diretrizes e a aplicação das correções da review-v2. A1, A2, A3 e ADR-0003 ainda aguardam confirmação segundo `spec.md:78`. Os ADRs 0003, 0004, 0007 e 0008 continuam `proposed`. Não se identificou nos artefatos revistos um aceite específico do fatiamento v2 para G2.
- O SHA identifica o ponto de partida. A entrega está na árvore de trabalho. Alterações posteriores precisam de revisão do delta para que o parecer corresponda ao estado entregue.
- O piloto permanece `planned`. O checkout por tag e a inicialização do submódulo no ambiente do piloto não foram demonstrados. O parecer usa inspeção documental, sem resultados de piloto.

## Optional suggestions

Nenhuma adicional. Os pontos que exigem correção ou decisão estão nos achados. O veredito **REJECTED** mantém a SPEC-000 em revisão até a correção e uma nova revisão independente.
