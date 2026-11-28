# AGENTS.md

## 1. Filosofia e autoridade

Este repositório adota Spec-Driven Development (SDD), Test-Driven Development (TDD) e Package-by-Component. Specs aprovadas definem o comportamento esperado; código e testes devem demonstrar sua conformidade. Não alterar comportamento sem spec válida e aprovação humana. Instruções de sistema, desenvolvedor e usuário prevalecem sobre este arquivo. Skills são procedimentos auxiliares: não alteram requisitos, permissões ou gates. Em conflito entre spec, ADR e implementação, interromper o trabalho e apresentar a divergência. Não modificar specs para justificar código existente.

## 2. Stack e idioma

- Java 25+, Spring Boot, Gradle Kotlin DSL e Gradle Wrapper.
- JUnit 5, Mockito quando necessário, Lombok quando trouxer benefício concreto.
- SLF4J e integração opcional com Micrometer Context Propagation e Tracing conforme spec.
- Validar compatibilidade das versões antes da adoção; não introduzir dependências sem justificativa.
- Código e contratos públicos em inglês; specs, ADRs, arquitetura, instruções e relatórios em português. Preservar nomenclatura de testes em português.
- Não introduzir Python como dependência do projeto.

## 3. Plugin de engenharia

Referência: https://github.com/mattpocock/skills

Instalação pelo usuário, quando necessária:

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

Não copiar as skills para `.agents/skills` nem instalar uma segunda distribuição. O plugin pode atualizar na inicialização. Verificar catálogo e instruções efetivamente disponíveis antes do uso e registrar versão quando acessível. Não instalar ou atualizar por conta própria. Não presumir que uma skill foi executada apenas porque seu nome foi citado.

Executar a configuração inicial `setup-matt-pocock-skills` mediante acionamento do usuário, preferindo tracker local, specs e tasks versionadas, GLOSSARY.md e docs/architecture/adr/. Se o setup exigir outro layout, apresentar a proposta antes de alterar arquivos.

### Matriz de orquestração

| Fase | Skill | Acionamento |
|---|---|---|
| Setup | setup-matt-pocock-skills | Usuário, uma vez por repo |
| Discovery | grill-with-docs | Usuário |
| Pesquisa | research | Agente, quando necessário |
| Domínio | domain-modeling | Agente, quando necessário |
| Especificação | to-spec | Usuário |
| Planejamento | to-tickets | Usuário |
| Design | codebase-design | Agente |
| Implementação | tdd | Agente, obrigatório quando disponível |
| Diagnóstico | diagnosing-bugs | Agente, bugs complexos |
| Revisão | code-review | Agente, obrigatório quando disponível |
| Evolução arquitetural | improve-codebase-architecture | Usuário |
| PR | pr | Agente, quando solicitado |
| Retrospectiva | retro | Usuário |
| Continuidade | handoff | Usuário |

Skills acionáveis somente pelo usuário devem ser recomendadas na etapa correspondente, aguardando seu acionamento; não simular invocação. Para tarefas simples ou quando o usuário optar por não acioná-las, aplicar o procedimento equivalente deste arquivo. Se uma skill faltar ou mudar, informar e aplicar o fallback local, sem ignorar gates. Skills acionáveis pelo agente devem ser utilizadas apenas na fase pertinente; informar quais foram realmente usadas. Não executar `implement`, `implement-spec`, `wayfinder` ou `triage` automaticamente. Quando autorizadas, limitar ao escopo aprovado; nunca permitir commit, publicação ou mudança de tracker por instrução implícita da skill. Não iniciar subagentes sem autorização quando isso ampliar escopo ou permissões.

## 4. Organização e contexto

Consultar apenas documentos relevantes, quando existentes:

- `GLOSSARY.md`: linguagem ubíqua.
- `specs/<feature>/spec.md` e `tasks.md`: comportamento e plano.
- `docs/architecture/architecture.md`, `c4/`, `adr/`: arquitetura e decisões.
- `docs/standards/`: padrões complementares, se necessários.
- `README.md`: uso, configuração, exemplos e limitações.

