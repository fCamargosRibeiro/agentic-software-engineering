# Piloto 001 — Context-Aware Observability

| Field | Value |
|---|---|
| Status | planned (não iniciado) |
| ASE version | 0.1.0-alpha |
| Consumer | `context-aware-observability` (repositório a criar) |
| Agent | OpenAI Codex |
| Skills | mattpocock-skills (plugin) |
| Profile | java-spring-boot |
| Records | No consumidor: `docs/ase/log.md` e `docs/ase/findings/` (ADR-0008) |

> Nenhum resultado foi coletado. Este documento define **como** o piloto será avaliado.

## 1. Objetivo

Observar se o ASE 0.1.0-alpha, usado como camada de governança sobre as skills, conduz a construção de uma biblioteca nova com:

- menos violações de escopo;
- menos retrabalho;
- menos intervenções corretivas;
- overhead aceitável.

O piloto também deve gerar findings para o 0.2.0.

## 2. Escopo

- **Dentro:** desde a discovery até pelo menos duas features da biblioteca. As sementes de contexto do projeto estão em [`project-rules.md`](project-rules.md).
- **Fora:** o experimento comparativo, outros agentes e outros perfis.

O experimento comparativo, previsto para o 0.3.0, terá três braços:

- **A:** Codex sem metodologia;
- **B:** Codex com o AGENTS.md original ([`baseline-agents.md`](baseline-agents.md));
- **C:** Codex com ASE e skills.

## 3. Hipóteses

São avaliadas, não presumidas. "Achado de revisão" é um item de um relatório `review-NN`. "ASE finding" é um problema da metodologia.

| ID | Hipótese | Sinal |
|---|---|---|
| H01 | SDD reduz implementações fora do escopo | M3 |
| H02 | TDD em seams acordados reduz regressões | Defeitos após o aceite; regressões na suíte |
| H03 | Skills reduzem intervenções corretivas | M2, por fase |
| H04 | C4, package by component e checagem de arquitetura reduzem desvios | Achados de revisão no eixo Standards sobre arquitetura |
| H05 | A revisão independente acha o que o implementador não viu | Achados BLOCKER ou HIGH na 1ª revisão |
| H06 | Specs e tickets versionados melhoram a continuidade entre sessões | Retomadas sem reexplicar contexto (qualitativo) |
| H07 | Gates com evidência reduzem entregas incompletas | Gates reprovados na verificação; `done` revertido |
| H08 | O ASE reduz retrabalho sem burocracia excessiva | M6 / M1 |

## 4. Métricas

São as seis do [`templates/pilot-log.md`](../../templates/pilot-log.md) (M1 a M6). M1 e M6 usam a mesma janela: de `Approved` até `done`. Defeitos após o aceite são registrados como eventos. Tokens, só quando disponíveis.

## 5. Coleta

- **Durante a sessão:** o humano anota cada intervenção corretiva (uma linha).
- **No G4:** o agente preenche M3 e M5 a partir dos relatórios de revisão (`review-01` é a primeira revisão) e M4 a partir dos tickets. O humano confirma M1, M2 e M6.
- **Na retrospectiva:** o resumo da feature e os findings aceitos são transcritos para o repositório do ASE, em `pilots/001-…/results.md`, criado no primeiro registro.

## 6. Critérios de sucesso

O piloto **não** prova superioridade. Ele é considerado útil se:

1. duas ou mais features chegarem a `done` pelos gates;
2. M1 a M6 estiverem completas para cada feature;
3. os findings tiverem evidência e classificação;
4. houver uma retrospectiva com proposta concreta para o 0.2.0 (ou a justificativa de manter tudo).

Sinal de alerta para H08: M6 acima de 30% de M1 de forma persistente.

## 7. Limitações

- n = 1: um projeto, um humano, um agente.
- Efeito de aprendizado do humano ao longo do piloto.
- Viés de autoavaliação: o autor do ASE avalia o ASE.
- Sem grupo de controle até o 0.3.0.
- Skills e modelo mudam com o tempo. Por isso as versões são registradas.
- M1, M2 e M6 dependem de anotação manual.
