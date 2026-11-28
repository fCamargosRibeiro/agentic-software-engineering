# 04: Piloto, documentos de raiz e limpeza

**What to build:** o plano do piloto com registros no consumidor, README, AGENTS, GLOSSARY, CHANGELOG e ADRs; a remoção dos arquivos da v1; e o tratamento de todos os achados de `review-01.md`.

**Blocked by:** 01, 02, 03

**Status:** in-review

- [x] AC-12: Nenhuma regra do AGENTS.md original é perdida (CON-02).
- [x] AC-13: Todos os achados de `review-01.md` estão resolvidos ou justificados (tabela abaixo).
- [x] AC-14: Os arquivos da v1 sem uso foram removidos. Os mantidos têm uma função declarada.
- [x] AC-15: Não há código, CLI, Python nem skills copiadas (CON-01).

## Evidence

- Covers: US-07, US-08 · AC-12 a AC-15
- AC-12: a busca por palavra-chave foi **substituída** por uma rastreabilidade regra a regra em [`baseline-traceability.md`](../baseline-traceability.md): 103 linhas de regra, 96 preservadas, 7 alteradas com justificativa, 0 removidas sem destino.
- AC-15: `git ls-files --others --cached --exclude-standard` → só `.md`, `LICENSE` e `.gitignore` (permitidos pela CON-01). Nenhum `SKILL.md`.

### Resolução da review-01

| Achado | Resolução |
|---|---|
| NC-01 catálogo | Instalação no Codex conferida (ticket 03, AC-09). Claude Code pendente, fora do piloto |
| NC-02 RNF-05 | A regra de contagem de arquivos saiu. Substituída por QA-01 (leitura por sessão) e QA-03 (sem duplicação) |
| NC-03 log do piloto em `.ase/` | ADR-0008: registros no consumidor |
| NC-04 4 documentos por sessão | As skills obrigatórias estão no bloco do consumidor. `integrations/` só é lido no setup (QA-01) |
| NC-05 regras perdidas | Restauradas: dispensa de skill (`principles`), `docs/standards/`, Micrometer conforme spec (`project-rules`), catálogo antes do uso (`integrations` §6), OK/NOK e riscos (`artifacts` §3) |
| NC-06 fases da matriz | A integração mapeia capacidades. Cada capacidade tem fase definida em `lifecycle` §1–2 |
| NC-07 idioma dos testes | ADR-0007: nomes de teste em inglês; o padrão sintático é do perfil |
| NC-08 `wizard` e `grilling` | Classificadas com restrição (`integrations` §2, §4) |
| NC-09 `writing-for-agents` sem fallback | Movida para skills neutras com restrição, com fallback |
| NC-10 leituras por fase | Linhas de Setup, Delivery e Retrospective adicionadas. A leitura de Implementation inclui o `lifecycle` §4 (Documentação), que o G3 exige |
| NC-11 subagentes só no ADR | Declarado em `lifecycle` §3.3 e em `artifacts` §3 |
| NC-12 ambiguidade de "finding" | `GLOSSARY.md` separa achado de revisão de ASE finding. O `pilot.md` usa os dois termos explicitamente |
| Revisão na mesma sessão | `lifecycle` §1: deve ser sessão nova. Se impossível, a limitação é declarada e o humano decide no G4 |
| Aprovação separada no G2 | Pode ser junto com o G1 |
| Retrospectiva "aprovar o quê" | O humano decide quais findings aceitar |
| Glossário obrigatório no G1 | Só se houver termos novos |
| M6 e M1 com janelas diferentes | Mesma janela (`pilot-log.md`) |
| AGENTS.md antigo em `<workspace>/` | Movido para `<workspace>/_arquivo/` (premissa A4) |

### Resolução da review-02

