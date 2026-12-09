
# BetPilot

Aplicação desktop para organização e controle de operações no contexto de apostas esportivas.

**Python | SQLAlchemy | SQLite | CustomTkinter | Git**

[Versão 2.4.1](https://github.com/wander3251/BetPilot-Releases/releases/tag/v2.4.1) · [Histórico de versões](https://github.com/wander3251/BetPilot-Releases/releases)

## Sobre o projeto

O BetPilot é um projeto autoral de engenharia de software criado para centralizar registros de operações, cálculos e movimentações financeiras em uma aplicação desktop.

Seu desenvolvimento tem como foco a automação de tarefas, a integridade dos dados, a confiabilidade dos cálculos e a experiência do usuário.

## Principais funcionalidades

- Cadastro e gerenciamento de operações e contas.
- Controle de movimentações financeiras.
- Motor de cálculos baseado em regras de negócio.
- Dashboard de acompanhamento de informações.
- Gerenciamento, arquivamento e restauração de bases de dados.
- Proteção contra duplicidade de lançamentos financeiros.
- Distribuição de atualizações por instaladores para Windows.

## Arquitetura do software

O projeto adota uma arquitetura em camadas, separando a interface gráfica, as regras de negócio e a persistência dos dados.

```mermaid
flowchart TD
    A["Interface gráfica"] --> B["Services - Regras de negócio"]
    B --> C["Repositories - Acesso aos dados"]
    C --> D["SQLAlchemy - ORM"]
    D --> E[("SQLite")]
```

Essa organização busca facilitar a manutenção, a evolução das funcionalidades e a realização de testes.

### Desafios de engenharia

- Integridade e atomicidade das operações financeiras.
- Consistência dos cálculos.
- Prevenção de registros duplicados.
- Compatibilidade de dados entre versões.
- Tratamento de falhas e exceções.
- Testes automatizados e prevenção de regressões.

## Inteligência artificial

O BetPilot também representa uma experiência prática de desenvolvimento de software assistido por inteligência artificial.

Ferramentas como ChatGPT e Codex são utilizadas como apoio para:

- Planejamento de funcionalidades e decisões arquiteturais.
- Investigação de problemas técnicos.
- Implementação e revisão de código.
- Elaboração de testes automatizados.
- Refatoração e manutenção do sistema.

As sugestões geradas por IA são analisadas e validadas antes de serem incorporadas ao projeto.

Também foi explorado experimentalmente um AI Gateway utilizando FastAPI, com o objetivo de separar a integração com modelos de linguagem da aplicação desktop.

Os cálculos financeiros e as regras de negócio permanecem sob responsabilidade de funções e validações implementadas em código.

## Qualidade e testes

Resultados reportados nas notas de lançamento da versão 2.4.1, publicada em 29/11/2026:

| Indicador | Resultado |
| --- | ---: |
| Testes automatizados | 666 |
| Testes aprovados | 657 |
| Testes ignorados | 9 |
| Falhas ou erros reportados | 0 |

O desenvolvimento segue um processo incremental, com correções, melhorias de usabilidade, testes e preocupação com a preservação dos dados existentes.

## Distribuição e versionamento

Este repositório é destinado à distribuição pública dos instaladores e ao histórico de atualizações do BetPilot.

O código-fonte da aplicação é mantido em um repositório privado.

[Consultar versões disponíveis](https://github.com/wander3251/BetPilot-Releases/releases)

O BetPilot é uma ferramenta de organização e controle e não garante resultados financeiros.

## Desenvolvedor

**Wanderson Campos Soares**

Bacharel em Ciência e Tecnologia e graduando em Engenharia da Computação pela Universidade Federal do Maranhão (UFMA).

[GitHub](https://github.com/wander3251) · [LinkedIn](https://www.linkedin.com/in/wandersoncampossoares/)
