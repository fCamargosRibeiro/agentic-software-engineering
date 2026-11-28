# Glossary

| Termo | Definição | Evitar |
|---|---|---|
| **ASE** | Agentic Software Engineering: camada de governança sobre as skills de um agente | "framework de agentes" (não executa nada) |
| **Capability** (capacidade) | Função que o ciclo de vida precisa (ex.: síntese de spec, ciclo test-first). É atendida por uma skill, conforme a integração | Usar o nome da skill no `core/` |
| **Integration** (integração) | Documento que liga capacidades a um conjunto de skills e registra restrições e versão | Plugin |
| **Profile** (perfil) | Tradução do núcleo para uma stack, segundo o contrato de `profiles/README.md` | Stack guide |
| **Consumer** (consumidor) | Projeto que usa o ASE via `.ase/` | Cliente |
| **Gate** | Ponto de controle (G1 a G4) com checklist e evidência tipada | Fase |
| **Evidence** (evidência) | Saída de comando, arquivo, link ou aprovação registrada que sustenta um item de gate | Declaração do agente |
| **Seam** | Interface pública onde um teste observa o comportamento. Por padrão, a interface de um componente | Ponto de mock |
| **Component** (componente) | Agrupamento de funcionalidade atrás de uma interface limpa, dentro de um container (C4). É um módulo profundo | Componente de UI |
| **Review finding** (achado de revisão) | Não conformidade do código registrada num relatório de revisão (`review-NN`) | Finding (sem qualificar) |
| **ASE finding** | Problema da metodologia, registrado com `templates/finding.md` | Bug, achado de revisão |
| **Pilot** (piloto) | Uso real e registrado do ASE em um consumidor, com hipóteses e métricas | Experimento comparativo |
| **Driver** | Requisito funcional, atributo de qualidade, restrição ou princípio que molda a arquitetura | NFR genérico |
