# 01: Núcleo neutro como camada sobre as skills

**What to build:** `core/` com princípios, ciclo de vida por capacidades, arquitetura (Simon Brown) e convenções, sem reproduzir procedimentos de skills.

**Blocked by:** None (can start immediately)

**Status:** in-review

- [x] AC-01: `core/` não cita linguagem, framework, build, agente, ferramenta, nome de skill nem convenção da integração (tracker, labels, nomes de arquivo das skills).
- [x] AC-02: Cada capacidade tem só um procedimento alternativo de uma linha (QA-03).
- [x] AC-03: `architecture.md` cobre drivers, risk-storming, C4 (4 níveis e 3 suplementares), package by component, architecturally-evident coding e o mapeamento de vocabulário.
- [x] AC-04: Os gates G1 a G4 têm evidência tipada. O G1 inclui consistência interna. O G2 permite aprovação junto com o G1. O glossário só é exigido "se houver" termos novos.

## Evidence

- Covers: US-01, US-02, US-03, US-04, US-06 · AC-01 a AC-04
- AC-01 (reexecutado depois da review-02, com a busca ampliada): `grep -rnoiE "java|spring|gradle|junit|mockito|\bmdc\b|codex|claude|lombok|slf4j|typescript|react|npm|structurizr|plantuml|mermaid|matt|pocock|grill|to-spec|to-tickets|code-review|\btdd\b|\.scratch|ready-for|triage|AGENTS\.md|CODING_STANDARDS|GLOSSARY\.md|\bgit\b|submodule|setup das skills" core/` → **0 ocorrências**. O layout concreto foi para `integrations/` §1.
- AC-02: `core/lifecycle.md` §2 → 16 capacidades, cada uma com um procedimento alternativo de uma linha. Inclui configuração das skills, revisão de defeitos e análise arquitetural (F-12).
- AC-03, AC-04: inspeção de `core/architecture.md` §1–6 e `core/lifecycle.md` §5. O G1 não exige mais ACs; exige user stories e QAs (F-07).
