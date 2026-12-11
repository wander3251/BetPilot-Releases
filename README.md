
# BetPilot

Aplicação desktop para gerenciamento de operações financeiras no contexto de apostas esportivas, integrando automação de processos, inteligência artificial multimodal, serviços em nuvem e recursos colaborativos.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?logo=render&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?logo=pytest&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6)
![Version](https://img.shields.io/badge/Version-2.4.1-blue)

[Versão atual](https://github.com/wander3251/BetPilot-Releases/releases/tag/v2.4.1) | [Histórico de versões](https://github.com/wander3251/BetPilot-Releases/releases)

---

## Sobre o projeto

O BetPilot é um projeto autoral de Engenharia de Software desenvolvido a partir da necessidade de centralizar informações, organizar operações, automatizar tarefas repetitivas e reduzir inconsistências em controles financeiros manuais.

O sistema combina uma aplicação desktop, bancos de dados relacionais, serviços em nuvem, integração com APIs externas e recursos de inteligência artificial.

Seu desenvolvimento é orientado por princípios de modularidade, integridade dos dados, confiabilidade, usabilidade e melhoria contínua.

---

## Demonstração visual

### Dashboard

Visão centralizada dos indicadores e operações, com recursos de privacidade para ocultação dos valores financeiros.

![Dashboard](screenshots/Captura%20de%20tela%202026-12-09%20200218.png)

### Motor de cálculos

Interface de gerenciamento de operações integrada ao motor de regras de negócio.

![Calculadora](screenshots/Captura%20de%20tela%202026-12-09%20200332.png)

### Entrada rápida assistida por IA

Interface para interpretação de informações em linguagem natural e preenchimento assistido.

![Entrada rápida](screenshots/Captura%20de%20tela%202026-12-09%20200418.png)

### Configurações e gerenciamento de dados

Recursos de backup, restauração, arquivamento de dados e gerenciamento da integração com inteligência artificial.

![Configurações](screenshots/Captura%20de%20tela%202026-12-09%20200454.png)

---

## Principais funcionalidades

- Dashboard com indicadores financeiros consolidados.
- Cadastro e gerenciamento de operações e contas.
- Controle de saldos e movimentações financeiras.
- Motor de cálculos baseado em regras de negócio.
- Interpretação de imagens utilizando IA multimodal.
- Preenchimento assistido de operações.
- Pesquisa e organização de partidas esportivas com IA.
- Criação de grupos e compartilhamento de informações entre usuários.
- Sincronização de dados colaborativos por serviços em nuvem.
- Backup, arquivamento e restauração de bases de dados.
- Proteção contra duplicidade de lançamentos.
- Distribuição de atualizações por instaladores para Windows.

---

## Inteligência artificial aplicada

A inteligência artificial está presente tanto nas funcionalidades do produto quanto no processo de desenvolvimento do software.

### Interpretação multimodal de imagens

O BetPilot permite anexar capturas de tela para que a inteligência artificial interprete as informações visuais e as transforme em dados estruturados utilizados pela aplicação.

O recurso auxilia na montagem de operações, reduzindo a necessidade de preenchimento manual.

```mermaid
flowchart TD
    A["Captura de tela"] --> B["Interpretação por IA multimodal"]
    B --> C["Extração de informações"]
    C --> D["Estruturação dos dados"]
    D --> E["Preenchimento da operação"]
    E --> F["Conferência pelo usuário"]
```

A funcionalidade explora conceitos de:

- Inteligência artificial multimodal.
- Processamento de informações não estruturadas.
- Extração e estruturação de dados.
- Integração entre modelos de linguagem e aplicações convencionais.
- Automação de tarefas repetitivas.

### Jogos do Dia

Módulo que utiliza inteligência artificial para auxiliar na pesquisa e organização de informações sobre partidas esportivas, disponibilizando os resultados em uma interface integrada ao BetPilot.

O recurso envolve:

- Pesquisa e organização assistida por IA.
- Integração com provedores externos de dados esportivos.
- Consumo de APIs REST.
- Normalização e estruturação de informações.
- Configuração de ligas e filtros por data.
- Persistência de snapshots diários.
- Tratamento de fusos horários.
- Comunicação com serviços em nuvem.

O objetivo é centralizar informações e reduzir o trabalho manual de pesquisa.

### Separação entre IA e regras de negócio

A inteligência artificial auxilia na interpretação, extração e organização de informações.

Os cálculos financeiros e as regras críticas de negócio permanecem sob responsabilidade do código convencional, utilizando operações determinísticas.

Essa separação busca combinar a flexibilidade da inteligência artificial com a previsibilidade do software tradicional.

Os dados interpretados devem ser conferidos antes da confirmação de uma operação.

### AI Gateway

Durante a evolução do projeto, também foi explorada uma arquitetura de gateway de inteligência artificial utilizando FastAPI.

Essa iniciativa busca desacoplar a integração com modelos de linguagem da aplicação desktop, facilitando a manutenção e a evolução dos serviços.

Parte dessa arquitetura foi desenvolvida experimentalmente, não representando necessariamente todos os recursos disponíveis na versão pública.

---

## Infraestrutura em nuvem

Além da persistência local, o BetPilot possui integração com uma infraestrutura remota para disponibilizar funcionalidades colaborativas e serviços externos.

A arquitetura combina:

- Serviços de backend desenvolvidos com FastAPI.
- Hospedagem em nuvem utilizando Render.
- Persistência remota em PostgreSQL.
- Comunicação por APIs REST.
- Integração com provedores externos.
- Sincronização periódica de informações.
- Gerenciamento de configurações por variáveis de ambiente.

### Grupo PA — Módulo colaborativo

O Grupo PA é um recurso de colaboração entre usuários do BetPilot.

A funcionalidade permite criar grupos, ingressar por códigos de convite e compartilhar informações e confirmações de operações entre participantes.

O desenvolvimento do módulo envolve:

- Criação e gerenciamento de grupos.
- Identificação de usuários.
- Controle de participação.
- Compartilhamento de informações.
- Persistência remota de dados.
- Sincronização periódica por polling.
- Prevenção de confirmações duplicadas.

Esse módulo representa uma aplicação prática de conceitos de comunicação cliente-servidor, sistemas distribuídos e persistência em nuvem.

---

## Arquitetura do software

O BetPilot utiliza uma organização em camadas, separando a interface gráfica, as regras de negócio, a persistência e as integrações externas.

```mermaid
flowchart TD
    UI["BetPilot Desktop - Python / CustomTkinter"]

    UI --> S["Services - Regras de negócio"]
    S --> R["Repositories - Acesso aos dados"]
    R --> ORM["SQLAlchemy"]
    ORM --> LOCAL[("SQLite - Banco local")]

    UI --> API["Gateway / Backend - FastAPI"]
    API --> CLOUD["Infraestrutura - Render"]
    CLOUD --> REMOTE[("PostgreSQL - Banco remoto")]

    API --> AI["Serviços de inteligência artificial"]
    API --> EXT["Provedores de dados esportivos"]
    CLOUD --> GROUP["Grupo PA - Colaboração"]
```

*Representação conceitual dos principais componentes e integrações do projeto.*

### Organização em camadas

| Camada | Responsabilidade |
| --- | --- |
| Interface | Interação com o usuário e apresentação das informações |
| Services | Regras de negócio, cálculos e validações |
| Repositories | Abstração e organização do acesso aos dados |
| Models | Representação das entidades e relacionamentos |
| Persistência | Armazenamento e recuperação de informações |
| Integrações | Comunicação com APIs, IA e serviços remotos |

Essa organização busca reduzir o acoplamento entre componentes, facilitar a manutenção e permitir a evolução incremental das funcionalidades.

---

## Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| Python | Desenvolvimento da aplicação e lógica de negócio |
| CustomTkinter | Interface gráfica desktop |
| SQLAlchemy | Mapeamento objeto-relacional e persistência |
| SQLite | Banco de dados local |
| PostgreSQL | Banco de dados remoto |
| FastAPI | Backend e integrações de serviços |
| Render | Hospedagem em nuvem |
| APIs REST | Comunicação entre sistemas |
| IA multimodal | Interpretação de imagens |
| IA generativa | Pesquisa, organização e desenvolvimento assistido |
| Pytest | Testes automatizados |
| Git | Controle de versão |
| GitHub Releases | Distribuição e histórico de versões |

---

## Desafios de engenharia

O desenvolvimento do BetPilot envolve desafios técnicos que vão além da implementação de interfaces gráficas.

Entre os principais estão:

- Integridade e atomicidade das operações financeiras.
- Consistência e confiabilidade dos cálculos.
- Prevenção de lançamentos duplicados.
- Organização de regras de negócio.
- Modelagem de bancos de dados relacionais.
- Integração entre persistência local e serviços remotos.
- Sincronização de informações entre usuários.
- Comunicação com APIs externas.
- Tratamento de falhas e exceções.
- Compatibilidade de dados entre versões.
- Integração responsável de inteligência artificial.
- Testes automatizados e prevenção de regressões.

---

## Qualidade e testes automatizados

O projeto adota testes automatizados como parte do processo de desenvolvimento e manutenção.

### Resultados da versão 2.4.1

Publicada em 29/11/2026.

| Indicador | Resultado reportado |
| --- | ---: |
| Testes automatizados | 666 |
| Testes aprovados | 657 |
| Testes ignorados | 9 |
| Falhas ou erros | 0 |

Fonte: [Notas de lançamento da versão 2.4.1](https://github.com/wander3251/BetPilot-Releases/releases/tag/v2.4.1).

Os resultados correspondem à execução registrada naquela versão e não representam garantia de ausência de defeitos.

O processo de desenvolvimento contempla:

- Testes de regras de negócio.
- Validação de cálculos.
- Verificação de consistência dos dados.
- Testes de regressão.
- Tratamento de cenários excepcionais.
- Compatibilidade com bases de dados anteriores.

---

## Desenvolvimento assistido por inteligência artificial

O BetPilot também representa uma experiência prática de engenharia de software assistida por IA.

Ferramentas como ChatGPT e Codex são utilizadas como apoio durante diferentes etapas do desenvolvimento:

- Levantamento de requisitos.
- Planejamento de funcionalidades.
- Análise de alternativas arquiteturais.
- Implementação e revisão de código.
- Investigação de problemas técnicos.
- Elaboração de testes automatizados.
- Refatoração.
- Documentação e manutenção.

O uso da inteligência artificial é acompanhado de análise crítica, validação das sugestões, execução de testes e revisão das decisões técnicas.

A IA atua como ferramenta de produtividade e aprendizado, mantendo a responsabilidade pelas decisões e pela qualidade das entregas com o desenvolvedor.

---

## Segurança e integridade dos dados

A preservação das informações é uma preocupação constante na evolução do projeto.

O BetPilot possui recursos relacionados a:

- Criação de backups.
- Restauração de bases de dados.
- Arquivamento de informações.
- Preservação de dados durante atualizações.
- Proteção contra duplicidade de lançamentos.
- Separação entre informações financeiras locais e recursos colaborativos.
- Tratamento de falhas em operações críticas.
- Gerenciamento de configurações de serviços externos.

---

## Distribuição e versionamento

Este repositório público é destinado à distribuição dos instaladores e à documentação das versões do BetPilot.

O código-fonte da aplicação é mantido em um repositório privado.

O histórico de lançamentos registra a evolução do produto, incluindo novas funcionalidades, correções, melhorias de usabilidade e estabilidade.

**Versão pública atual:** 2.4.1.

[Consultar histórico de versões](https://github.com/wander3251/BetPilot-Releases/releases)

O BetPilot é uma ferramenta de organização e controle de informações e não garante resultados financeiros.

---

## Desenvolvedor

**Wanderson Campos Soares**

Bacharel em Ciência e Tecnologia e graduando em Engenharia da Computação pela Universidade Federal do Maranhão (UFMA).

Interesses profissionais:

- Engenharia de Software.
- Inteligência Artificial.
- Sistemas Distribuídos.
- Banco de Dados.
- Automação de processos.
- Desenvolvimento de soluções tecnológicas.

[GitHub](https://github.com/wander3251) | [LinkedIn](https://www.linkedin.com/in/wandersoncampossoares/)
