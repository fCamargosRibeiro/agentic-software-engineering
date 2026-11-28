# Review — SPEC-000 (ASE 0.1.0-alpha)

| Campo | Valor |
|---|---|
| Spec | [SPEC-000](spec.md), status REVIEW |
| Papel | Review Agent (`framework/lifecycle.md` §4.3) |
| Data | 2026-11-28 |
| Baseline | `main` @ `a318f44` (Initial commit). O 0.1.0-alpha está no working tree, sem commit |
| Versão do ASE | 0.1.0-alpha (não publicado) |
| Versão das skills | Distribuição do Codex: não acessível nesta sessão. Consultada, como evidência complementar, a distribuição do Claude Code: `mattpocock-skills` 1.3.1, commit `49dd158` |
| **Resultado** | **REJECTED** |

## Independência e limitações

- A revisão foi feita em uma sessão nova, sem o contexto da implementação.
- O modelo é da **mesma família (Claude)** do executor (`tasks.md:209`). A lifecycle §4.3 recomenda outro modelo quando possível, então isso fica registrado como limitação.
- Não usei subagentes (ADR-0004).
- Não editei nenhum arquivo além deste relatório.

## Conformidade com a spec: **NOK**

## 1. Critérios de aceitação

| CA | Resultado | Evidência |
|---|---|---|
| CA-01 | **PARCIAL** | O Apêndice A.1 está completo e não tem linhas "pendente". Mas, na comparação regra a regra com o original, encontrei regras sem destino e sem justificativa (NC-05). Por isso a afirmação "Nenhuma regra foi removida" (`tasks.md:226`) não se sustenta |
| CA-02 | OK | [cmd] `grep -rniE 'java\|spring\|gradle\|junit\|mockito\|mdc\|codex\|lombok\|slf4j\|micrometer\|kotlin' framework/` → 0 ocorrências (exit 1) |
| CA-03 | OK | [arq] `lifecycle.md` §5 tem 4 gates e 23 critérios (G1: 6, G2: 6, G3: 5, G4: 6), todos marcados com [cmd], [arq] ou [humano] |
| CA-04 | **NOK** | Não há listagem do Codex anexada ao `log.md` (`log.md:25` "Pendente"; `integrations/matt-pocock-skills.md:66`; `tasks.md:237`). A evidência complementar está na seção 4 |
| CA-05 | **PARCIAL** | O RNF-02 está atendido: [cmd] `wc -c` deu 2.122 + 3.918 = 6.040 bytes, abaixo de 8 KB. O RNF-01 não está demonstrado (NC-04) |
| CA-06 | OK | [arq] `pilot.md` tem 8 hipóteses, 6 métricas (M1 a M6), coleta (§5), 6 limitações (§7) e nenhum resultado. O B-01 do `log.md` está marcado como "não conta como dado do piloto" |
| CA-07 | OK | [arq] O README tem problema, princípios, uso, integrações (Codex e skills), contribuição e limitações, e declara "0.1.0-alpha, não validado" (`README.md:5`) |
| CA-08 | OK | [cmd] `git ls-files --others --cached --exclude-standard` lista 25 arquivos: `.md`, `LICENSE` e `.gitignore`. Nenhum `SKILL.md`, nenhum diretório `.agents/` e nenhum código. `.idea/` está ignorado |
| CA-09 | **NOK** | Este relatório tem resultado REJECTED |

Verificação adicional: o original está preservado. [cmd] `git show :AGENTS.md | cmp - pilots/.../AGENTS.original.md` não mostrou diferenças.

## 2. Não conformidades

