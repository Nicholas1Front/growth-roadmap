# Developer Growth Roadmap

Plano contínuo de desenvolvimento profissional com foco equilibrado em **Backend, arquitetura de software, IA aplicada, Cloud/DevOps e engenharia de sistemas**.

> Este repositório é o ponto central de acompanhamento. Os projetos de código continuam nos seus próprios repositórios: este roadmap organiza o aprendizado, as práticas e as entregas.

## Objetivo

Desenvolver capacidade de **projetar, implementar, testar, operar e explicar sistemas reais**. Cursos e certificações apoiam esse objetivo; não substituem projetos e prática.

## Navegação

- [Roadmap de 12 semanas](docs/ROADMAP.md)
- [Método de estudo e conclusão](docs/STUDY-METHOD.md)
- [Projetos e laboratórios](docs/PROJECTS.md)
- [Cursos, documentação e certificações](docs/LEARNING-RESOURCES.md)
- [Todas as tarefas (Issues)](../../issues)

## GitHub Projects — Developer Growth Board

O quadro visual deve ser criado no GitHub Projects e vinculado a este repositório. A integração usada para preparar os arquivos e Issues não disponibiliza a criação/configuração de Projects v2; por isso, esta etapa visual precisa ser feita pela interface do GitHub.

**Configuração recomendada**

Campos:
- **Status:** Backlog, Ready, In progress, Blocked, In review, Done
- **Track:** Learn, Practice, Apply, Credential, Project
- **Area:** Architecture, Backend, AI, DevOps/Cloud, Data, Security, Career
- **Effort:** XS, S, M, L
- **Cycle:** Cycle 1, Cycle 2, Cycle 3, Continuous

Visualizações:
1. **Board:** agrupado por Status (acompanhamento diário).
2. **Roadmap:** agrupado por Cycle (visão de médio prazo).
3. **By track:** agrupado por Track (equilíbrio das trilhas).
4. **This week:** itens Ready e In progress.

Adicione as Issues deste repositório ao Project. Não transforme cada leitura em Issue; use Issues para entregas verificáveis.

## Issues iniciais

### Ciclo 1 — Arquitetura
1. [Definir problema, requisitos e escopo do TaskMarket](issues/1)
2. [Desenhar módulos e limites do monólito modular](issues/2)
3. [Criar diagramas C4 e registrar decisões arquiteturais](issues/3)
4. [Melhorar uma área do services_api com testes e CI](issues/4)

### Ciclo 2 — IA conversacional e agentes
5. [Construir fundamentos de LLM e IA conversacional](issues/5)
6. [Implementar structured outputs e tool calling](issues/6)
7. [Criar assistente com ferramentas e avaliação](issues/7)

### Ciclo 3 — Sistemas distribuídos e operação
8. [Praticar cache Redis e invalidação no services_api](issues/8)
9. [Implementar worker e processamento assíncrono](issues/9)
10. [Testar concorrência, transações e estoque](issues/10)
11. [Consolidar CI, health checks e observabilidade básica](issues/11)

## Como usar

1. Escolha no máximo **1 foco principal e 1 foco secundário por semana**.
2. Mantenha uma combinação de conteúdo guiado, prática, teoria e projeto.
3. Registre evidências: código, testes, diagrama, ADR, relatório de experimento ou certificado.
4. Ao concluir, escreva o que aprendeu, o que ainda não entendeu e onde aplicou.
5. Replaneje semanas incompletas; não acumule culpa nem tente compensar com maratonas.

## Distribuição inicial

Referência de 6 horas por semana, ajustável:
- 1h30 — aprender algo novo com explicação guiada.
- 1h — praticar fundamentos já conhecidos.
- 1h — teoria e análise de decisões técnicas.
- 2h — construir ou melhorar projetos.
- 30 min — revisão e registro.

## Projetos principais

- **services_api:** laboratório de backend e engenharia.
- **blue_admin:** sistema real da oficina; domínio, regras de negócio e qualidade de produção.
- **TaskMarket:** projeto de portfólio para arquitetura, carteira virtual, marketplace, pagamentos sandbox, concorrência, mensageria e IA.

## Princípios

- Preferir um **monólito modular** no início; não adotar microsserviços sem necessidade demonstrada.
- Segurança, consistência financeira e integridade dos dados não ficam a cargo de uma IA.
- Aprender uma tecnologia porque ela resolve um problema concreto.
- Pequenas entregas frequentes são melhores que um projeto enorme parado.
- Certificações devem ser verificadas quanto a custo, exame, idioma e validade antes de iniciar.

## Primeiro passo

Comece pela [Issue 1](issues/1): definir requisitos e limites do TaskMarket, não implementar o marketplace inteiro.
