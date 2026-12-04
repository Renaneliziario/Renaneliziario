# Renan Queiroz Eliziario

### Desenvolvedor Back-End Java Júnior

**Java 17 | Spring Boot | PostgreSQL | APIs REST | Testes Automatizados**

Tecnólogo em **Análise e Desenvolvimento de Sistemas** pela Faculdade Impacta, concluído em dezembro de 2024.

Formação complementar em **Back-End Java pela EBAC**, concluída em agosto de 2026.

**Localização:** Guarulhos, São Paulo  
**Disponibilidade:** Presencial ou híbrido em Guarulhos e 100% remoto em todo o Brasil.

[LinkedIn](https://www.linkedin.com/in/renaneliziario/) | [E-mail](mailto:renanqueiroz92@gmail.com) | [Repositórios](https://github.com/Renaneliziario?tab=repositories)

---

## Sobre mim

Sou formado em Análise e Desenvolvimento de Sistemas e estou em busca da minha primeira oportunidade profissional como **Desenvolvedor Back-End Java Júnior**.

Desenvolvo projetos utilizando **Java 17, Spring Boot, PostgreSQL, JPA/Hibernate, JDBC e APIs REST**, aplicando orientação a objetos, persistência de dados, regras de negócio, testes automatizados e boas práticas de desenvolvimento.

Minha experiência profissional anterior na indústria contribuiu para o desenvolvimento de competências como resolução de problemas, atenção à qualidade, melhoria contínua, organização de processos e trabalho em equipe.

Aplico esses conhecimentos em projetos relacionados a sistemas de vendas, gerenciamento de estoque e processos industriais.

Meu objetivo é desenvolver soluções bem estruturadas, compreender as decisões técnicas envolvidas e evoluir continuamente como desenvolvedor.

---

## Tecnologias e ferramentas

### Back-End

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat&logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat&logo=spring&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=flat&logo=hibernate&logoColor=white)
![JDBC](https://img.shields.io/badge/JDBC-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)

### Banco de dados

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![H2](https://img.shields.io/badge/H2_Database-09476B?style=flat&logoColor=white)

### Ferramentas e DevOps

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)

### Testes e documentação

![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=flat&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-25A162?style=flat&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)

### Outras tecnologias

![React](https://img.shields.io/badge/React_19-149ECA?style=flat&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)

---

## Projetos de portfólio

### 1. [Sales Microservices | Sistema de Vendas com Microsserviços](https://github.com/Renaneliziario/Sales-Microservices)

**Período:** Março de 2026 a setembro de 2026.

**Tecnologias:** Java 17, Spring Boot 3.3.4, Spring Cloud Config, OpenFeign, JPA/Hibernate, PostgreSQL, Docker Compose, Swagger/OpenAPI e Maven.

Ecossistema de vendas desenvolvido com arquitetura de microsserviços, aplicando separação de responsabilidades, comunicação entre APIs e regras de negócio para gerenciamento de clientes, produtos, vendas e estoque.

**Principais implementações:**

- Arquitetura composta por quatro serviços: Config Server, Cliente, Produto e Vendas.
- Persistência com PostgreSQL, utilizando bancos isolados por serviço.
- Centralização das configurações com Spring Cloud Config.
- Comunicação entre serviços utilizando OpenFeign.
- Operações CRUD para gerenciamento de entidades.
- Regras de negócio para processamento de vendas e controle de estoque.
- Tratamento de falhas com compensação manual de operações.
- Orquestração dos serviços utilizando Docker Compose.
- Documentação das APIs com Swagger/OpenAPI.
- Build Docker multi-stage com um Dockerfile parametrizado para todos os serviços.
- Testes automatizados utilizando H2.

**Competências desenvolvidas:** Integração entre sistemas, arquitetura distribuída, consistência de dados, tratamento de falhas e organização de responsabilidades.

**[Acessar repositório](https://github.com/Renaneliziario/Sales-Microservices)**

### 2. [EPI Warehouse | Sistema de Gerenciamento de EPIs](https://github.com/Renaneliziario/epi-warehouse-microservices)

**Tecnologias:** Java 17, Spring Boot, Spring Cloud Config, Spring Security, JWT, PostgreSQL, H2, Flyway, Actuator, Prometheus, Docker Compose, React 19 e TypeScript.

Sistema para gerenciamento de Equipamentos de Proteção Individual, desenvolvido a partir de necessidades observadas em processos industriais.

A solução contempla serviços de backend para gerenciamento de colaboradores, equipamentos e operações, além de uma interface web para consumo das APIs.

**Principais implementações:**

- Quatro microsserviços (funcionários, categorias de EPIs, retiradas e operações) e um Config Server.
- Implementação de regras de negócio e validações de dados.
- Comunicação entre serviços utilizando RestClient.
- Autenticação JWT e proteção de endpoints com Spring Security em todos os serviços.
- PostgreSQL com versionamento via Flyway no serviço de operações e H2 nos demais.
- Métricas com Spring Boot Actuator e Prometheus.
- Testes com JUnit 5, Mockito e MockMvc.
- Orquestração dos serviços com Docker Compose.
- Integração contínua utilizando GitHub Actions.
- Interface web desenvolvida com React e TypeScript.

**Competências desenvolvidas:** Modelagem de processos industriais, desenvolvimento de APIs REST, segurança, validação de regras de negócio e integração entre frontend e backend.

**[Repositório Backend](https://github.com/Renaneliziario/epi-warehouse-microservices) | [Repositório Frontend](https://github.com/Renaneliziario/epi-warehouse-frontend)**

### 3. [SalesPersistence-JPA | Persistência com JPA e Hibernate](https://github.com/Renaneliziario/SalesPersistence-JPA)

**Tecnologias:** Java, JPA/Hibernate, PostgreSQL, SQL e Maven.

Projeto voltado ao desenvolvimento de uma camada de persistência para um sistema de vendas, explorando mapeamento objeto-relacional, relacionamentos entre entidades e abstração de operações de acesso aos dados.

**Principais implementações:**

- Implementação de Generic DAO utilizando Java Generics.
- Mapeamento de entidades e relacionamentos com JPA/Hibernate.
- Consultas com Criteria API e fetch join para evitar o problema N+1.
- Separação de responsabilidades em camadas.
- Operações de persistência e manipulação de entidades.

**Competências desenvolvidas:** Mapeamento objeto-relacional, consultas, relacionamentos entre entidades e abstração de operações de persistência.

**[Acessar repositório](https://github.com/Renaneliziario/SalesPersistence-JPA)**

### 4. [SalesSystem-JDBC | Persistência com JDBC e SQL](https://github.com/Renaneliziario/SalesSystem-JDBC)

**Tecnologias:** Java, JDBC, PostgreSQL, SQL e Reflection API.

Projeto desenvolvido para compreender os mecanismos de persistência de dados em Java, utilizando JDBC e consultas SQL diretamente, sem depender de frameworks ORM.

**Principais implementações:**

- Conexão com PostgreSQL utilizando JDBC.
- Implementação de operações CRUD com SQL.
- Consultas parametrizadas utilizando PreparedStatement.
- Desenvolvimento experimental de um mini-ORM com annotations customizadas e Reflection API.
- Separação entre regras de negócio e acesso aos dados.

**Competências desenvolvidas:** SQL, JDBC, Reflection API e compreensão dos mecanismos de persistência utilizados por frameworks ORM.

**[Acessar repositório](https://github.com/Renaneliziario/SalesSystem-JDBC)**

### 5. [QualityGuard-UnitTests | Testes Automatizados](https://github.com/Renaneliziario/QualityGuard-UnitTests)

**Tecnologias:** Java e JUnit.

Projeto voltado à prática de testes automatizados, com foco na validação de regras de negócio, isolamento de dependências e identificação de falhas em operações de um sistema de vendas.

**Principais implementações:**

- Testes de operações de cadastro e consulta.
- Validação de cálculos e regras de negócio.
- Isolamento de dependências com mocks implementados manualmente.
- Verificação de cenários esperados e situações de erro.
- Organização dos testes em suíte para facilitar a manutenção do código.

**Competências desenvolvidas:** Testes unitários, isolamento de dependências, validação de comportamentos e prevenção de regressões.

**[Acessar repositório](https://github.com/Renaneliziario/QualityGuard-UnitTests)**

---

## Hackathon SouJunior | Segundo lugar

**Período:** Setembro de 2026  
**Equipe:** Web Wizards  
**Resultado:** 2º lugar entre 17 equipes participantes.

**Tecnologias:** React 19, TypeScript, Vite, styled-components, React Router e Git.

Participação como desenvolvedor Front-End no Hackathon SouJunior, contribuindo para a construção colaborativa de uma landing page destinada à captação de apoio para a comunidade.

**Principais contribuições:**

- Desenvolvimento de componentes responsivos.
- Implementação de carrossel de depoimentos.
- Integração de vídeo do YouTube com carregamento sob demanda.
- Desenvolvimento de elementos de navegação e chamadas para ação.
- Correção de problemas de responsividade, layout e navegação.
- Utilização de branches e Pull Requests para organização do trabalho.
- Documentação do projeto e colaboração com a equipe.

**Competências desenvolvidas:** Trabalho em equipe, comunicação, versionamento de código, resolução de problemas e entregas dentro de prazos definidos.

**[Repositório](https://github.com/SouJunior/hackathon-web-wizards) | [Aplicação publicada](https://hackathon-web-wizards.vercel.app/)**

---

## Outros projetos

### [Desafio Programador Duxus](https://github.com/Renaneliziario/desafio-programador-duxus)

Aplicação desenvolvida com Java, Spring Boot, PostgreSQL, H2 e Thymeleaf, usando Records e Stream API, explorando lógica de programação, processamento de dados, persistência, organização em camadas e testes automatizados.

---

## Evolução técnica

Minha trajetória de aprendizado foi estruturada para consolidar os fundamentos da programação antes de avançar para aplicações e arquiteturas mais complexas.

| Área de conhecimento | Aplicação prática |
|---|---|
| Java e Programação Orientada a Objetos | Projetos fundamentais |
| SQL e JDBC | SalesSystem-JDBC |
| JPA, Hibernate e relacionamentos | SalesPersistence-JPA |
| Testes automatizados | QualityGuard-UnitTests |
| APIs REST e microsserviços | Sales Microservices |
| Segurança e integração de sistemas | EPI Warehouse |
| Desenvolvimento colaborativo | Hackathon SouJunior |

Busco desenvolver soluções que consiga compreender, testar, documentar e evoluir, mantendo atenção à qualidade e à manutenção do código.

---

## Desenvolvimento contínuo

Atualmente, concentro meus estudos nas seguintes áreas:

- **Java:** Orientação a objetos, lógica de programação, estruturas de dados, coleções e algoritmos.
- **Banco de dados:** SQL, modelagem relacional, consultas, índices e transações.
- **Spring Boot:** APIs REST, DTOs, validações, tratamento de exceções e organização em camadas.
- **Testes automatizados:** JUnit 5, Mockito, testes unitários e testes de integração.
- **Arquitetura:** Organização modular, princípios SOLID e comparação entre monólitos e microsserviços.
- **Boas práticas:** Git, documentação, legibilidade e manutenção de código.

---

## Contato

Estou em busca da minha primeira oportunidade como **Desenvolvedor Back-End Java Júnior**, com interesse em contribuir para o desenvolvimento de soluções reais, colaborar com equipes técnicas e continuar evoluindo profissionalmente.

**Localização:** Guarulhos, São Paulo.

**Disponibilidade:** Presencial ou híbrido em Guarulhos e remoto em todo o Brasil.

**LinkedIn:** [linkedin.com/in/renaneliziario](https://www.linkedin.com/in/renaneliziario/)

**E-mail:** [renanqueiroz92@gmail.com](mailto:renanqueiroz92@gmail.com)

**GitHub:** [github.com/Renaneliziario](https://github.com/Renaneliziario)
