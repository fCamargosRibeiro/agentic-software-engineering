---
status: accepted
---

# Distribuição por git submodule em `.ase/`

O consumidor precisa fixar uma revisão do ASE para que os findings sejam reproduzíveis.

**Decisão:** `git submodule add "$ASE_REPO_URL" .ase`, depois `git -C .ase checkout <tag>` e por fim `git add .ase .gitmodules`. O último passo registra no repositório pai a revisão escolhida. Pré-condição: o ASE estar publicado e a tag existir. Se o ambiente do agente não inicializar submodules, a alternativa é uma cópia com um arquivo `ASE_VERSION`, e o caso é registrado como finding.

**Alternativas consideradas:** subtree, cópia simples, CLI ou plugin próprio. As duas últimas são prematuras antes da validação.

**Consequências:**

- O agente só lê `.ase/` porque o `AGENTS.md` do consumidor aponta para lá.
- `.ase/` é somente leitura.
- Não foi verificado se o Codex cloud inicializa submodules. Confirmar no baseline do piloto.