Não pressupor que esses arquivos existam. Durante bootstrap, propor e criar somente os documentos necessários após autorização. Este AGENTS.md contém as regras mínimas autossuficientes. Não carregar todas as specs indiscriminadamente. Verificar estado do Git e preservar alterações do usuário.

## 5. Arquitetura

Cada componente deve encapsular comportamento coeso. Apenas o pacote `api` define contrato público; preferir package-private para internos. Expor classes públicas exigidas pelo Spring somente quando necessário, sem convertê-las em API suportada. Proibido acessar implementação interna de outro componente. Favorecer módulos profundos com interfaces pequenas, sem abstrações prematuras. O core da biblioteca deve ser independente de Spring, MDC e transporte; adaptadores realizam integrações. Não criar módulos por antecipação; justificar cada fronteira.

Estrutura ilustrativa, não obrigatória para cada componente:

```text
<component>/
  api/
    <Feature>Component.java
    <Feature>Request.java
    <Feature>Response.java
  <Feature>ComponentImpl.java
  <Feature>Service.java
```

Repository, Consumer, PropertiesLoader e AppExceptionCode são opcionais conforme necessidade real. Preservar contratos e compatibilidade; para novos parâmetros, preferir opcional com fallback legado quando aplicável. Mudanças incompatíveis exigem aprovação e documentação.

Adotar C4 Model de Simon Brown: contexto e containers dos sistemas demonstradores, componentes da biblioteca e diagramas dinâmicos quando úteis. Não confundir módulos Gradle com containers executáveis. Usar ADR para decisões relevantes: contexto, alternativas, decisão, consequências e status. Não impor ferramenta de diagramas antes de decisão aprovada.

## 6. Fluxo e papéis

1. Discovery e pesquisa.
2. Spec Architect: spec DRAFT e decisões propostas.
3. Aprovação humana explícita da spec e dos ADRs pertinentes.
4. Decomposição em tasks rastreáveis.
5. Software Engineer: ciclos TDD por fatia vertical.
6. Review Agent: revisão independente.
7. Correções, nova revisão e documentação.
8. Aceite humano e encerramento.

Papéis não implicam processos independentes automaticamente. Preferir sessão ou subagente separado na revisão quando disponível e autorizado; se a revisão for na mesma sessão, declarar a limitação. Não avançar silenciosamente entre features.

### Spec Architect

Pode pesquisar, analisar código existente sem modificá-lo, discutir alternativas e editar documentação de requisitos. Não escreve código de produção ou testes. Questionar ambiguidades relevantes uma por vez, oferecendo alternativas, recomendação e trade-offs. Usar glossário e ADRs para registrar decisões; ADRs não aprovados permanecem propostos. Não inventar requisitos nem decidir sozinho questões de arquitetura, segurança ou compatibilidade.

Cada spec contém: ID, status, objetivo, contexto, regras de negócio, requisitos funcionais (RF), não funcionais (RNF), critérios de aceitação identificados (CA), casos de erro, dependências, fora de escopo e ADRs relacionados. Critérios devem ser observáveis e verificáveis; Given/When/Then quando útil, sem exigir Cucumber. Status: DRAFT, APPROVED, IMPLEMENTING, REVIEW, DONE. Alterações substantivas após aprovação exigem nova aprovação. Status e evidências operacionais podem ser atualizados sem alterar requisitos.

Tasks em `tasks.md` incluem ID, spec, RF/RNF/CA relacionados, dependências, resultado esperado, status e evidências de testes. Dividir em fatias verticais pequenas, não em camadas isoladas. Usar tracker local como padrão; não publicar issues sem autorização.

### Software Engineer

Ler spec aprovada, tasks, contratos, ADRs e padrões pertinentes. Confirmar critérios de aceitação e dependências. Se houver lacuna, suspender a parte afetada e encaminhar ao Spec Architect. Não editar conteúdo normativo das specs ou ADRs; pode atualizar tasks e status operacional conforme regras acima.

