# Messenger Lab — laboratório de arquitetura

## Objetivo
Construir um mensageiro privado entre dois usuários e usar o mesmo domínio para comparar uma arquitetura monolítica modular com uma arquitetura experimental de microsserviços.

O laboratório é independente do TaskMarket. Ele foi proposto para tornar concretos os conceitos de camadas, comunicação entre processos, WebSocket, mensageria, consistência, falhas e trade-offs arquiteturais.

## 1. Escopo do produto

Aplicação inspirada em WhatsApp, Messenger e Telegram, mas limitada a conversas privadas entre duas pessoas.

### MVP
- cadastro e login com JWT;
- busca de usuários;
- iniciar e listar conversas privadas;
- enviar e receber mensagens de texto;
- consultar histórico paginado;
- atualização em tempo real;
- indicadores simples de mensagens não lidas/lidas.

### Fora do escopo inicial
- grupos e status/stories;
- chamadas de áudio/vídeo;
- envio de arquivos e imagens;
- bots e IA;
- criptografia ponta a ponta.

Não anunciar criptografia ponta a ponta: TLS em trânsito e autenticação não equivalem a E2EE.

## 2. Etapa A — monólito modular

Branch: `monolith`.

### Stack inicial
- Frontend: React + TypeScript.
- Backend: Node.js + Express + TypeScript.
- Tempo real: Socket.IO.
- Persistência: PostgreSQL + Prisma.
- Cache: Redis, introduzido com um caso de uso claro.
- Ambiente: Docker Compose.
- Qualidade: Jest/Supertest e GitHub Actions.

### Módulos
- Auth: cadastro, login, emissão/validação de identidade.
- Users: perfil básico e busca de usuários.
- Conversations: criação, participantes e listagem.
- Messages: persistência, histórico, leitura e envio.

### Organização conceitual
```text
messenger/
├── frontend/
├── backend/
│   └── src/
│       ├── modules/
│       │   ├── auth/
│       │   ├── users/
│       │   ├── conversations/
│       │   └── messages/
│       ├── sockets/
│       ├── middlewares/
│       ├── shared/
│       ├── app.ts
│       └── server.ts
├── prisma/
├── infrastructure/
├── docs/
└── README.md
```

Controllers HTTP e handlers Socket.IO devem delegar regras de negócio aos mesmos services. Não duplicar regra de criação/envio de mensagem em dois pontos de entrada.

### Fluxo básico
1. Usuário autentica via HTTP e recebe JWT.
2. Frontend abre conexão Socket.IO autenticada.
3. Usuário envia mensagem.
4. Backend valida identidade e participação na conversa.
5. Mensagem é persistida no PostgreSQL.
6. Após confirmação da persistência, o servidor entrega a mensagem ao destinatário conectado.
7. Se o destinatário estiver offline, a mensagem permanece no histórico para consulta posterior.

RabbitMQ não é necessário no monólito inicial. Socket.IO resolve entrega em tempo real ao navegador; RabbitMQ será estudado na etapa distribuída.

## 3. Etapa B — microsserviços experimentais

Branch: `microservices`, criada a partir de uma versão monolítica estável.

Começar com três serviços, sem dividir excessivamente:
- Auth Service: identidade, login e tokens.
- Chat Service: conversas, mensagens e histórico; dono dos dados de chat.
- Realtime Service: conexões Socket.IO e entrega aos clientes conectados.

### Comunicação
- Frontend → API Gateway: HTTP e conexão WebSocket.
- Gateway → serviços: encaminhamento HTTP e/ou proxy de WebSocket.
- Realtime → Chat: chamada HTTP para persistir uma mensagem, com resposta.
- Chat → RabbitMQ: publica evento `MessageCreated` após persistir a mensagem.
- RabbitMQ → Realtime: Consumer recebe o evento e tenta entregar ao destinatário conectado.
- Usuário offline: recupera mensagens do Chat ao voltar.

RabbitMQ transporta eventos; não é o banco de mensagens. PostgreSQL permanece como fonte persistente do histórico.

### Dados e infraestrutura
Para manter o experimento acessível, pode haver uma única instalação PostgreSQL e uma única instalação Redis no Docker Compose. Porém, os dados precisam ter propriedade lógica por serviço:
- Auth é dono dos dados de identidade.
- Chat é dono de conversas e mensagens.
- Realtime não consulta tabelas internas do Chat diretamente.
- Preferir bancos ou schemas separados e credenciais com permissões limitadas.
- Redis compartilhado deve usar convenções de chaves e permissões/isolamento adequados; não usar cache como fonte definitiva de mensagens.

O laboratório não precisa simular infraestrutura de produção com um container PostgreSQL por serviço. A separação de ownership é o aprendizado essencial.

## 4. Evolução incremental da mensageria
1. Criar uma fila e publicar/consumir uma mensagem de teste.
2. Publicar `MessageCreated` pelo Chat.
3. Consumir no Realtime e entregar via Socket.IO.
4. Confirmar processamento com ACK.
5. Simular indisponibilidade e falhas do Consumer.
6. Implementar retry limitado, intervalo e DLQ.
7. Garantir idempotência para eventos duplicados.
8. Avaliar Transactional Outbox para evitar perda de publicação entre commit do banco e envio ao broker.

Não implementar todos os mecanismos no primeiro dia. Primeiro fazer o fluxo feliz funcionar e só então provocar falhas.

## 5. Segurança
- JWT autentica o usuário; cada serviço verifica identidade e autorização relevantes.
- Autenticação serviço-a-serviço é diferente da autenticação do usuário.
- Não confiar em cabeçalhos de identidade encaminhados pelo Gateway sem uma fronteira autenticada e confiável.
- Verificar participação do usuário na conversa em toda operação de leitura/envio.
- Não registrar tokens ou conteúdo privado desnecessário nos logs.
- Proteger origem, CORS, limites de conexão e validação dos payloads.

## 6. Documentação e evidências
- requisitos funcionais e não funcionais;
- diagramas C4 (contexto, containers e componentes);
- diagramas de sequência para envio, persistência e entrega;
- modelo de dados e propriedade por serviço;
- contratos HTTP;
- catálogo de eventos (nome, versão, payload, produtor, consumidores);
- ADRs com alternativas, decisão e consequências;
- testes de autorização, duplicidade, falha e reconexão;
- comparação final monólito versus microsserviços.

## 7. Estratégia Git
- `main`: referência/documentação estável;
- `monolith`: primeira implementação;
- `microservices`: reconstrução experimental depois de estabilizar o monólito;
- tags sugeridas: `v1-monolith` e `v2-microservices`.

A segunda versão não deve ser uma divisão mecânica de pastas. É uma experiência deliberada para entender quais chamadas viram contratos de rede, quais falhas passam a existir e quais mecanismos operacionais tornam-se necessários.

## 8. Critério de conclusão
O laboratório estará concluído quando for possível:
- executar e demonstrar as duas versões;
- explicar a diferença entre chamada interna, HTTP, WebSocket e mensageria;
- demonstrar um Consumer funcionando;
- demonstrar tratamento de duplicidade e falha;
- justificar o ownership dos dados;
- apresentar C4, ADRs e uma comparação honesta dos custos e benefícios.
