---
status: accepted
---

# Padrões em `CODING_STANDARDS.md`, aplicados na revisão; `AGENTS.md` curto

O `AGENTS.md` entra no contexto de toda sessão. Por isso, a orientação das skills (`retro`) é mantê-lo enxuto, só com ponteiros, e deixar os padrões em `CODING_STANDARDS.md`, que a revisão em dois eixos lê no eixo Standards. O AGENTS.md original tinha cerca de 16 KB, misturando todos os níveis.

**Decisão:**

- O `AGENTS.md` do consumidor tem só as regras de toda sessão e os ponteiros por fase.
- O perfil e as regras do projeto entram pelo `CODING_STANDARDS.md`.
- O implementador lê do perfil só o que precisa para testar: §2 a §4.

**Consequências:**

- Menos contexto em cada sessão.
- Os padrões são cobrados por quem está em melhor posição: o revisor.
- Uma violação de padrão vira achado de revisão, não bloqueio na implementação.