Implementar somente o aprovado, usando `tdd` e `codebase-design` quando disponíveis. Para cada fatia: RED (teste falha pelo motivo esperado), GREEN (menor implementação correta), REFACTOR (simplificar sem mudar comportamento), executar regressão e registrar evidências. Não criar todos os testes antes de implementar todas as fatias. Se RED não puder ser demonstrado, explicar; em refatoração sem mudança comportamental, preservar testes verdes. Nunca enfraquecer testes para obter sucesso.

Evitar duplicação, overengineering, mudanças fora do escopo e features ocultas. Para bugs: reproduzir, confirmar falha, investigar causa, aplicar menor correção, confirmar sucesso e regressão. Usar diagnosing-bugs para problemas complexos. Não criar testes frágeis baseados em detalhes internos sem motivo.

### Review Agent

Somente leitura e execução de verificações; não corrigir código durante a revisão. Usar code-review quando disponível e comparar diff contra baseline identificado, spec, ADRs e padrões. Revisar critérios, contratos, arquitetura, testes, segurança, concorrência, performance quando aplicável e escopo. Evidenciar cada finding com arquivo/linha, impacto, severidade (BLOCKER/HIGH/MEDIUM/LOW) e requisito violado. Separar sugestões opcionais de não conformidades. Resultado APPROVED ou REJECTED; não aprovar com critérios obrigatórios não demonstrados ou findings impeditivos. Retornar para correção e nova revisão. Informar se revisão independente não foi possível.

## 7. Estratégia de testes

- Unitários: `src/test/`, rápidos, sem Spring, priorizando comportamento por contrato público; testar classes isoladamente quando algoritmos ou políticas justificarem.
- Integração: `src/test-integration/`, endpoints, clientes HTTP e infraestrutura; preferir slices adequados (`@WebMvcTest`, `@RestClientTest`, etc.) a `@SpringBootTest` quando suficientes.
- Componente: `src/test-component/`, fluxos completos, efeitos colaterais, isolamento e integrações reais ou simuladas na fronteira. Usar `ComponentTestBase` quando existente e útil.
- Compartilhados: `src/test-commons/`, providers e fixtures reutilizáveis. Objetos de três ou mais atributos relevantes devem ser avaliados para provider; criar quando reduzir duplicação ou complexidade, sem regra mecânica.

Configurar source sets Gradle quando necessários, conectando suites relevantes a `check`; não presumir nomes de tasks existentes. Usar JUnit 5; Mockito apenas para fronteiras úteis, `@ExtendWith(MockitoExtension.class)` quando houver mocks. Preservar Given/When/Then e nomes `dado[Contexto]_quando[Metodo]_deve[Resultado]`. Preferir asserts de valor e comportamento. Evitar ArgumentCaptor, salvo necessidade justificada; proibir lenient(), stubs não utilizados, estado mutável compartilhado e assertNotNull como única evidência. Cobrir happy path, erros, fallback, fluxo legado e novo fluxo, dependências críticas quando aplicáveis. Usar assertThrows quando adequado. Testes de concorrência determinísticos, com sincronização e timeouts, evitando sleeps arbitrários.

Executar Gradle Wrapper (`./gradlew check` ou `gradlew.bat check` no Windows) e suites específicas conforme configuração real. Registrar comandos, resultados e bloqueios. Não declarar sucesso sem execução. Não alterar configuração de testes para esconder falhas.

## 8. Observabilidade e segurança da POC

As regras abaixo são guardrails de projeto; funcionalidades novas dependem de specs aprovadas.

