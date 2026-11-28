# SPEC-000 — Framework Vision (v2)

## Problem Statement

Quem desenvolve com agentes de IA tem hoje duas opções ruins:

- um `AGENTS.md` grande, que mistura regras universais, de stack e de projeto e não aprende com os próprios erros;
- só skills, que executam bons procedimentos mas não definem aprovações, evidência, arquitetura nem um modo de medir se o processo funciona.

A v1 do ASE tentou resolver isso repetindo os procedimentos das skills. A revisão independente a rejeitou (ver [`review-01.md`](review-01.md)).

## Solution

O ASE vira uma camada fina de governança sobre as skills (ADR-0001):

- um núcleo neutro de stack e de fornecedor, descrito em capacidades;
- integrações que ligam capacidades a skills reais;
- perfis por stack seguindo um contrato comum (backend e front-end);
- arquitetura baseada em Simon Brown;
- nomenclatura de código em inglês;
- pilotos com registros no consumidor.

## User Stories

1. Como dev, quero instalar o ASE num projeto e saber, em cada fase, o que ler e qual skill usar, para não carregar documentos inúteis.
2. Como dev, quero que o ASE aproveite o que as skills já fazem, para não manter dois procedimentos para a mesma coisa.
3. Como dev, quero aprovar a spec, os tickets e os seams antes de qualquer código, para controlar escopo e testes.
4. Como dev, quero que nenhum gate passe sem evidência real, para confiar no `done`.
5. Como dev de outra stack (Node, front-end, .NET…), quero criar um perfil seguindo um contrato, sem mexer no núcleo.
6. Como arquiteto, quero que o código reflita os componentes C4 e que as fronteiras sejam verificadas no build, para fechar o model-code gap.
7. Como autor do ASE, quero registrar findings e métricas dos pilotos sem editar `.ase/`, para evoluir a metodologia com evidência.
8. Como leitor de um artigo, quero ver o raciocínio (ADRs, a revisão rejeitada, a v2), para entender as decisões.

## Implementation Decisions

- ADR-0001 a ADR-0009.
- O núcleo (`core/`) não cita **nomes** de linguagem, framework, ferramenta de build, agente, conjunto de skills ou ferramenta, nem convenções da integração. Conceitos genéricos ("build", "controle de versão") são permitidos.
- Os blocos que o ASE acrescenta aos artefatos das skills ficam num único template (`templates/artifacts.md`).
- O formato de ADR é o da skill `domain-modeling`. O ASE não tem template próprio de ADR.
- Specs e tickets do próprio ASE usam o mesmo tracker local (`.scratch/`).

## Testing Decisions

As verificações são de documentação:

- buscas de termos proibidos no `core/`;
- conferência do catálogo de skills contra o repositório e contra a instalação;
- leitura cruzada entre documentos;
- uma revisão independente em sessão nova.

## Out of Scope

- Código, CLI, plugin próprio, automação dos gates.
- Perfis além de `java-spring-boot`. O contrato e o modelo existem; os perfis novos entram com o primeiro projeto que os use.
- Tradução da documentação para o inglês.
- O experimento comparativo A/B/C.

## Further Notes

A v2 foi iniciada por instrução direta do usuário em 2026-11-28, depois da rejeição da v1, com cinco diretrizes:

1. aproveitar o que as skills executam;
2. preparar o ASE para outras linguagens e para front-end;
3. nomenclatura de código em inglês;
4. trazer mais conceitos de Simon Brown;
5. limpar os arquivos desnecessários.

---

## ASE

| Field | Value |
|---|---|
| ID | SPEC-000 |
| Status | review |
| ASE version | 0.1.0-alpha |
| Skills version | mattpocock-skills 1.3.2 (`bbadaa6`). Instalação no Codex conferida em 2026-11-28; Claude Code pendente |
| Approved | 2026-11-28, usuário: diretrizes 1 a 5, correções da review-02 e "aceito" para ADRs 0003, 0004, 0007, 0008 e premissas A1–A3, A5 |
| Related ADRs | 0001–0009, todos `accepted` |

### User stories

As user stories acima são US-01 a US-08, na ordem.

### Quality attributes