| ID | Sev. | Local | Problema | Impacto | Requisito |
|---|---|---|---|---|---|
| NC-01 | HIGH | `integrations/matt-pocock-skills.md:66`, `log.md:25`, `tasks.md:219` | O mapeamento de skills não foi conferido contra o catálogo instalado no Codex, e a versão do plugin não foi registrada | O release sai com a matriz sem verificação, e os findings do piloto ficam impossíveis de reproduzir | CA-04; lifecycle §4.3 ("nunca APPROVED com CA obrigatório não demonstrado") |
| NC-02 | HIGH | `spec.md:62-63`, `spec.md:127` (D2), `tasks.md:228` | O RNF-05 aprovado diz "cerca de 16 arquivos", mas há 25 (26 contando este relatório). A revisão R1, que resolveria isso, está **pendente de aprovação**. A spec está em REVIEW com um requisito violado e a correção ainda não foi decidida | A conformidade depende de uma decisão que ainda não foi tomada. Aprovar agora validaria o R1 sem aval humano | RNF-05; `principles.md:21` (mudança substantiva exige nova aprovação); spec §7 (conflito → decidir com o humano) |
| NC-03 | HIGH | `lifecycle.md:124`, `lifecycle.md:208`, `principles.md:74`, `consumer-AGENTS.md:20`, `pilot.md:63` | O G4 e a §3.9 exigem que o agente preencha o `log.md` do piloto. Mas esse log fica no repositório do ASE, que no consumidor é o `.ase/`, somente leitura. O modelo do consumidor dá um caminho alternativo só para os findings, não para o log de métricas | O G4 da primeira feature do piloto não pode ser satisfeito sem violar o pilar 07, o que contradiz o Objetivo da spec (§1: "suficiente para conduzir a primeira feature") | Spec §1; RF-07; RF-08; pilar 07 |
| NC-04 | MEDIUM | `consumer-AGENTS.md:26-30`, `lifecycle.md:5`, `integrations/matt-pocock-skills.md:37,39`, `adr/0002:21`, `tasks.md:220` | Com skills configuradas (que é o caso do piloto), `tdd` e `code-review` são "obrigatórios quando disponíveis". Só que é preciso ler `integrations/` para saber disso. Uma sessão de implementação lê então 4 documentos: principles, lifecycle, profile e integration. Além disso, o ADR-0002 generaliza o limite para "por sessão", e a fase de Specification lê também `templates/` (vários arquivos) | A afirmação "3 documentos do ASE por fase" (`tasks.md:220`) é imprecisa. O RNF-01 não é atendido como está escrito | RNF-01; CA-05 |
| NC-05 | MEDIUM | Vários | Regras do original sem destino nem justificativa (lista abaixo) | Comportamentos que o original garantia deixam de ser garantidos | RN-04; CA-01 |
| NC-06 | MEDIUM | `integrations/matt-pocock-skills.md:26-45`, `principles.md:39`, `lifecycle.md:9-13` | O pilar 04 diz "usar skills apenas na fase a que pertencem". Mas a matriz usa fases que não existem no ciclo de vida: Setup, Pesquisa, Domínio, Design, Diagnóstico, Evolução arquitetural, PR, Continuidade e Docs. Por exemplo, não fica decidível se `codebase-design` pertence a Planning ou a Implementation. O original atribuía essa skill ao Software Engineer (`AGENTS.original.md:109`) | A regra do pilar 04 fica indecidível para metade da matriz | RF-06 (fase por skill); pilar 04 |
| NC-07 | MEDIUM | `profiles/java-spring-boot/profile.md:52`, `spec.md:151`, `principles.md:9` | O A.1 classifica o idioma, incluindo o dos testes, como preferência de projeto, a ser um campo configurável. O perfil Java, que tem precedência menor que o `AGENTS.md` do consumidor, impõe nomes de teste em português e se declara "exceção à regra de código em inglês". Essa regra de inglês não existe no perfil nem no framework | Um consumidor Java em inglês herda uma convenção de projeto alheia, e o perfil passa a depender de uma regra de nível superior | Apêndice A.1 (destino); RN-01 (perfil = regras de tecnologia) |
| NC-08 | MEDIUM | `integrations/matt-pocock-skills.md:56` | `wizard` e `grilling` aparecem como "neutras, uso livre pelo humano". No catálogo consultado (1.3.1), as duas são **acionáveis pelo agente** (sem `disable-model-invocation`). `wizard` gera scripts, e `grilling` sobrepõe-se à Discovery | O uso dessas skills pelo agente fica sem regra de fase nem de restrição | RF-06 (acionamento e restrições); pilar 04 |
| NC-09 | LOW | `integrations/matt-pocock-skills.md:44` | `writing-for-agents` não tem fallback ("—") | O RF-06 exige fallback por skill | RF-06 |
| NC-10 | LOW | `consumer-AGENTS.md:24-30`, `lifecycle.md:200` | O G3 exige a documentação "conforme a seção 3.8", mas a linha de Implementation manda ler apenas §3.4 a §3.7. A Retrospective (§3.9, `templates/finding.md`), o controle de versão e PR (§6) e a continuidade (§7) não aparecem em nenhuma linha | O agente pode não ler a regra que um gate cobra | RF-07 |
| NC-11 | LOW | `docs/adr/0004-...md:27`, `lifecycle.md:151` | A obrigação de declarar no relatório o uso de subagentes existe só no ADR-0004. A §4.3 não a menciona | Regra que o Review Agent tende a não ler | Coerência entre ADR e lifecycle (`AGENTS.md:24`) |
| NC-12 | LOW | `pilot.md:39-40,72`, `lifecycle.md:160` | Em H04, H05 e no critério de sucesso 3, "findings" se refere a não conformidades da revisão. Na lifecycle e nos templates, "finding" é o `ASE-FINDING`, que não tem severidade | Métricas e sinais do piloto ficam ambíguos | RF-08 (métricas e coleta) |

