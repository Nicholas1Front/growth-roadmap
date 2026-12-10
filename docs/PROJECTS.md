# Projetos e laboratórios

Projetos com papéis diferentes; não desenvolver tudo simultaneamente.

## services_api — laboratório técnico
**Papel:** consolidar backend e engenharia.
- testes e qualidade;
- autenticação, autorização e validação;
- cache Redis e invalidação;
- concorrência e transações;
- workers e mensageria;
- CI GitHub Actions;
- logs, métricas, observabilidade e deploy.

Regra: melhorias pequenas, testadas e com commits focados. Não reescrever arquitetura sem problema concreto.

## blue_admin — sistema real da EMEG
**Papel:** praticar regras de negócio reais, manutenção e qualidade de produção.
- confiabilidade e segurança;
- backups e recuperação;
- deploy e operação;
- UX e acessibilidade;
- documentação de regras de negócio;
- monitoramento e tratamento de falhas.

Regra: estabilidade do sistema real tem prioridade sobre experimentos. Testar mudanças cuidadosamente e preservar módulos existentes.

## TaskMarket — projeto de portfólio
**Papel:** aplicar arquitetura, consistência, integrações, IA e operação.
Escopo conceitual:
- usuários e autenticação;
- desafios com validação determinística;
- créditos virtuais não resgatáveis;
- carteira baseada em ledger imutável;
- catálogo, estoque e pedidos;
- gateway em sandbox;
- notificações assíncronas;
- assistente de IA com ferramentas limitadas.

**Arquitetura inicial:** monólito modular. Separar responsabilidades sem começar com microsserviços.

**Integridade e segurança:**
- IA não decide respostas corretas, não aprova pagamentos e não altera saldos;
- saldo baseado em lançamentos auditáveis;
- operações críticas com transações e idempotência;
- ferramentas do agente com permissões mínimas e aprovação humana quando necessário.

Créditos fictícios devem permanecer sem conversão, saque ou resgate. Se houver dinheiro real, apostas ou prêmios resgatáveis, avaliar requisitos legais e regulatórios brasileiros antes de implementar.

## Laboratórios curtos (1–2 semanas)
| Projeto | Conceitos |
|---|---|
| Encurtador de URLs | CRUD, cache, rate limit |
| Serviço de notificações | filas, retries, DLQ |
| Reserva de horários | concorrência e transações |
| Pagamento sandbox | webhooks, idempotência, estados |
| Assistente com ferramentas | LLM, tool calling, avaliação |
| Processador de arquivos | workers, filas e armazenamento |

## Escolha do próximo projeto
Definir problema, escopo pequeno, conceito principal, teste/demonstração e README com decisões e limitações.