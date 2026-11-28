# Arquitetura

> ASE 0.1.0-alpha. Conceitos de Simon Brown (C4 model, package by component, *just enough up front design*, risk-storming) e de George Fairbanks (*architecturally-evident coding style*, *model-code gap*, design orientado a risco), aplicados ao trabalho com agentes.
> Onde o ASE torna obrigatório algo que os autores tratam como opcional, isso aparece marcado como **escolha do ASE**.
> O perfil de cada stack diz **como** materializar estes conceitos (§2 do contrato de perfil).

## 1. Drivers e "just enough up front design"

Nem design completo antes, nem nenhum design. A profundidade do design acompanha o **risco**.

Na Discovery, o Spec Architect levanta os **drivers arquiteturais**:

| Driver | Pergunta | Onde fica |
|---|---|---|
| Requisitos funcionais | O que precisa funcionar? | User stories da spec |
| Atributos de qualidade | Desempenho, segurança, disponibilidade, observabilidade… medidos como? | `Quality attributes` no adendo |
| Restrições | Tecnologia, prazo, pessoas, compatibilidade, padrões impostos | `Constraints` no adendo |
| Princípios | Regras escolhidas pelo time | Documento de padrões e perfil |

Atributos de qualidade são escritos como **cenários**: fonte, estímulo, ambiente, resposta e **medida da resposta**. Exemplo: "com 200 requisições concorrentes em threads reutilizadas, 0 valores de contexto vazam entre requisições". "Deve ser thread-safe" não serve.

### Risk-storming

Para features com risco técnico relevante, durante a Discovery:

1. Desenhar o diagrama C4 do nível relevante.
2. Cada participante identifica os riscos **de forma independente**, sem ver os dos outros. Com agente: o humano e o agente listam separadamente.
3. Juntar os riscos sobre o diagrama e classificar cada um por probabilidade × impacto (baixo, médio, alto).
4. Para cada risco alto, escolher uma mitigação: protótipo, teste, ADR ou corte de escopo.
5. Registrar na spec os riscos aceitos.

## 2. C4 model

Use um vocabulário comum de abstrações (pessoa, sistema de software, container, componente, código) antes de escolher qualquer notação. O C4 é independente de notação e de ferramenta.

| Diagrama | Quando | Status |
|---|---|---|
| System Context | Sistema novo ou integração externa nova | Exigido |
| Container | Sistema com mais de uma unidade executável ou de armazenamento | Exigido |
| Component | Feature que cria ou altera fronteiras de componente | **Escolha do ASE**. Para Brown é opcional. Aqui ele sustenta a revisão do código contra a arquitetura (§4) |
| Dynamic | Fluxo crítico da spec | Recomendado |
| Deployment | Feature que muda a implantação | Recomendado |
| System Landscape | Trabalho que cruza vários sistemas | Recomendado |
| Code | Só quando gerado automaticamente | Opcional |

Regras de qualidade de diagrama:

- título com o nível e o escopo;
- legenda (key) para formas, cores e linhas;
- relações rotuladas com verbo e, nos containers, com a tecnologia;
- siglas explicadas.

Diagramas ficam versionados no repositório, de preferência como texto (diagrams as code). A ferramenta é decidida por ADR; o perfil pode sugerir opções. Um **módulo de build** não é um container C4: container é algo que executa ou armazena dados.

## 3. Package by component

Um **componente** agrupa funcionalidades relacionadas atrás de uma interface limpa e vive dentro de um container. Package by component fica entre package by layer e package by feature:

- O componente reúne a regra de negócio **e** o acesso a dados.
- A camada de entrega (web, CLI, mensageria) fica fora do componente e o usa pela interface.
- Só a interface do componente é pública. O resto fica encapsulado.

**Encapsulamento real, não convenção.** Primeiro o compilador ou a linguagem (modificadores de acesso, módulos, exports). Onde a linguagem não bastar, uma checagem automatizada de arquitetura no build. O perfil indica a ferramenta.

**Testes alinhados à arquitetura.** Os seams do ciclo test-first são, por padrão, as interfaces públicas dos componentes. Testar pelo componente sobrevive a refatorações internas. Testes de classes internas só valem quando um algoritmo ou uma política justificar.

**Fronteiras justificadas.** Não criar componente nem módulo por antecipação. Cada fronteira nova responde a um driver.

## 4. Architecturally-evident coding style

Termo de George Fairbanks (*Just Enough Software Architecture*), adotado por Simon Brown. O código deve tornar a arquitetura visível: quem lê o código encontra cada componente do diagrama. Isso **reduz o model-code gap**, a distância entre o modelo (componentes) e o código (pacotes, classes, arquivos).

Práticas:

- **Nome:** o nome do componente no diagrama é o mesmo nome no código (pacote, pasta, tipo da interface) e segue o glossário.
- **Estrutura:** um componente corresponde a uma unidade de código (pacote, pasta, módulo).
- **Marcação:** convenção de nome ou anotação para a interface do componente, conforme o perfil.
- **Verificação:** a revisão compara o diagrama Component com a estrutura real. Divergência é achado do eixo Standards.

## 5. Vocabulário: C4 e design de módulos

A capacidade de design de módulos usa outros termos (module, interface, depth, seam, adapter). Os dois vocabulários são compatíveis (ADR-0009):

| C4 / Brown | Design de módulos | Observação |
|---|---|---|
| Componente | Módulo profundo na escala de componente | Todo componente deve ser um módulo profundo |
| Interface do componente | Interface / seam | Onde os testes ficam |
| Implementação interna | Implementation | Encapsulada |
| Adaptador de entrega ou de infraestrutura | Adapter | Satisfaz uma interface num seam |

C4 vale em diagramas e documentos de arquitetura. Design de módulos vale em discussões de design e em achados de revisão.

## 6. Decisões

ADRs seguem o formato da capacidade de modelagem de domínio. ADRs não aprovados pelo humano ficam `proposed`.
