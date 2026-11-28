<!--
Bloco ASE para o AGENTS.md do projeto consumidor.
Cole abaixo do bloco "## Agent skills" gerado pelo setup das skills.
Claude Code: veja `.ase/integrations/<conjunto>.md` §1, "Arquivo de instruções do agente".
Mantenha este arquivo curto: só regras de toda sessão e ponteiros. Todos os caminhos `.ase/…` são relativos à raiz do projeto.
-->

## ASE

Este projeto segue o Agentic Software Engineering **<versão>**, em `.ase/` (git submodule, somente leitura).

- **Skills:** `.ase/integrations/<conjunto>.md`
- **Idioma da prosa:** <ex.: português>. Código, testes e identificadores em inglês.

### Perfis

| Caminho / container | Perfil |
|---|---|
| `<ex.: backend/ ou raiz>` | `.ase/profiles/<perfil>/profile.md` |

### Sempre

- Sem spec com `Approved:` (G1) **e** fatiamento aprovado (G2), não há implementação. O label `ready-for-agent` não basta.
- Sem autorização explícita, nada de:
  - commit, push, **merge**, PR, publicação, mudança de tracker remoto;
  - **mudança destrutiva**.
- Gate só passa com evidência: comando e saída, arquivo ou aprovação.
- Conflito entre spec, ADR e código: parar e apresentar.
- Nunca gravar segredos em arquivos.
- Não editar `.ase/`. Problemas da metodologia vão para `docs/ase/findings/`.

### Skills por fase

| Fase | Skill | Quem aciona | Ler |
|---|---|---|---|
| Setup | `/setup-matt-pocock-skills` | Usuário, uma vez | `.ase/integrations/<conjunto>.md` §1 |
| Discovery | `/grill-with-docs` | Usuário | `.ase/core/lifecycle.md` §1–2, `.ase/core/architecture.md` §1–2 |
| Specification | `/to-spec` + adendo | Usuário | `.ase/templates/artifacts.md` §1, `.ase/core/lifecycle.md` §5 (G1) |
| Planning | `/to-tickets` + evidência | Usuário | `.ase/templates/artifacts.md` §2, `.ase/core/lifecycle.md` §5 (G2) |
| Implementation | `tdd` (**obrigatória**), com seams acordados antes do 1º teste; ela chama `codebase-design` quando o design estiver em questão | Agente | `.ase/core/lifecycle.md` §3.2, §4 e §5, perfil §2–4 |
| Review | `code-review` (**obrigatória**), em sessão nova | Agente | `.ase/core/lifecycle.md` §3.3 e §5, `.ase/templates/artifacts.md` §3, `CODING_STANDARDS.md` (raiz do projeto) |
| Delivery | `pr` + adendo, quando pedido | Agente | `.ase/templates/artifacts.md` §4, `.ase/core/lifecycle.md` §5 (G4) |
| Retrospective | `/retro` | Usuário | `.ase/templates/finding.md`, `.ase/templates/pilot-log.md` |

### Quando uma skill não for usada

- **Skill de acionamento do usuário:** o agente recomenda e aguarda.
- **Usuário dispensou ou tarefa simples:** o agente aplica o procedimento alternativo (`.ase/core/lifecycle.md` §2).
- **Skill ausente ou com comportamento diferente do mapeado:** o agente informa, aplica o procedimento alternativo sem pular gates e registra um finding em `docs/ase/findings/`.

## Project

<!-- Uma frase de objetivo e ponteiros: GLOSSARY.md, docs/architecture/. Regras de código vão para CODING_STANDARDS.md, não aqui. -->
