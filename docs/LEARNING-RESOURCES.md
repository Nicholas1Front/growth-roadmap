# Cursos, documentação e certificações

Ordem sugerida: **curso guiado → experimento pequeno → documentação oficial → aplicação → avaliação**. Verificar sempre preço, idioma, disponibilidade no Brasil, pré-requisitos e validade diretamente no emissor antes de agendar exame.

## Arquitetura e engenharia
**Explicações/cursos**
- [Refactoring Guru — português](https://refactoring.guru/pt-br): padrões e refatoração.
- [Microsoft Learn](https://learn.microsoft.com/en-us/training/): trilhas gratuitas.

**Referências**
- [C4 Model](https://c4model.com/)
- [Martin Fowler](https://martinfowler.com/)
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
- [microservices.io](https://microservices.io/): estudar padrões sem assumir que microsserviços são necessários.

## Backend, dados e sistemas distribuídos
- [Node.js](https://nodejs.org/docs/latest/api/)
- [TypeScript](https://www.typescriptlang.org/docs/)
- [PostgreSQL](https://www.postgresql.org/docs/current/)
- [Redis](https://redis.io/docs/latest/)
- [Prisma](https://www.prisma.io/docs)
- [Docker](https://docs.docker.com/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials)

Praticar cache, transações, locks, idempotência, retries e processamento em background com testes pequenos.

## IA conversacional e agentes
**Cursos**
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/en/unit0/introduction)
- [LangChain Academy](https://academy.langchain.com/): verificar condições de cada curso/credencial.

**Documentação**
- [OpenAI Platform Docs](https://platform.openai.com/docs)
- [Anthropic Docs](https://docs.anthropic.com/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Hugging Face Learn](https://huggingface.co/learn)

Estudar contexto, prompting, structured outputs, tool calling, estado, memória, avaliação, observabilidade, segurança e custos.

## Cloud e DevOps
- [AWS Skill Builder](https://skillbuilder.aws/): treinamento gratuito não significa exame de certificação gratuito.
- [Oracle University](https://education.oracle.com/)
- [Microsoft Learn](https://learn.microsoft.com/training/)
- [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)

## Fila de credenciais — análise e prioridade

A lista abaixo não é uma obrigação para concluir em sequência. Diferenciar certificação profissional baseada em exame, credencial prática e certificado de conclusão. O projeto e a capacidade de explicar decisões continuam sendo evidências centrais.

### Prioridade alta — alinhadas ao estudo de arquitetura

1. **iSAQB CPSA-F — Certified Professional for Software Architecture, Foundation Level**
   - **Tipo:** certificação profissional de fundamentos de arquitetura de software, obtida por exame.
   - **Conteúdo:** requisitos e objetivos arquiteturais, qualidade, componentes, interfaces, dependências, conceitos transversais, documentação e comunicação.
   - **Custo:** exame pago; preço e disponibilidade dependem do provedor/país. Há simulado oficial gratuito. Não comprar voucher antes de conferir preço e idioma disponíveis para o Brasil.
   - **Plano:** estudar a ementa em paralelo ao Messenger Lab; fazer o simulado depois de consolidar os fundamentos; agendar o exame somente quando os resultados forem consistentes e houver orçamento.
   - [Site oficial iSAQB](https://www.isaqb.org/certifications/cpsa-certifications/cpsa-foundation-level/)
   - [Informações de exame e simulado — iSQI](https://isqi.org/iSAQB-Software-Architecture-Foundation-Level-CPSA-F/CPSA-FL)

2. **Solace Certified Event Driven Architecture Practitioner (SCEDAP)**
   - **Tipo:** certificação introdutória baseada em trilha e exame.
   - **Custo/duração anunciados:** gratuita; aproximadamente 9,5 horas.
   - **Conteúdo:** arquitetura orientada a eventos, padrões, microsserviços REST, coreografia/orquestração, Saga e desenho de eventos.
   - **Plano:** iniciar depois de publicar e consumir a primeira mensagem no RabbitMQ. Assim, o conteúdo será conectado a uma implementação real.
   - [Trilha e exame oficiais](https://solace.com/learn/certifications/event-driven-architecture-practitioner/)

### Prioridade média — cloud e fundamentos de IA

3. **Oracle Cloud Infrastructure Architect Associate**
   - **Tipo:** certificação profissional de arquitetura de soluções na nuvem OCI.
   - **Custo:** a Oracle anunciou curso e exame Associate gratuitos em 2026; confirmar a oferta e o código atual do exame antes de começar.
   - **Conteúdo:** identidade, redes, compute, armazenamento e desenho de soluções na OCI.
   - **Plano:** boa opção gratuita para ampliar repertório de cloud, mas não substitui uma certificação de arquitetura de software. Fazer quando houver espaço na trilha de cloud/DevOps.
   - [Trilha oficial Oracle](https://learn.oracle.com/ols/learning-path/become-an-oci-architect-associate/163512/162234)
   - [Anúncio Oracle 2026](https://blogs.oracle.com/oracleuniversity/oci-certification-learning-paths-and-exams-2026-updates-now-available)

4. **Oracle Agentic AI Foundations Associate**
   - **Tipo:** certificação Associate de fundamentos de IA agêntica.
   - **Custo:** trilha e exame anunciados como gratuitos.
   - **Pré-requisitos recomendados:** familiaridade com LLMs, Python e OCI.
   - **Conteúdo:** agentes, padrões agentic, LangChain, OpenAI Agent Stack, MCP e plataforma OCI.
   - **Plano:** deixar para o ciclo de IA/agentes, não estudar simultaneamente ao foco inicial de arquitetura distribuída.
   - [Trilha e exame oficiais](https://learn.oracle.com/ols/learning-path/become-an-oracle-agentic-ai-foundations-associate/146553/163239)

### Prioridade complementar — credenciais práticas e de conclusão

5. **Hugging Face Agents Course**
   - **Tipo:** curso com certificado/avaliação de aprendizagem; não equiparar automaticamente a uma certificação profissional independente.
   - **Certificado da Unit 1:** concluir a unidade e obter pelo menos 80% no quiz final, conforme a página oficial.
   - **Plano:** realizar no ciclo de IA/agentes e registrar exatamente qual unidade/projeto foi concluído.
   - [Curso](https://huggingface.co/learn/agents-course/en/unit0/introduction)
   - [Regras do certificado Unit 1](https://huggingface.co/learn/agents-course/unit1/get-your-certificate)

6. **Microsoft Applied Skills**
   - **Tipo:** credencial prática baseada em avaliação interativa em laboratório, não uma certificação genérica única.
   - **Conteúdo:** varia conforme a credencial escolhida; há opções de Azure, IA, desenvolvimento e DevOps.
   - **Plano:** escolher uma avaliação específica que se conecte ao objetivo de backend/cloud/DevOps. Não reservar tempo para “Microsoft Applied Skills” sem definir qual credencial será buscada.
   - [Catálogo oficial](https://learn.microsoft.com/en-us/credentials/applied-skills)

7. **IBM SkillsBuild Digital Credentials**
   - **Tipo:** badges/credenciais digitais por atividades e cursos concluídos; valor complementar de currículo, não equivalentes automaticamente a certificações profissionais baseadas em exame.
   - **Exemplos:** AI Fundamentals e Agile Explorer; conferir idioma, duração e critérios de cada badge.
   - **Plano:** aproveitar se o conteúdo for útil e curto, sem deixar que badges substituam estudo e projeto.
   - [Catálogo oficial](https://skillsbuild.org/digital-credentials)

## Recomendação de execução
- Manter **no máximo uma preparação de credencial ativa por vez**, além do projeto principal.
- Reservar até cerca de 1 hora por semana para credenciais enquanto o Messenger Lab estiver em desenvolvimento; se isso atrasar a prática, pausar a preparação.
- Agora: estudar a ementa CPSA-F e usar o simulado como diagnóstico, sem pagar o exame ainda.
- Depois da primeira fila/consumer no Messenger Lab: fazer a trilha gratuita Solace SCEDAP.
- No ciclo de IA: Hugging Face Agents Course e, se fizer sentido, Oracle Agentic AI Foundations.
- Em uma etapa de cloud/DevOps: OCI Architect Associate e uma Microsoft Applied Skill específica.
- IBM SkillsBuild fica como complemento opcional.

## Checklist antes de iniciar credencial
- nome oficial e emissor;
- treinamento gratuito?
- exame gratuito ou pago?
- idioma e disponibilidade no Brasil?
- validade e renovação?
- conteúdo cobrado?
- projeto prático relacionado?
- tipo exato de reconhecimento: certificação profissional, credencial prática ou certificado de conclusão?

No currículo, usar o nome exato, emissor e ano. Não chamar badge ou certificado de curso de certificação profissional se o emissor não o classificar assim.
