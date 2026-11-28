---
status: accepted
---

# Subagentes somente-leitura de skills mapeadas são autorizados

A skill `code-review` é obrigatória e roda os eixos Standards e Spec em subagentes paralelos. O princípio de Human-in-the-Loop exige autorização para subagentes que ampliem escopo ou permissões.

Outras skills mapeadas também abrem subagentes: `research` (agente em background), `grilling` (busca de fatos), `codebase-design` e `improve-codebase-architecture`.

**Decisão:** subagentes abertos por uma skill mapeada, dentro da fase dela, ficam pré-autorizados se forem **somente-leitura**: sem editar arquivos, sem commit, limitados ao material da tarefa. O relatório declara que foram usados. Subagentes que escrevem ou ampliam permissões continuam exigindo autorização.

**Exceção:** o agente de background da `research` pode criar **um único arquivo novo** de pesquisa no local que o projeto já usa para isso (padrão: `docs/research/`). Ele não edita nenhum outro arquivo. O relatório declara o arquivo criado.