| Achado | Resolução |
|---|---|
| F-01 merge e mudanças destrutivas | Restaurados em `principles` (Autorização), no bloco do consumidor e no `AGENTS.md` |
| F-02 regras perdidas | (a) checagens obrigatórias em `lifecycle` §3.3 e `artifacts` §3; (b) impacto em cada achado; (c) dependências no adendo e ACs observáveis com Given/When/Then; (d) bootstrap só após autorização; (e) `lifecycle` §4 Documentação; (f) adendo do PR (`artifacts` §4); (g) tarefas simples; (h) relatórios por papel; (i) checagens antes de codificar. Tudo conferido em `baseline-traceability.md` |
| F-03 `grilling` em rodadas | O ASE aceita rodadas numeradas; desvio justificado na rastreabilidade (L99) |
| F-04 neutralidade | Layout e labels movidos para `integrations` §1; o `core` usa nomes lógicos; grep ampliado sem ocorrências |
| F-05 ADRs sobre premissas | 0003, 0004, 0007 e 0008 → `proposed` |
| F-06 Claude Code | Comando de instalação, `CLAUDE.md` com `@AGENTS.md` e a ordem em relação ao setup (`integrations` §1) |
| F-07 G1 impossível | O G1 exige user stories e QAs; os ACs ficam no G2 |
| F-08 formato do review.md | Referenciado em `lifecycle` §3.3, `conventions` §4 e no bloco do consumidor |
| F-09 `prototype` | Commit exige autorização; decisões só chegam ao código pela spec e pelos tickets |
| F-10 refatoração após APPROVED | Exige revisão do delta; o G4 exige revisão do último estado do código |
| F-11 full-stack | Um perfil por caminho ou container; evidência roda para cada perfil afetado |
| F-12 capacidades sem fallback | 16 capacidades com procedimento alternativo |
| F-13 setup fora das tabelas | Linha própria em `integrations` §2 |
| F-14 seções normativas | O template aponta para o §5 do perfil, e o §5 lista §2.2, §3.2 e §3.3 |
| F-15 chamadas internas das skills | `grilling`, `writing-for-agents` e `implement`/`code-review` ajustados em `integrations` §2 a §4 |
| F-16 notação Java | `<identificador do teste>` |
| F-17 conceitos | Fairbanks como origem; o Component marcado como escolha do ASE; risk-storming com identificação independente; QA como cenário com medida; `proposed` em minúsculo |
| F-18 front-end | Suítes e2e, visual e acessibilidade; nomes de suíte sem ambiguidade |
| F-19 evidência de bytes | Reexecutada (ticket 03) |
| Riscos | Metadado do `tdd` registrado; subagentes de skills mapeadas (ADR-0005); segredos (`principles` e `wizard`); skills nativas do Codex (`integrations` §5) |

### Resolução da review-03 (Codex)

| Achado | Resolução |
|---|---|
| Std-1, C-05 escrita da `research` | ADR-0005: exceção para um único arquivo novo em `docs/research/`; integração §2 |
| Std-2, Spec-4, C-03 `CLAUDE.md` existente | Integração §1: tabela por estado inicial; mover só o bloco das skills, com autorização, sem apagar outras linhas |
| Std-3 ADR-0003 pendente | Aceito pelo usuário; ADR `accepted` |
| Std-4 caminhos no consumidor | Todos com o prefixo `.ase/`; `CODING_STANDARDS.md` marcado como raiz do projeto |
| Std-5 status `review` | `in-review` e `done` definidos como extensões ASE (`conventions` §2, integração §1); tickets em `in-review` |
| Std-6 perfil "em uso" | "Planejado para o piloto 001 (ainda não usado)" |
| Spec-1, C-02 trabalho sem commit | `lifecycle` §3.3 (o objeto é o estado entregue) e integração §2: diff da árvore e arquivos não rastreados |
| Spec-2 tickets `done` sem evidência | Todos em `in-review` até o G4 |
| Spec-3, C-04 instalação | README e ADR-0006: `ASE_REPO_URL`, pré-condição de publicação e `git add .ase .gitmodules` |
| Spec-5 Setup na matriz | Linha Setup no bloco do consumidor |
| Spec-6 skill ausente ou alterada | Bloco do consumidor: informar, procedimento alternativo, finding |
| Spec-7 `codebase-design` | Integração §2 e bloco do consumidor: chamada pela `tdd` quando o design estiver em questão (mudança de condição registrada na rastreabilidade L109) |
| C-01 G2 antes de implementar | `lifecycle` §3.2 e bloco do consumidor exigem G2 |
| C-06 ciclos de revisão | Um relatório por ciclo (`review-NN`). O `review-01` é a base de M3 e M5. Relatórios deste repositório renomeados para review-01, 02 e 03 |
| C-07 PowerShell | `.\gradlew.bat` |
| C-08 §6 → §7 | `pilot-log.md` corrigido |
| C-09 `wizard` e segredos | Integração §4: nenhum valor de segredo em arquivo, nem em `.env`; o humano preenche e o `.env` fica no `.gitignore` |
| E-01 dependências | Seção Dependencies na spec |
| E-02 "build" | Spec e `AGENTS.md`: proíbem **nomes**; o conceito é permitido |
| E-03 `.gitignore` | CON-01 inclui arquivos de configuração do repositório |
