# Roadmap de 12 semanas

Plano inicial equilibrado; semanas são referências flexíveis. Base: aproximadamente 6h/semana.

## Visão geral
| Ciclo | Semanas | Foco | Entrega |
|---|---:|---|---|
| 1 | 1–4 | Arquitetura e engenharia | Proposta arquitetural TaskMarket + melhoria testada no services_api |
| 2 | 5–8 | IA conversacional e agentes | Assistente com ferramentas controladas |
| 3 | 9–12 | Sistemas distribuídos e operação | Fluxo resiliente de pedido/estoque + CI |

## Ciclo 1 — Arquitetura (semanas 1–4)
- S1: requisitos funcionais/não funcionais; contexto e escopo do TaskMarket.
- S2: monólito modular, camadas, coesão/acoplamento e limites dos módulos.
- S3: C4 Model, ADRs, SOLID e padrões aplicados com parcimônia.
- S4: testes, revisão de arquitetura e pipeline inicial de CI no services_api.

**Entregas:** requisitos, diagrama C4 de contexto/containers, primeiro ADR, mapa de módulos e melhoria testada no services_api.

## Ciclo 2 — IA e agentes (semanas 5–8)
- S5: LLMs, tokens, contexto, mensagens e chamadas de API.
- S6: prompting, structured outputs e tool/function calling.
- S7: agentes, estado, memória, loops, MCP, permissões e human-in-the-loop.
- S8: avaliação, observabilidade, segurança, limites e custos.

**Projeto:** assistente de estudos/desenvolvimento que recebe uma tarefa, consulta ferramentas de leitura permitidas e propõe um plano. Ações destrutivas exigem aprovação explícita.

**Entregas:** protótipo, testes de comportamento, casos de avaliação e README sobre limites do agente.

## Ciclo 3 — Sistemas distribuídos (semanas 9–12)
- S9: Redis, cache-aside, TTL e invalidação; aplicar no services_api.
- S10: filas, workers, retries, dead-letter queue e Transactional Outbox.
- S11: transações PostgreSQL, concorrência, locks, idempotência e estoque.
- S12: Docker, GitHub Actions, health checks, logs e observabilidade básica.

**Projeto:** fluxo de pedido e estoque do TaskMarket com testes concorrentes e notificações assíncronas.

**Entregas:** pipeline CI, worker simples, compra consistente, testes de concorrência e documentação operacional.

## Rotina semanal (6h)
| Bloco | Tempo |
|---|---:|
| Curso/explicação guiada | 1h30 |
| Prática de fundamentos | 1h |
| Teoria/documentação | 1h |
| Projeto | 2h |
| Revisão | 30 min |

## Ajustes
- Semana pesada: reduzir escopo, não aumentar horas.
- Conceito pouco claro: manter no próximo ciclo e experimentar em exemplo pequeno.
- Não adotar framework, broker ou cloud sem problema concreto.
- Ao fim de cada ciclo, revisar evidências e replanejar.