# Context-Aware Observability — sementes de regras do projeto

> Origem: §5 (parcial), §8 e §9 do AGENTS.md original ([`baseline-agents.md`](baseline-agents.md)).
> Quando o repositório da POC for criado:
> - as seções **Architecture** e **Guardrails** vão para `CODING_STANDARDS.md` → *Project rules*;
> - a **Initial vision** vai para a Discovery da primeira feature.
>
> Depois disso, este arquivo passa a apenas apontar para lá.

## Architecture

- O core da biblioteca é independente de Spring, MDC e transporte. As integrações ficam em adaptadores.
- Micrometer Context Propagation e Tracing são integrações **opcionais, adotadas somente quando previstas em spec**. Quando forem adotadas, reutilizá-las em vez de reinventar tracing.

## Guardrails

### Identificadores

- correlationId, requestId, traceId, spanId e identificadores de negócio são distintos e não são sinônimos.
- Não substituir o traceId por um UUID próprio nem sobrescrever o contexto de tracing.

### Contexto e MDC

- O contexto de execução é a fonte de verdade. O MDC é adaptador de logging.
- Preservar e restaurar o contexto anterior em escopos síncronos, inclusive em exceções e escopos aninhados.
- Limitar as alterações às chaves próprias para coexistir com outros instrumentadores.

### Threads e execução assíncrona

- Não assumir que ThreadLocal acompanha troca de thread, Reactor ou execução assíncrona.
- Não usar InheritableThreadLocal como solução genérica para pools.
- Testar isolamento, reutilização de threads e limpeza.
- Async, Kafka e WebFlux somente quando especificados.

### Extração

- Somente campos autorizados por allowlist. Nunca varrer payloads, headers ou objetos indiscriminadamente.
- No MVC, preferir o DTO já desserializado.
- SpEL só de configuração confiável, com avaliação restrita.
- Limitar tamanho, quantidade, profundidade e caracteres de controle.

### Dados sensíveis

- Nunca registrar credenciais, tokens, Authorization, cookies, chaves Pix ou dados pessoais ou sensíveis sem uma política explícita compatível com segurança.
- Hash simples não anonimiza. Evitar dados de baixa entropia ou avaliar HMAC.

### Propagação

- Validar IDs externos, a confiança da origem e os limites.
- Gerar um UUID quando o ID estiver ausente ou for inválido, conforme a política aprovada.
- Propagar só valores autorizados, por headers e destinos permitidos, sem duplicar e sem vazar para terceiros.

### Falhas e logs

- Preservar a semântica HTTP e o comportamento de negócio.
- Definir na spec o tratamento de falhas de extração, configuração inválida e propagação.
- Sem exceções silenciosas, sem logs excessivos ou duplicados, sem conteúdo sensível em diagnóstico.

### Métricas

- Sem IDs de alta cardinalidade como tags de métricas.
- Sem anunciar overhead ou ganhos sem medição reproduzível.

## Initial vision (proposta, não spec)

Starter Java para:

- ciclo de vida do contexto;
- correlação HTTP;
- enriquecimento de negócio.

Para começar, propor Spring MVC síncrono, SLF4J MDC, header de correlação e RestClient, com dois serviços demonstradores usando dados fictícios. Avaliar RequestBodyAdvice, annotations/SpEL e SPI para extração segura.

Sequência candidata:

1. Ciclo de vida
2. Correlation ID
3. Propagação HTTP
4. Extração de negócio
5. Fases posteriores: async, Kafka, Micrometer e benchmarks

Compatibilidade e testes de isolamento entram desde a primeira fase. Confirmar escopo e ordem na Discovery.

Atributo de qualidade candidato para a primeira spec: **QA — isolamento**. Com N requisições concorrentes em threads reutilizadas, nenhum valor de contexto vaza entre requisições.
