# Agentic Software Engineering (ASE)

> A specification-driven software engineering framework for AI coding agents, combining SDD, TDD, architectural governance, specialized agent skills, human oversight, and continuous improvement.

> [!WARNING]
> **Projeto descontinuado.** Comecei o ASE como experimento pessoal e não o concluí: decidi seguir outro caminho. O repositório fica público como registro do raciocínio (specs, ADRs e revisões), sem manutenção e sem previsão de continuidade.

**Status: 0.1.0-alpha, incompleto e não validado.** Nenhum piloto foi executado, a versão nunca foi publicada como tag e as instruções de uso abaixo descrevem o que estava planejado.

## O que ficou pronto e o que não ficou

- **Escrito (rascunho):** núcleo em `core/`, contrato de perfil, perfil Java / Spring Boot, integração com as skills de Matt Pocock, templates e ADRs 0001–0009.
- **Não concluído:** aprovação final da SPEC-000 (a última revisão, [`review-03`](.scratch/000-framework-vision/review-03.md), terminou `REJECTED` e a nova revisão não foi feita), execução do piloto 001, validação em uso real, publicação da tag `v0.1.0-alpha` e conferência do catálogo de skills no Claude Code.

Fique à vontade para reaproveitar ideias sob a licença Apache 2.0, sabendo que nada aqui foi testado na prática.

## O problema

Skills de agentes (como as de [Matt Pocock](https://github.com/mattpocock/skills)) já executam bons procedimentos: entrevista, spec, tickets em fatias verticais, TDD e revisão em dois eixos. O que elas não definem:

- **quem aprova o quê** antes do código;
- **o que conta como evidência** de que algo está pronto;
- **como a arquitetura aparece no código** e é verificada;
- **como a stack e o projeto** entram sem inflar o `AGENTS.md`;
- **como medir** se o processo funciona e evoluí-lo.

O ASE é uma **camada fina de governança sobre as skills**. Ele não repete o que elas fazem. Só acrescenta aprovações, gates com evidência, arquitetura (Simon Brown) e um ciclo de melhoria baseado em pilotos.

## Como funciona

```text
Setup → Discovery → Specification ─G1→ Planning ─G2→ Implementation ─G3→ Review ⟲ ─G4→ Delivery → Retrospective
```

| Camada | Onde | O quê |
|---|---|---|
| Núcleo | [`core/`](core/) | [Princípios](core/principles.md), [ciclo de vida](core/lifecycle.md), [arquitetura](core/architecture.md), [convenções](core/conventions.md). Neutro de stack e de fornecedor |
| Integração | [`integrations/`](integrations/) | Capacidade → skill, acionamento, restrições, versão verificada |
| Perfil | [`profiles/`](profiles/) | Como os conceitos viram código numa stack ([contrato](profiles/README.md)) |
| Projeto | `AGENTS.md` e `CODING_STANDARDS.md` do consumidor | Regras de toda sessão e padrões cobrados na revisão |

**Arquitetura:**

- drivers arquiteturais e *just enough up front design*;
- risk-storming;
- C4 (4 níveis e 3 diagramas suplementares);
- package by component com encapsulamento real;
- architecturally-evident coding style para fechar o model-code gap;
- seams de teste nas interfaces dos componentes.

## Como usar num projeto

1. Instale as skills no seu agente (Codex ou Claude Code) e rode `/setup-matt-pocock-skills`, escolhendo **Local markdown** ([detalhes](integrations/matt-pocock-skills.md#1-instalação-e-layout)).
2. Adicione o ASE fixando uma versão:

   ```bash
   # Pré-condição: o ASE publicado num repositório Git com a tag escolhida.
   ASE_REPO_URL="https://github.com/OWNER/agentic-software-engineering.git"   # troque OWNER
   git submodule add "$ASE_REPO_URL" .ase
   git -C .ase checkout v0.1.0-alpha
   git add .ase .gitmodules   # registra no projeto a revisão escolhida
   ```

   **Status atual:** a tag nunca foi criada, porque o projeto foi descontinuado antes da publicação. Para experimentar, use um commit específico em vez da tag.

3. Cole o bloco de [`templates/consumer-AGENTS.md`](templates/consumer-AGENTS.md) no `AGENTS.md`, abaixo do bloco gerado pelo setup. No Claude Code, crie depois um `CLAUDE.md` contendo apenas `@AGENTS.md`.
4. Crie o `CODING_STANDARDS.md` a partir do [modelo](templates/CODING_STANDARDS.md).
5. Comece pela Discovery da primeira feature com `/grill-with-docs`.

O Codex lê o `AGENTS.md` e o Claude Code lê o `CLAUDE.md`, que importa o `AGENTS.md`. Nenhum dos dois lê `.ase/` sozinho. Por isso o bloco ASE aponta o que ler em cada fase. Se o ambiente não inicializar submodules, copie `.ase/` e registre a versão num arquivo `ASE_VERSION`.

## Outras stacks

O núcleo não depende de stack, e um projeto pode combinar vários perfis (backend e front-end, por exemplo). Para Node, front-end, .NET etc., crie `profiles/<stack>/profile.md` seguindo o [contrato de perfil](profiles/README.md). O contrato traz notas específicas para front-end. Hoje existe apenas o perfil [`java-spring-boot`](profiles/java-spring-boot/profile.md).

## Validação

O piloto 001 ([plano](pilots/001-context-aware-observability/pilot.md)) define hipóteses, métricas e limitações. Os registros ficam no projeto consumidor e os resultados são transcritos aqui depois de observados. O raciocínio do projeto está em [`docs/adr/`](docs/adr/) e em [`.scratch/000-framework-vision/`](.scratch/000-framework-vision/), incluindo a revisão que rejeitou a v1.

## Contribuindo

O projeto não está aceitando contribuições, porque foi descontinuado. O fluxo planejado, mantido aqui como referência, era:

1. Abrir um finding ([modelo](templates/finding.md)) com evidência.
2. Escrever uma spec em `.scratch/` descrevendo a mudança.
3. Depois da aprovação: tickets, revisão em sessão nova e uma entrada no [`CHANGELOG.md`](CHANGELOG.md).

## Limitações

- Um perfil (Java / Spring Boot) e um conjunto de skills. Codex e Claude Code documentados.
- Catálogo conferido na instalação do Codex (1.3.2). No Claude Code, ainda pendente.
- Gates verificados por pessoas e agentes, sem automação.
- Documentação em português.
- Não validado em uso real.
- Descontinuado: sem manutenção, correções ou atualizações de compatibilidade com novas versões das skills.

## Licença

[Apache 2.0](LICENSE).
