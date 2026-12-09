<h1 align="center">Ismael Lunkes</h1>

<p align="center">
  <strong>Senior Fullstack Software Engineer</strong> · Java · Spring Boot · Jakarta EE<br>
  Sistemas de gestão educacional · Docker · PostgreSQL · IA aplicada<br>
  Indaial, Santa Catarina, Brasil
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ismaellunkes/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-ismaellunkes-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:lunkes86@gmail.com"><img alt="E-mail" src="https://img.shields.io/badge/E--mail-lunkes86%40gmail.com-555555?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

---

## Sobre

Engenheiro de software fullstack na **SENAI Soluções Digitais** desde 2021, no time do **SGN**, o
sistema de gestão educacional do SENAI/SC, com **mais de 70 mil usuários ativos**. Trabalho com
funcionalidades para secretaria acadêmica, professores e estudantes, com os fluxos de compra de cursos
e matrícula e com o acompanhamento da vida acadêmica, sempre próximo das regras de negócio da área.

Minha base é **Java para web**: Jakarta EE, JSF/PrimeFaces, Spring Boot, REST, JPA/Hibernate e SQL. Nos
últimos anos, somei a ela arquitetura com **Domain-Driven Design**, containers, CI/CD e **IA aplicada**
(RAG, agentes e integração de LLMs com Java). Especialista em Tecnologias do Ecossistema Java (UTFPR) e
concluindo a especialização em Ciência de Dados e Inteligência Artificial (UniSENAI).

Antes do desenvolvimento em tempo integral, fui professor e integrei a coordenação do curso técnico de
informática do SENAI/PR, desenvolvi um CRM em Java para uma operadora de planos de saúde e trabalhei com
suporte e infraestrutura. Essa trajetória me deixou o hábito de documentar bem, explicar com clareza e
olhar para quem usa o sistema.

## Stack

