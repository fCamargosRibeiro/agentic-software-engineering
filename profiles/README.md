# Perfis tecnológicos

Um perfil traduz o núcleo do ASE para uma stack. Ele **não** repete o `core/`. Diz apenas como cada conceito se materializa naquela tecnologia.

## Perfis disponíveis

| Perfil | Tipo | Status |
|---|---|---|
| [`java-spring-boot`](java-spring-boot/profile.md) | Backend / biblioteca | Planejado para o piloto 001 (ainda não usado) |

Novos perfis (por exemplo `typescript-node`, `typescript-react`, `python`, `dotnet`) entram quando houver um projeto para usá-los, seguindo o modelo abaixo.

## Vários perfis num consumidor

Um repositório pode ter várias stacks (por exemplo backend e front-end):

- As instruções do agente e o documento de padrões listam **um perfil por caminho ou container**.
- Cada ticket indica o perfil, ou os perfis, que ele afeta.
- No G2, no G3 e no G4, os comandos de evidência rodam para **cada perfil afetado**.

## Contrato de um perfil

Todo perfil tem estas seções, nesta ordem, para que o consumidor possa apontar para seções numeradas:

| § | Seção | Conteúdo obrigatório | Lido por |
|---|---|---|---|
| 1 | Stack | Linguagem, framework, build, testes; política de versões e de dependências | Todos |
| 2 | Components | Como um componente C4 vira código; como o encapsulamento é garantido (linguagem primeiro, ferramenta depois); estrutura ilustrativa; checagem de arquitetura no build | Implementation, Review |
| 3 | Tests | Suítes e onde ficam; seams preferidos; padrão de nome de teste em inglês; mocks; anti-padrões da stack | Implementation, Review |
| 4 | Evidence commands | Comandos de baseline, de teste único e de suíte completa, e o que registrar da saída | Implementation, gates |
| 5 | Standards | Regras de código da stack que entram no documento de padrões, incluindo quais regras das §2 e §3 são normativas | Review |
| 6 | Diagrams | Opções de diagrams-as-code e de extração do modelo a partir do código (opcional) | Spec Architect |

**Nomes de suíte sem ambiguidade.** A suíte que testa um componente C4 pela interface dele não pode ter um nome que se confunda com "componente de UI". O perfil define o nome de cada suíte e o que ela cobre.

## Notas para perfis de front-end

- **Container:** em C4, uma SPA ou uma app móvel é um container. Os componentes C4 são áreas de funcionalidade dentro dela, como `checkout` ou `catalog`.
- **Componente visual ≠ componente C4:** um componente de UI (React, Vue…) **não** é um componente C4. O perfil diz como nomear cada um.
- **Encapsulamento:** costuma vir de regras de import (um único ponto de entrada público por pasta) checadas por lint.
- **Seams:** comportamento observável pelo usuário. Testar pelo papel e pelo texto acessível, não por detalhes do DOM.
- **Suítes típicas na §3 e na §4:**
  - unit;
  - integração da área de funcionalidade;
  - end-to-end;
  - regressão visual, se adotada;
  - acessibilidade.

  Para cada uma: onde fica, quando roda e qual comando gera evidência.

## Modelo

```markdown
# Perfil — <stack>

> ASE <versão>. Complementa `core/`. Não o repete.

## 1. Stack
## 2. Components
### 2.1 Mapping
### 2.2 Encapsulation
### 2.3 Illustrative structure
### 2.4 Architecture check
## 3. Tests
### 3.1 Suites
### 3.2 Naming
### 3.3 Mocks and anti-patterns
## 4. Evidence commands
## 5. Standards
## 6. Diagrams
```
