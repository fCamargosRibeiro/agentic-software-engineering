# Integração — Matt Pocock Skills

> ASE 0.1.0-alpha. Integração de referência.
> **Verificado contra** `mattpocock/skills` @ `bbadaa6`, plugin **1.3.2**: 27 skills no manifesto e 39 diretórios de skill no repositório. O tipo de acionamento foi conferido pelo campo `disable-model-invocation`.
> **Instalação conferida (Codex, 2026-11-28):** ver §7.

## 1. Instalação e layout

### Instalação (feita pelo humano)

| Agente | Comando |
|---|---|
| Codex | `codex plugin marketplace add mattpocock/skills` e depois `codex plugin add mattpocock-skills@mattpocock` |
| Claude Code | `claude plugin install mattpocock-skills@claude-plugins-official` |

Regras:

- Uma única distribuição por agente. Não copiar skills para `.agents/skills`.
- O agente não instala nem atualiza o plugin.
- O plugin se atualiza sozinho. Por isso, a versão é registrada em cada relatório.

### Setup do repositório

Rodar `/setup-matt-pocock-skills` uma vez por repositório:

| Seção do setup | Resposta ASE | Motivo |
|---|---|---|
| A — Issue tracker | **Local markdown** | ADR-0002 |
| B — Triage labels | Padrão (só aparece se `triage` estiver instalada) | — |
| C — Domain docs | Single-context | Padrão da skill |

A skill mostra o rascunho antes de gravar. Se ela propuser um layout diferente do "Layout concreto" abaixo, ajustar antes de aprovar.

### Arquivo de instruções do agente

O setup grava o bloco `## Agent skills` no `CLAUDE.md`, se ele existir. Senão, no `AGENTS.md`.

O objetivo é ter o `AGENTS.md` como fonte, contendo o bloco do setup e o bloco ASE (`templates/consumer-AGENTS.md`). O Codex lê o `AGENTS.md` nativamente, e o Claude Code passa a lê-lo por import.

| Estado inicial | Procedimento |
|---|---|
| Sem `CLAUDE.md` | Rodar o setup (ele grava no `AGENTS.md`). Depois, se o Claude Code for usado, criar um `CLAUDE.md` contendo só `@AGENTS.md` |
| `CLAUDE.md` já existe | Rodar o setup (ele grava no `CLAUDE.md`). Depois, **com autorização**: mover só o bloco `## Agent skills` do `CLAUDE.md` para o `AGENTS.md` e acrescentar `@AGENTS.md` na primeira linha do `CLAUDE.md`. **Nenhuma outra linha do `CLAUDE.md` é apagada** |
| Só Codex | Rodar o setup. Não criar `CLAUDE.md` |

### Layout concreto

| Nome lógico (`core/`) | Caminho |
|---|---|
| Instruções do agente | `AGENTS.md` (mais `CLAUDE.md` com `@AGENTS.md`) |
| Documento de padrões | `CODING_STANDARDS.md` (lido pela `code-review`; ADR-0004) |
| Glossário | `GLOSSARY.md` |
| ADRs | `docs/adr/NNNN-<slug>.md` |
| Configuração das skills | `docs/agents/*.md` |
| Spec | `.scratch/<NNN>-<slug>/spec.md` |
| Tickets | `.scratch/<NNN>-<slug>/issues/NN-<slug>.md` |
| Relatórios de revisão | `.scratch/<NNN>-<slug>/review-NN.md` (um por ciclo) |

- **`.scratch/` é versionado** (ADR-0002). Não colocar no `.gitignore`.
- O status do ticket é a linha `Status:` com o vocabulário de triagem (`ready-for-agent`, `ready-for-human`…), mais as extensões ASE `in-review` e `done`.
- O ASE é instalado como git submodule em `.ase/` (ADR-0006).

## 2. Capacidade → skill

| Capacidade ASE | Skill | Acionamento | Restrição ASE |
|---|---|---|---|
| Configuração das skills | `setup-matt-pocock-skills` | Usuário, uma vez por repositório | Respostas do §1 |
| Entrevista | `grill-with-docs` (inclui modelagem de domínio) ou `grill-me` | Usuário | Decisões de arquitetura e segurança ficam com o humano |
| Entrevista (primitiva) | `grilling` | Agente | Pergunta em **rodadas numeradas**, cada pergunta com uma recomendação. O ASE aceita isso (`principles.md`, Decisões do humano). Usar na Discovery ou quando outra skill mapeada a chamar. Pode abrir subagentes somente-leitura para levantar fatos |
| Modelagem de domínio | `domain-modeling` | Agente | ADRs criados ficam `proposed` até a aprovação |
| Pesquisa | `research` | Agente | Roda como agente em background. Pode criar **um arquivo novo** de pesquisa (padrão `docs/research/`) e nada mais (ADR-0005). A spec cita esse arquivo |
| Protótipo | `prototype` | Agente, **com autorização** | O passo 6 da skill faz commit numa branch descartável e leva decisões para o código real. No ASE, o **commit exige autorização** e as decisões só chegam ao código pela spec e pelos tickets (`lifecycle.md` §3.1) |
| Síntese de spec | `to-spec` | Usuário | O Spec Architect acrescenta o adendo ASE depois. O label `ready-for-agent` aplicado pela skill **não** autoriza implementar: vale o `Approved:` (G1) |
| Fatiamento em tickets | `to-tickets` | Usuário | ACs com `AC-NN` e bloco de evidência em cada ticket |
| Ciclo test-first | `tdd` | Agente, **obrigatório** | A própria skill chama `codebase-design` quando a interface ou o seam estiverem em questão; o original exigia as duas "quando disponíveis", e a condição mudou para essa. Seams acordados = interfaces de componente. Registrar RED e GREEN no ticket. A `description` da skill ainda fala em "red-green-refactor", mas o corpo tira a refatoração do ciclo. Vale o corpo (ADR-0003) |
| Design de módulos | `codebase-design` | Agente | Vocabulário mapeado para C4 (ADR-0009) |
| Diagnóstico de bugs | `diagnosing-bugs` | Agente | Termina em teste de regressão. Segredos sempre redigidos |
| Revisão em dois eixos | `code-review` | Agente, **obrigatório**, em sessão nova | Subagentes somente-leitura (ADR-0005). O passo 1 da skill compara com `HEAD`. **Com trabalho sem commit**, o Review Agent passa aos eixos o diff da árvore (`git diff <baseline>`) e a lista de arquivos novos (`git ls-files --others --exclude-standard`). O Review Agent acrescenta as checagens obrigatórias, o eixo de evidência e o veredito. A `code-review` chamada dentro de `implement` roda na mesma sessão e **não** cumpre o G4 |
| Corpo de PR | `pr` | Agente, quando pedido | Acrescentar o adendo do PR (`artifacts.md` §4). Não criar o PR sem autorização |
| Retrospectiva | `retro` | Usuário | Sugestões viram `ASE-FINDING`, não edições. Pode chamar `writing-for-agents` |
| Handoff | `handoff` | Usuário | Grava no diretório temporário. Incluir a versão do ASE |
| Análise arquitetural | `improve-codebase-architecture` | Usuário | Relatório HTML no diretório temporário. As propostas viram ADR `proposed` ou spec. Pode chamar `grilling` e `codebase-design` |

