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

## Messenger Lab — laboratório de arquitetura monolítica e distribuída
**Papel:** comparar, com o mesmo domínio e requisitos, uma implementação monolítica modular e uma implementação experimental com microsserviços. O projeto é independente do TaskMarket: não o substitui e não exige desenvolver os dois simultaneamente.

**Produto:** mensageiro privado entre dois usuários, inspirado em WhatsApp/Messenger/Telegram, sem grupos e sem status.

### Escopo inicial (MVP)
- cadastro, login e autenticação JWT;
- busca de usuários;
- criação e listagem de conversas privadas entre duas pessoas;
- envio e recebimento de mensagens de texto;
- histórico paginado;
- atualização em tempo real;
- indicadores simples de mensagens não lidas e lidas.

**Fora do escopo inicial:** grupos, stories/status, chamadas, anexos, bots, IA e criptografia ponta a ponta. Não afirmar que o MVP possui E2EE.

### Etapa A — monólito modular
Branch planejada: `monolith`.
- React + TypeScript;
- Express + TypeScript;
- Socket.IO para comunicação em tempo real com os navegadores;
- PostgreSQL + Prisma para persistência;
- Redis para cache quando houver caso de uso claro;
- Docker Compose, testes automatizados e GitHub Actions;
- módulos e camadas separados (auth, users, conversations, messages);
- handlers Socket.IO e controllers HTTP delegam regras aos services.

A primeira versão deve ser pequena e funcional. RabbitMQ não é necessário nesta etapa. Socket.IO e RabbitMQ resolvem problemas diferentes.

### Etapa B — microsserviços experimentais
Branch planejada: `microservices`, criada a partir de uma versão monolítica estável.
Começar com poucos serviços:
- Auth Service: identidade, login e emissão de tokens;
- Chat Service: conversas, mensagens e histórico; dono dos dados de chat;
- Realtime Service: conexões Socket.IO e entrega de mensagens aos usuários conectados.

Comunicação:
- HTTP para operações que precisam de resposta;
- RabbitMQ para eventos assíncronos, começando com `MessageCreated`;
- Redis para cache e, se necessário, coordenação/adapter de conexões em tempo real;
- PostgreSQL pode continuar como uma única instalação no laboratório, mas cada serviço deve ter propriedade lógica clara dos dados (bancos ou schemas separados, sem acesso direto às tabelas de outro serviço).

O RabbitMQ não será o histórico definitivo das mensagens. O PostgreSQL guarda as mensagens; o broker transporta eventos. O Realtime Service consome o evento e tenta entregar a mensagem via Socket.IO. Usuários desconectados recuperam o histórico ao reconectar.

### Aprendizados esperados
- diferenças entre chamadas internas e comunicação entre processos;
- API Gateway, configuração de endereços e contratos HTTP;
- autenticação do usuário e autenticação serviço-a-serviço;
- WebSocket versus mensageria;
- Producer, Broker, Queue, Consumer, ACK/NACK;
- retries com limite, DLQ e idempotência;
- consistência entre persistência e publicação (Transactional Outbox como evolução);
- falhas de rede, observabilidade e trade-offs operacionais.

### Documentação e evidências
- requisitos funcionais e não funcionais;
- diagramas C4 e fluxos de sequência;
- modelo de dados e limites de propriedade;
- contratos HTTP e catálogo de eventos;
- ADRs explicando decisões e trade-offs;
- testes automatizados e cenários de falha;
- comparação entre as duas arquiteturas, incluindo complexidade adicionada e problemas resolvidos.

### Estratégia Git
- `main`: documentação e referência estável;
- `monolith`: primeira implementação;
- `microservices`: experimento distribuído após estabilizar o monólito;
- tags sugeridas: `v1-monolith` e `v2-microservices`.

Não transformar automaticamente o monólito em microsserviços. A segunda branch é uma reconstrução/refatoração deliberada para comparar os limites e os trade-offs.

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
Definir problema, escopo pequeno, conceito principal, teste/demonstração e README com decisões e limitações. Priorizar um projeto principal por vez; os demais ficam em manutenção ou espera.