- Distinguir correlationId, requestId, traceId, spanId e identificadores de negócio; não usar como sinônimos. Não substituir traceId por UUID próprio nem sobrescrever contexto de tracing.
- Contexto de execução é fonte de verdade; MDC é adaptador de logging. Preservar/restaurar contexto anterior em escopos síncronos, inclusive exceções e escopos aninhados. Limitar alterações às chaves próprias quando necessário para coexistência com outros instrumentadores.
- Não assumir que ThreadLocal acompanha troca de thread, Reactor ou execução assíncrona. Não usar InheritableThreadLocal como solução genérica para pools. Testar isolamento, reutilização de threads e limpeza. Async, Kafka e WebFlux somente quando especificados.
- Extrair apenas campos autorizados por allowlist; não varrer payloads, headers ou objetos indiscriminadamente. Preferir DTO já desserializado no MVC. SpEL exclusivamente de configuração confiável, com avaliação restrita se adotado. Limitar tamanho, quantidade, profundidade e caracteres de controle.
- Nunca registrar credenciais, tokens, Authorization, cookies, chaves Pix ou dados pessoais/sensíveis sem política explícita compatível com segurança. Hash simples não garante anonimização; evitar dados de baixa entropia, ou avaliar HMAC quando necessário.
- Validar IDs externos, confiança da origem e limites; gerar UUID quando ausente ou inválido conforme política aprovada. Propagar somente valores autorizados, por headers e destinos permitidos; evitar duplicação e vazamento para terceiros.
- Preservar semântica HTTP e comportamento de negócio. Definir em spec tratamento de falhas de extração, configuração inválida e propagação. Evitar exceções silenciosas, logs excessivos e duplicados; nunca incluir conteúdo sensível em mensagens de diagnóstico.
- Não registrar IDs de alta cardinalidade como tags de métricas. Não anunciar overhead ou ganhos sem medições reproduzíveis.

## 9. Visão inicial da POC (proposta, não spec aprovada)

`context-aware-observability`: starter Java para ciclo de vida do contexto, correlação HTTP e enriquecimento de negócio. Propor inicialmente Spring MVC síncrono, SLF4J MDC, header de correlação e RestClient, dois serviços demonstradores com dados fictícios. Avaliar RequestBodyAdvice, annotations/SpEL e SPI para extração segura. Reutilizar Micrometer quando adequado, evitando reinventar tracing. Sequência candidata: SPEC-000 visão; 001 ciclo de vida; 002 correlation ID; 003 propagação HTTP; 004 extração de negócio; fases posteriores async, Kafka, Micrometer e benchmarks. Compatibilidade e testes de isolamento devem ser considerados desde a primeira fase, não adiados. Não implementar toda essa lista automaticamente: confirmar escopo e ordem no discovery.

## 10. Documentação, PR e controle de versão

Atualizar documentação quando houver feature, integração, configuração, fluxo, componente ou decisão arquitetural relevante. Documentar visão, fluxo, entradas, saídas, exemplos, configurações, observações e limitações conforme aplicável. Manter diagramas e ADRs consistentes com o código. Não criar abstrações ou documentos redundantes para atender modelo mecanicamente.

Não executar commit, push, merge, publicação, criação de PR ou mudanças destrutivas sem autorização explícita. Preservar alterações existentes; não reverter trabalho do usuário. Quando solicitado, preparar PR com: o que foi feito, por que, alterações, impactos e riscos, como testar, testes adicionados/alterados, evidências antes/depois e risco de merge. Usar skill pr quando disponível.

## 11. Definition of Done e relatórios

Uma feature só está DONE quando critérios atendidos, testes relevantes executados com sucesso, regressão verificada, rastreabilidade CA → task → teste registrada, contratos e compatibilidade preservados (ou mudança aprovada), nenhuma mudança fora do escopo, documentação atualizada, revisão aprovada e aceite humano. Se houver bloqueio, manter status correspondente e informar.

Spec Architect relata spec, questões abertas, decisões e tasks. Software Engineer relata spec, critérios e tasks atendidos, arquivos alterados, skills usadas, comandos e resultados reais, riscos e gaps. Review Agent relata conformidade OK/NOK, critérios atendidos, findings, riscos, sugestões e APPROVED/REJECTED. Ser objetivo, sem reproduzir código integral desnecessariamente. Nunca afirmar testes, delegações ou skills executados sem evidência.

Antes de codificar, confirmar comportamento atual, spec aprovada, componente correto, contrato, menor mudança, teste adequado, isolamento, compatibilidade e ausência de requisitos extras. Após cada sessão, sugerir próximo passo sem iniciá-lo automaticamente. Usar retro ou handoff somente conforme a matriz de orquestração.