### Regras perdidas (detalhe da NC-05)

| Regra original | Situação no 0.1.0 |
|---|---|
| §3 (`:50`): "Para tarefas simples ou quando o usuário optar por não acioná-las, aplicar o procedimento equivalente" | Perdida. A `integrations` §2 (`:21`) diz apenas "recomenda e **aguarda**", e o fallback só é acionado quando a skill falta (§5). Com isso, o agente pode bloquear à espera de uma skill que o usuário decidiu não usar |
| §4 (`:59`): `docs/standards/` como fonte de padrões complementares | Ausente da `lifecycle.md` §2 e sem justificativa |
| §2 (`:11`): Micrometer como integração "opcional, **conforme spec**" | O `project-context.md:9` diz "reutilizar quando adequado", o que perde a condição de existir spec |
| §3 (`:27`): verificar o catálogo "antes do uso" | A `integrations` §5 (`:60`) pede a verificação só "no início do piloto e a cada atualização". Como o plugin se atualiza sozinho, a atualização pode passar despercebida |
| §11 (`:155`): o relatório do Review Agent traz "conformidade OK/NOK, critérios atendidos, riscos" | A `lifecycle.md` §4.3 não exige esses itens. Eles foram incluídos neste relatório |

## 3. Contradições entre documentos

Além das NC-02, NC-03, NC-04, NC-06, NC-07 e NC-11, encontrei:

- **A separação da revisão é obrigatória ou não?** `lifecycle.md:25` diz que ela é "a única exigência de separação". A §4.3 (`:150`) permite fazer a revisão na mesma sessão, desde que a limitação seja declarada. Já o CA-09 exige "sessão separada". Isso é ambíguo, mas não bloqueia.
- **De onde nasce uma mudança no ASE?** `AGENTS.md:10` aceita "finding ou necessidade registrada". A RN-03 e o pilar 07 (`principles.md:75`) dizem só "findings". A própria SPEC-000 não nasceu de um finding, o que mostra que a regra mais ampla é a real.
- **A SPEC-000 não passaria no próprio G1.** A tabela de CAs não liga cada CA a um RF ou RNF, e RNF-03, RNF-04 e RNF-05 não têm CA. Isso é coerente com a observação B-01, que já é candidata a finding.

## 4. Evidência complementar para o CA-04 (não substitui a listagem do Codex)

Consultei a distribuição do Claude Code (`~/.claude/plugins/cache/.../mattpocock-skills/1.3.1`) e comparei `name` e `disable-model-invocation` de cada `SKILL.md`:

