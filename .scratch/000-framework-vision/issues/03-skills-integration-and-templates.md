# 03: Integração verificada e templates de artefato

**What to build:** a integração mattpocock-skills por capacidade, com o acionamento verificado, e os templates que o ASE acrescenta aos artefatos das skills.

**Blocked by:** 01

**Status:** in-review

- [x] AC-08: Cada uma das 27 skills do plugin 1.3.2 está mapeada, bloqueada, neutra ou coberta pela regra de skills não mapeadas.
- [x] AC-09: Catálogo do plugin instalado no Codex conferido e registrado (Claude Code: pendente, fora do escopo do piloto, que usa o Codex).
- [x] AC-10: `templates/artifacts.md` tem o adendo da spec, o bloco de evidência do ticket e o relatório de revisão.
- [x] AC-11: O bloco do `AGENTS.md` do consumidor lista as skills obrigatórias e o que ler por fase, e cobre todas as fases (QA-01).

## Evidence

- Covers: US-01, US-02, US-03 · AC-08 a AC-11
- AC-08: `git clone https://github.com/mattpocock/skills` → `bbadaa6`. `.claude-plugin/plugin.json` → versão 1.3.2 com 27 skills. `grep disable-model-invocation` por skill → o acionamento confere com a matriz. `misc/` e `in-progress/` não fazem parte do plugin.
- AC-09:
  - `cat ~/.codex/plugins/cache/mattpocock/mattpocock-skills/1.3.2/.codex-marketplace-install.json` → `"revision": "bbadaa631c37af594e5a05c9cefacd9956136b18"`.
  - Hash agregado de `skills/` e `.claude-plugin/` sem CR → `ceddb1c9e753…` no Codex e no clone verificado.
  - Acionamento por skill → hash `6481bb97c1a8…` igual nos dois.
  - Registro em `integrations/` §7.
- AC-11: `wc -c templates/consumer-AGENTS.md` → **2.457 bytes** (reexecutado depois das correções; antes 1.822). O arquivo agora lista as skills de todas as fases, os perfis e a regra de merge e mudança destrutiva.