O que a integração aproveita das skills sem duplicar:

- **`to-spec` e `to-tickets`:** a estrutura da spec e as fatias verticais com bloqueios.
- **`tdd`:** seams acordados, red → green, anti-padrões e refatoração fora do ciclo.
- **`code-review`:** eixos Standards e Spec separados, o baseline de code smells e a leitura de `CODING_STANDARDS.md`.
- **`domain-modeling`:** os formatos de ADR e de glossário, ambos criados só quando necessários.

## 3. Skills bloqueadas para uso automático

| Skill | Motivo | Uso permitido |
|---|---|---|
| `implement` | Faz commit ao final, e a revisão dela roda na mesma sessão | Só com autorização explícita. O agente para antes do commit |
| `implement-spec` | Branch de integração e subagentes concorrentes | Fora do 0.1.0 |
| `wayfinder` | Altera o tracker em massa | Só com autorização |
| `triage` | Altera o estado dos tickets | Só com autorização |

Todas já são acionáveis só pelo usuário. Mesmo assim, nada de commit, merge, publicação ou mudança de tracker remoto por instrução implícita da skill.

## 4. Skills neutras ou restritas

- **Uso livre pelo humano:** `ask-matt`, `teach`, `to-questionnaire`, `wait-what`.
- **`wizard`** (agente): só quando pedido. O script gerado **não grava valores de segredo em nenhum arquivo**, nem em `.env`: ele só indica ao humano onde informá-los (gerenciador de segredos do CI, variável de ambiente da sessão). Se o projeto exigir um `.env` local, o humano o preenche, e o `.env` precisa estar no `.gitignore`.
- **`writing-for-agents`** (agente): ao editar instruções do agente, o documento de padrões ou o próprio ASE, ou quando chamada pela `retro`. Se faltar, seguir o `AGENTS.md` do repositório.

## 5. Skills nativas do Codex

Encontradas em `~/.codex/skills/.system`:

| Skill | Tratamento ASE |
|---|---|
| `review-agent` | **Complementar** na Review: faz revisão somente-leitura de defeitos (correção, segurança, performance). Alimenta as checagens obrigatórias. Não substitui a `code-review` |
| `skill-installer` | **Bloqueada:** o agente não instala skills |
| `skill-creator` | Só quando o humano pedir |
| `create-statusline`, `imagegen`, `openai-docs` | Neutras, sem efeito nos gates |

## 6. Skills não mapeadas

Qualquer skill fora das §2 a §5 **não é usada** até existir um finding avaliado que a mapeie. Isso inclui as de `misc/` e `in-progress/`: `setup-pre-commit`, `git-guardrails-claude-code`, `migrate-to-shoehorn`, `scaffold-exercises`, `chief-of-staff`, `claude-handoff`, `loop-me`, `setup-ts-deep-modules`, `software-factory` e `writing-*`.

## 7. Verificação do catálogo

Antes do primeiro uso em cada projeto, e sempre que a versão registrada mudar:

1. Listar a instalação de cada agente.
2. Comparar com as §2 a §6.
3. Registrar no log do consumidor a data, a versão e as divergências.

### Registro

| Agente | Data | Fonte | Versão / commit | Resultado |
|---|---|---|---|---|
| Codex | 2026-11-28 | `~/.codex/plugins/cache/mattpocock/mattpocock-skills/1.3.2/.codex-marketplace-install.json` | 1.3.2 / `bbadaa631c37` | Mesmo commit verificado. Conteúdo de `skills/` e `.claude-plugin/` idêntico ao repositório, ignorando CRLF (hash agregado `ceddb1c9…` igual nos dois). Acionamento idêntico nas 39 skills. Os 39 diretórios estão em cache. Se o Codex expõe só as 27 do manifesto não foi verificado; as 12 extras ficam na §6 |
| Codex (nativas) | 2026-11-28 | `~/.codex/skills/.system` | — | 6 skills, tratadas na §5 |
| Claude Code | — | `~/.claude/` não é acessível desta sessão | — | **Pendente.** A review-01 viu 1.3.1 (`49dd158`). Rodar `claude plugin list` e atualizar para 1.3.2 |
