# Coding Standards

<!--
Modelo do ASE. Este arquivo é lido pela revisão (eixo Standards), não na implementação (ADR-0004).
O padrão documentado aqui vence o baseline de code smells da revisão. Prefira regras verificáveis.
-->

## Stack profiles

| Caminho / container | Perfil | Seções normativas |
|---|---|---|
| `<ex.: backend/>` | `.ase/profiles/<perfil>/profile.md` | §5 Standards (inclui as regras que ela referencia) |

## Architecture

- Componentes e fronteiras: `docs/architecture/` (diagrama C4 Component). A estrutura do código deve corresponder ao diagrama (`.ase/core/architecture.md` §4).
- <Regras do projeto, ex.: "o core não depende de adaptadores">

## Project rules

<!-- Guardrails de domínio, segurança e observabilidade que valem para todas as features. Requisitos de uma feature específica ficam na spec. -->

## Complementary standards

<!-- Se este arquivo passar de ~1.000 linhas, mover detalhes para docs/standards/ e deixar aqui só ponteiros. -->

## Exceptions

| Regra | Exceção | Justificativa / ADR |
|---|---|---|
