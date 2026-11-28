# Princípios

> ASE 0.1.0-alpha · núcleo universal, independente de linguagem, framework, agente e conjunto de skills.

O ASE é uma **camada de governança sobre as skills** do agente (ADR-0001):

- **As skills executam os procedimentos.** No núcleo, elas aparecem como **capacidades** (`lifecycle.md` §2). Cada integração em `integrations/` liga uma capacidade a uma skill concreta.
- **O ASE define o resto:** autoridade, aprovações, evidências, gates, arquitetura e aprendizado.

Quando uma skill já faz algo, o ASE não repete o passo a passo. Ele registra apenas o que acrescenta ou restringe.

## Autoridade

1. Instruções de sistema, desenvolvedor e usuário.
2. Arquivo de instruções do agente e documento de padrões do projeto.
3. ASE `core/`.
4. Perfil tecnológico.
5. Skills.

Regras que decorrem da ordem:

- Specs aprovadas definem o comportamento. Código e testes demonstram a conformidade.
- Skills são procedimentos auxiliares: não alteram requisitos, permissões, segurança nem gates.
- Em conflito entre spec, ADR e código, **parar e apresentar a divergência**. Nunca alterar uma spec para justificar código existente.

## Pilares

| # | Pilar | Regra essencial | Executado por |
|---|---|---|---|
| 01 | Spec-Driven Development | Nenhum comportamento muda sem spec com aprovação humana registrada | Síntese de spec e fatiamento em tickets, mais G1 e G2 |
| 02 | Test-Driven Development | Red antes de green, em seams acordados. Nunca enfraquecer testes | Ciclo test-first |
| 03 | Architecture-Driven Design | O código reflete a arquitetura (C4, package by component, ADRs) | `architecture.md`, design de módulos, modelagem de domínio |
| 04 | Agent Skills Orchestration | Cada skill só na sua fase. Skill do usuário é recomendada, nunca simulada | `integrations/` |
| 05 | Human-in-the-Loop | O humano aprova spec, tickets, seams, mudanças incompatíveis e o aceite | Gates |
| 06 | Evidence-Based Engineering | Gate só passa com evidência reproduzível. Nunca afirmar execução sem prova | Gates e revisão em dois eixos |
| 07 | Continuous Improvement | Falhas da metodologia viram findings. `.ase/` é somente leitura no consumidor | Retrospectiva e `templates/finding.md` |

## Regras transversais

### Autorização

Exigem autorização explícita do humano:

- commit, push, **merge**, criação de PR, publicação, mudança em tracker remoto;
- **qualquer mudança destrutiva**, como apagar arquivos, reescrever histórico ou descartar alterações.

### Aprovação

- Mudança substantiva em spec ou ticket já aprovado exige nova aprovação. Status e evidências podem ser atualizados sem ela.
- Não avançar silenciosamente entre features ou fases.

### Decisões do humano

- Arquitetura, segurança, compatibilidade e dependências novas são decisões do humano.
- O agente apresenta as questões com alternativas, recomendação e trade-offs, uma por vez ou em rodadas numeradas.
- Não inventar requisitos. Diante de uma lacuna, suspender a parte afetada e voltar à especificação.

### Escopo

- Implementar só o aprovado.
- Nada de features ocultas, overengineering, duplicação ou abstração especulativa.

### Contratos

- Preservar a compatibilidade.
- Mudança incompatível exige aprovação, ADR e documentação.

### Trabalho do usuário

- Verificar o estado do controle de versão antes de começar.
- Preservar alterações existentes. Nunca reverter trabalho alheio.

### Documentos

- Ler só o necessário para a fase.
- No bootstrap de um projeto, propor os documentos necessários e criá-los só depois da autorização.
- Não criar documentos ou abstrações redundantes só para preencher um modelo.

### Skills

- Não presumir que uma skill rodou só porque foi citada. Informar quais rodaram.
- Quando o usuário optar por não acionar uma skill, ou a tarefa for simples demais para ela, aplicar o procedimento alternativo da capacidade, sem pular gates.

### Subagentes

- Subagentes **somente-leitura** abertos por uma skill mapeada, dentro da fase dela, são permitidos e devem ser declarados no relatório.
- Subagentes que escrevem arquivos ou ampliam escopo ou permissões exigem autorização (ADR-0005).

### Segredos

- Nunca gravar segredos em arquivos, logs ou relatórios.
- Valores sensíveis vêm do ambiente ou são fornecidos pelo humano.

### Medições e versões

- Não anunciar ganhos ou overhead sem medição reproduzível.
- Guardar cada medição junto ao comando que a gera.
- Relatórios registram a versão do ASE e a das skills.
