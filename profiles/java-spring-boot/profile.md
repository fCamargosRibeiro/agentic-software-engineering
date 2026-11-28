# Perfil — Java / Spring Boot

> ASE 0.1.0-alpha. Complementa `core/` e não o repete.
> Origem: §2, §5 e §7 do AGENTS.md original (`pilots/001-context-aware-observability/baseline-agents.md`), com a nomenclatura em inglês (ADR-0007).

## 1. Stack

- Java 25+, Spring Boot, Gradle Kotlin DSL e Gradle Wrapper.
- JUnit 5. Mockito quando necessário. Lombok só com benefício concreto. SLF4J para logging.
- Integrações opcionais (Micrometer Context Propagation, Tracing…) somente quando previstas em spec.
- Validar a compatibilidade de versões antes de adotar. Não introduzir dependências sem justificativa.
- Não introduzir Python como dependência do projeto.

## 2. Components

### 2.1 Mapping

Um componente C4 corresponde a um pacote Java. O nome do pacote é o nome do componente no diagrama.

### 2.2 Encapsulation

- Apenas o subpacote `api` é público. É o contrato do componente.
- Internos ficam package-private.
- Classes que o Spring exige públicas ficam públicas só quando necessário, sem virarem API suportada.
- É proibido acessar a implementação interna de outro componente.
- Quando o JPMS não for usado, a checagem de arquitetura (§2.4) garante as fronteiras.

### 2.3 Illustrative structure

Não obrigatória:

```text
<component>/
  api/
    <Feature>Component.java      // interface do componente = seam de teste
    <Feature>Request.java
    <Feature>Response.java
  <Feature>ComponentImpl.java    // package-private
  <Feature>Service.java          // package-private
```

Repository, Consumer, PropertiesLoader e AppExceptionCode são opcionais, conforme a necessidade real. Para parâmetros novos, preferir opcional com fallback para o fluxo legado. O sufixo `Component` na interface pública é a marca do architecturally-evident coding style.

### 2.4 Architecture check

Testes com ArchUnit (suíte unitária), quando a feature criar ou alterar fronteiras:

- nenhum tipo fora de `<component>.api` é acessado de outro componente;
- sem ciclos entre componentes;
- o core da biblioteca não depende de adaptadores, quando o projeto declarar essa regra.

## 3. Tests

### 3.1 Suites

| Suíte | Diretório | Escopo |
|---|---|---|
| Unit | `src/test/` | Rápidos, sem Spring. Comportamento pelo contrato público do componente. Classes isoladas quando algoritmos ou políticas justificarem |
| Integration | `src/test-integration/` | Endpoints, clientes HTTP, infraestrutura. Preferir slices (`@WebMvcTest`, `@RestClientTest`…) a `@SpringBootTest` |
| Component | `src/test-component/` | Fluxos completos, efeitos colaterais, isolamento, integrações reais ou simuladas na fronteira. `ComponentTestBase` quando existir |
| Shared | `src/test-commons/` | Providers e fixtures. Objetos com 3 ou mais atributos relevantes são avaliados para virar provider, sem regra mecânica |

A suíte **Component** testa componentes C4 da biblioteca pela interface pública (`<Feature>Component`). Não tem relação com componentes de UI.

Configurar source sets quando necessário e conectá-los a `check`. Não presumir nomes de tasks existentes.

### 3.2 Naming

- Estrutura Given/When/Then no corpo do teste.
- Nome do método: `given<Context>_when<Action>_then<Outcome>`, por exemplo `givenPreviousMdcContext_whenScopeCloses_thenRestoresPreviousValues`.
- Termos do `GLOSSARY.md`.
- Classes de teste: `<Subject>Test`, `<Subject>IntegrationTest`, `<Subject>ComponentTest`.

### 3.3 Mocks and anti-patterns

- `@ExtendWith(MockitoExtension.class)` quando houver mocks. Mockito só nas fronteiras.
- Preferir asserts de valor e de comportamento, e `assertThrows` quando adequado.
- Evitar `ArgumentCaptor`, salvo justificativa.
- Proibidos: `lenient()`, stubs não usados, estado mutável compartilhado, `assertNotNull` como única evidência.
- Cobrir, quando aplicável: happy path, erros, fallback, fluxo legado e fluxo novo, dependências críticas.
- Concorrência: testes determinísticos com latches ou barriers e timeouts, sem `Thread.sleep` arbitrário.

## 4. Evidence commands

| Uso | Linux / macOS | Windows (PowerShell) |
|---|---|---|
| Baseline (G2), regressão (G3, G4) | `./gradlew check` | `.\gradlew.bat check` |
| RED / GREEN de um teste | `./gradlew test --tests '<Class>.<method>'` (ou a task da suíte) | `.\gradlew.bat test --tests "<Class>.<method>"` |

No `cmd.exe`, `gradlew.bat` funciona sem o `.\`.

Registrar o comando exato e o resumo: testes executados, falhas e o motivo da falha no RED.

## 5. Standards

Entram no `CODING_STANDARDS.md` do consumidor:

- §2.2 (encapsulamento), §3.2 (nomenclatura) e §3.3 (mocks e anti-padrões).
- Sem abstração prematura nem módulo Gradle criado por antecipação.
- Exceções com mensagem sem dados sensíveis. Sem exceções silenciosas.
- Logs sem duplicação e sem conteúdo sensível.

## 6. Diagrams

Opções: Structurizr DSL (com extração de componentes a partir do código), C4-PlantUML ou Mermaid C4. A escolha é feita por ADR no projeto.
