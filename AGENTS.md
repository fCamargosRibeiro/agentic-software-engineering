# AGENTS.md — desenvolvimento do ASE

Este repositório **é** o Agentic Software Engineering. Ele contém só a metodologia, sem código de aplicação.

## Regras

- O ASE evolui pelo próprio ASE:
  1. finding ou necessidade registrada;
  2. spec em `.scratch/<NNN>-<slug>/` com `Approved:`;
  3. tickets;
  4. revisão em sessão nova;
  5. `CHANGELOG.md`.
- `core/` é neutro: não citar nomes de linguagem, framework, ferramenta de build, agente, conjunto de skills nem ferramenta (o conceito de "build" pode aparecer). Essas coisas vão para `profiles/` e `integrations/`.
- Não reproduzir procedimentos de skills. O ASE só acrescenta ou restringe (ADR-0001).
- Ao mudar uma regra, manter coerentes `core/`, `templates/`, `templates/consumer-AGENTS.md` e a integração.
- Usar os termos do `GLOSSARY.md`. ADRs no formato curto, só para decisões difíceis de reverter, surpreendentes e com trade-off real.
- Prosa em português. Nomes de arquivo, IDs e status em inglês (ADR-0007).
- Proibido:
  - código, CLI, plugin próprio ou Python;
  - copiar skills;
  - inventar resultados de piloto;
  - afirmar validação;
  - commit, push, merge, tag, publicação ou mudança destrutiva sem autorização.

## Mapa

| Caminho | Conteúdo |
|---|---|
| `core/` | Princípios, ciclo de vida, arquitetura, convenções |
| `profiles/` | Contrato de perfil e perfis por stack |
| `integrations/` | Conjuntos de skills |
| `templates/` | Blocos para os artefatos e arquivos do consumidor |
| `pilots/` | Planos de piloto e resultados transcritos |
| `docs/adr/` | Decisões do ASE |
| `.scratch/` | Specs e tickets do próprio ASE |