| ID | Cenário testável |
|---|---|
| QA-01 | Numa sessão de implementação, o agente lê no máximo `AGENTS.md`, `core/lifecycle.md` (seções indicadas) e o perfil §2–4, sem abrir `integrations/` |
| QA-02 | Um perfil novo pode ser escrito sem alterar nenhum arquivo de `core/` |
| QA-03 | Nenhum procedimento de skill é reproduzido passo a passo no ASE. Cada capacidade tem só um procedimento alternativo de uma linha |

### Constraints

| ID | Restrição |
|---|---|
| CON-01 | Só Markdown, mais `LICENSE` e arquivos de configuração do repositório (`.gitignore`). Sem código, CLI, Python nem skills copiadas |
| CON-02 | Nenhuma regra do AGENTS.md original é perdida sem justificativa registrada |
| CON-03 | Sem commit, push ou publicação sem autorização |

### Dependencies

- mattpocock-skills 1.3.2 (`bbadaa6`): a integração e as skills obrigatórias (`tdd`, `code-review`).
- ADR-0001 a ADR-0009.
- Para a distribuição: publicação do repositório e criação da tag `v0.1.0-alpha` (ADR-0006).

### Assumptions

| ID | Premissa adotada |
|---|---|
| A1 (confirmada 2026-11-28) | "Nomenclatura em padrão inglês de codificação" = código, testes, arquivos, IDs e status em inglês. A prosa segue em português |
| A2 (confirmada 2026-11-28) | Os registros do piloto ficam no consumidor (ADR-0008). Era a recomendação da pergunta NC-03 |
| A3 (confirmada 2026-11-28) | O implementador não lê `integrations/`: as skills obrigatórias estão no `AGENTS.md` do consumidor. Era a recomendação da pergunta NC-04 |
| A4 | O `AGENTS.md` e o `tasks.md` antigos na pasta-mãe dos repositórios, `<workspace>/` (por exemplo, `~/projetos/`), vão para `<workspace>/_arquivo/`. **Executada** em 2026-11-28 (`AGENTS-legacy.md`, `tasks-rate-limiting.md`) |
| A5 (confirmada 2026-11-28) | Para outras stacks, entregar o contrato e o modelo de perfil, sem perfis não usados |

### Error cases

- Uma skill some ou muda: o procedimento alternativo da capacidade é aplicado e um finding é registrado.
- O ambiente não inicializa o submodule: cópia com `ASE_VERSION` e finding (ADR-0006).

### Risks

| Risco | Prob. | Impacto | Mitigação / aceito |
|---|---|---|---|
| O plugin muda o comportamento de uma skill | Alta | Médio | Versão registrada em cada relatório; verificação de catálogo (`integrations/` §6) |
| `.scratch/` é ignorado no Git por engano | Média | Alto | ADR-0002 e checklist de setup |
| Mesma família de modelo implementando e revisando | Alta | Médio | Revisão por outro modelo quando possível |

### Open questions

| # | Questão | Bloqueante? | Resolução |
|---|---|---|---|
| 1 | O Codex cloud inicializa submodules? | Não | Verificar no baseline do piloto |
| 2 | O catálogo instalado corresponde ao 1.3.2? | Não | Codex: sim, mesmo commit (`integrations/` §7). Claude Code: pendente |

### History

| Data | Mudança | Aprovada por |
|---|---|---|
| 2026-11-28 | v1 aprovada com as decisões D1 a D5 | Usuário |
| 2026-11-28 | v1 REJECTED na revisão independente (3 HIGH, 6 MEDIUM, 3 LOW) | — |
| 2026-11-28 | v2: redesenho como camada sobre as skills (diretrizes 1 a 5) | Usuário, por instrução direta |
| 2026-11-28 | review-02 REJECTED (2 HIGH, 9 MEDIUM, 8 LOW). Correções aplicadas: F-01 a F-19 e riscos | Usuário ("pode aplicar") |
| 2026-11-28 | ADRs 0003, 0004, 0007, 0008 e premissas A1–A3, A5 aceitos | Usuário ("aceito") |
| 2026-11-28 | review-03 (Codex) REJECTED. Correções aplicadas (ticket 04) | Usuário |