- **Bate com a matriz:** as 17 skills da matriz existem, e o tipo de acionamento (usuário ou agente) confere em todas. As 4 bloqueadas (`implement`, `implement-spec`, `wayfinder` e `triage`) já são acionáveis apenas pelo usuário.
- **Divergências:**
  - `wizard` e `grilling` são acionáveis pelo agente (NC-08).
  - Há skills fora da matriz e fora da lista de neutras. Acionáveis pelo agente: `setup-pre-commit`, `git-guardrails-claude-code`, `scaffold-exercises` e `migrate-to-shoehorn`. Do diretório `in-progress/`: `chief-of-staff`, `claude-handoff`, `loop-me`, `setup-ts-deep-modules` e `writing-*`. A integração não define uma regra padrão para skills que não estão mapeadas.

## 5. Burocracia

No geral, o volume é proporcional: não há arquivos fora da estrutura da §10, e nenhum gate é apenas cerimonial. Pontos que valem acompanhar pela H08:

1. **Aprovação humana separada das tasks no G2** (`lifecycle.md:19,192`). É um requisito novo em relação ao original (`AGENTS.original.md:89`). A própria SPEC-000 aprovou spec e tasks juntas (`tasks.md:207`), mas a lifecycle não prevê isso. Sugestão: permitir aprovação conjunta.
2. **A Retrospective "exige aprovação humana"** (`lifecycle.md:23`), mas o documento não diz o que é aprovado.
3. **O G1 exige termos no glossário** (`lifecycle.md:182`) sem a ressalva "quando houver termos novos". Isso força criar o `GLOSSARY.md` mesmo quando ele não seria necessário (contra `lifecycle.md:40`).
4. **A regressão completa roda 3 vezes:** a cada task, no G3 e no G4. Isso foi herdado do original e é aceitável, mas pesa em suítes lentas.

## 6. Riscos

- **AGENTS.md antigo em `<workspace>/` (A.2.8).** Nesta sessão, o Claude Code **carregou esse arquivo** como instrução de projeto, com prioridade declarada. A hipótese "o agente não deve carregá-lo" vale, no máximo, para o Codex, e isso não foi verificado. O conteúdo contradiz o ASE: proíbe `ArgumentCaptor` de forma absoluta, manda o Software Engineer "retornar apenas código" e não tem gates. Nenhuma task trata disso. Se o repositório da POC for criado dentro de `<workspace>/`, o conflito chega ao piloto.
- **Deriva do catálogo.** O plugin se atualiza sozinho, e há skills acionáveis pelo agente que não estão mapeadas e que alteram o repositório (`setup-pre-commit`).
- **Viés de avaliação.** O executor e o revisor são da mesma família de modelo.
- **Afirmação sobre o Codex sem verificação** (`README.md:60`, `adr/0003:29`).

## 7. Caminho para APPROVED

1. **NC-01:** o humano anexa ao `log.md` a listagem de skills do Codex, com data e versão.
2. **NC-02:** o humano aprova ou rejeita o R1, e o histórico da spec é atualizado.
3. **NC-03:** decidir (spec ou ADR) onde o log de métricas vive durante o piloto. Opções: um caminho no consumidor, como o já previsto para os findings, ou transcrição pelo humano no repositório do ASE.
4. **NC-04:** escolher entre resumir no modelo do consumidor as skills obrigatórias por fase ou reescrever o RNF-01 para excluir `integrations/`. A segunda opção é mudança de spec e exige aprovação.
5. **NC-05 a NC-08:** corrigir, ou registrar a justificativa de cada uma no Apêndice A.
6. **Revisão nova**, depois das correções.

## 8. Sugestões opcionais

- Criar um template de `review.md`. As métricas M3 e M5 do piloto dependem dele, e hoje a estrutura do relatório é só implícita.
- Alinhar as janelas de M6 e M1. Hoje M6 pode incluir trabalho anterior à spec APPROVED, enquanto M1 começa nela. Isso distorce o alerta de 30%.
- Na integração, definir uma regra padrão para skills não mapeadas: não usar até existir um finding avaliado.
