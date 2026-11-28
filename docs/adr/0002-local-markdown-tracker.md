---
status: accepted
---

# Specs e tickets no tracker local das skills (`.scratch/`), versionado

O setup das skills oferece um tracker local em Markdown: a spec em `.scratch/<feature>/spec.md` e um arquivo por ticket em `issues/NN-<slug>.md`. A revisão em dois eixos já procura specs em `.scratch/`.

**Decisão:** usar esse tracker em vez de uma pasta própria do ASE (`specs/`) ou de um tracker remoto. `.scratch/` é versionado, apesar do nome, porque é a fonte de verdade.

**Alternativas consideradas:**

- `specs/` próprio do ASE: exigiria sobrescrever a configuração das skills.
- GitHub Issues: tira specs e tickets do diff e cria dependência de serviço.

**Consequências:**

- Zero configuração extra além de escolher "Local markdown" no setup.
- Nunca colocar `.scratch/` no `.gitignore`.