**Backend**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Jakarta EE](https://img.shields.io/badge/Jakarta_EE-1F5F9E?style=flat-square&logo=eclipse&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Quarkus](https://img.shields.io/badge/Quarkus-4695EB?style=flat-square&logo=quarkus&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate_/_JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![JSF](https://img.shields.io/badge/JSF_/_PrimeFaces-4A4A4A?style=flat-square)

**Dados**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Infraestrutura e entrega**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_(Debian)-A81D33?style=flat-square&logo=debian&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

**IA aplicada:** RAG · desenvolvimento de agentes · fine-tuning · integração de LLMs com Java

## Experiência

| Período | Empresa | Função |
| --- | --- | --- |
| 2021 – atual | SENAI Soluções Digitais | Desenvolvedor Web/Java Fullstack · SGN, gestão educacional com mais de 70 mil usuários |
| 2019 – 2020 | FIESC | Técnico de suporte |
| 2016 | Unijuí | Assistente de planejamento · extração de dados em SQL para pesquisas em economia e gestão pública |
| 2014 – 2015 | Unimed Noroeste/RS | Programador de sistemas · CRM modular em Java e Hibernate |
| 2012 – 2014 | SENAI/PR | Técnico de ensino · professor e coordenação do curso técnico em informática |
| 2008 – 2011 | Unijuí | Estágio em informática e bolsista de extensão · portal web em JavaScript e SQL |

## Em destaque

### Homelab: servidor doméstico com práticas de produção

Ambiente pessoal onde aplico, em escala pequena, o que uso no trabalho: serviços em containers,
entrega contínua, segurança e recuperação de desastres.

- **Plataforma:** Debian 13 sem interface gráfica, Docker Compose, acesso só por SSH com chave e
  atualizações de segurança automáticas.
- **Aplicação web própria:** portal da família em React + TypeScript e API em Quarkus com Java 21,
  PostgreSQL e migrações Flyway. Testes automatizados no backend e no frontend, CI no GitHub Actions
  e decisões registradas em ADRs.
- **Entrega contínua:** deploy automático a partir da branch principal, com verificação de saúde e
  rollback para a versão anterior se a nova não subir.
- **Rede e acesso:** proxy reverso com HTTPS e acesso remoto por VPN mesh, sem portas expostas à
  internet; autenticação pela identidade da VPN.
- **Integração de dados:** importação idempotente de remessas JSON validadas por JSON Schema e
  sincronizadas a partir de armazenamento em nuvem.
- **Serviços:** automação residencial e gestão eletrônica de documentos com OCR.
- **Backup e recuperação:** backups criptografados e deduplicados com retenção diária, semanal e
  mensal, dump dos bancos, testes de restauração, imagens de disco das máquinas e documentação para
  reconstruir o servidor do zero.

### Projetos públicos

| Projeto | Descrição | Stack |
| --- | --- | --- |
| [clone-tabnews](https://github.com/ismaellunkes/clone-tabnews) | Aplicação construída do zero até a nuvem durante o curso.dev | JavaScript, Node.js |
| [versionamento-apis-spring-boot](https://github.com/ismaellunkes/versionamento-apis-spring-boot) | Estratégias de versionamento de APIs REST | Java, Spring Boot |
| [jsf-primefaces-ajax-ejb-jpa](https://github.com/ismaellunkes/jsf-primefaces-ajax-ejb-jpa) | Aplicação Java EE com JSF, PrimeFaces, EJB e JPA | Java EE, JSF, JPA |

## Formação

- **Especialização em Ciência de Dados e Inteligência Artificial** · UniSENAI Santa Catarina (disciplinas concluídas em 2025; TCC em andamento)
- **Especialização em Tecnologias do Ecossistema Java** · UTFPR (2021 – 2022)
- **Bacharelado em Sistemas de Informação** · Unijuí (2006 – 2011)

**Certificações:** Arquitetura Java: modelando aplicações com Domain-Driven Design · GPT e Java:
integre uma aplicação com a OpenAI

**Idiomas:** português (nativo) · inglês (profissional)

---

<details>
<summary><strong>English version</strong></summary>

<br>

**Senior Fullstack Software Engineer** at **SENAI Soluções Digitais** (Santa Catarina, Brazil) since
2021, on the team behind **SGN**, SENAI/SC's education management system with **70,000+ active
users**: features for the academic office, faculty and students, course purchase and enrollment flows,
and tracking of students' academic records.

My foundation is **Java for the web** (Jakarta EE, JSF/PrimeFaces, Spring Boot, REST, JPA/Hibernate,
SQL), now extended with **Domain-Driven Design**, containers, CI/CD and **applied AI** (RAG, agents and
LLM integration with Java). Postgraduate specialization in Java Ecosystem Technologies (UTFPR); completing a
specialization in Data Science and Artificial Intelligence (UniSENAI).

Before full-time development, I taught and helped coordinate the IT technical program at SENAI/PR,
built a Java CRM for a health insurance provider, and worked in IT support and infrastructure.

**Stack:** Java, Jakarta EE, Spring Boot, Quarkus, Hibernate/JPA, JSF/PrimeFaces, PostgreSQL, SQL,
Flyway, React, TypeScript, Docker, Linux (Debian), GitHub Actions, AWS.

**Homelab:** a home server run with production practices: containerized services on Debian with
Docker Compose; a custom web portal (React + TypeScript, Quarkus/Java 21, PostgreSQL, Flyway) with
automated tests, GitHub Actions CI and ADRs; continuous deployment with health checks and automatic
rollback; reverse proxy with HTTPS and remote access over a mesh VPN with no ports open to the
internet; idempotent, schema-validated data imports; home automation and document management with
OCR; encrypted, deduplicated backups with retention policies, restore tests, disk images and
documentation to rebuild the server from scratch.

**Education:** Specialization in Data Science and AI (UniSENAI, coursework completed in 2025, thesis in progress) · Specialization in Java
Ecosystem Technologies (UTFPR, 2021–2022) · B.Sc. in Information Systems (Unijuí, 2006–2011).
**Languages:** Portuguese (native), English (professional working).

</details>
