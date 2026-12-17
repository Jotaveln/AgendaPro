# AgendaPro

**Sistema de gerenciamento de agendamentos para empresas e profissionais.**

O AgendaPro é uma aplicação em desenvolvimento que tem como objetivo oferecer uma solução genérica para gerenciamento de agendamentos, permitindo que empresas organizem seus serviços, profissionais, horários de funcionamento e reservas.

O projeto está sendo desenvolvido com foco em boas práticas de programação, arquitetura de software, regras de negócio, integridade de dados e qualidade de código.

## Objetivos do projeto

- Desenvolver uma API REST organizada e escalável.
- Aplicar os princípios da Clean Architecture.
- Implementar autenticação e autorização de usuários.
- Desenvolver regras de negócio para gerenciamento de horários.
- Garantir a disponibilidade de profissionais e serviços.
- Prevenir conflitos e sobreposição de agendamentos.
- Aplicar testes automatizados para validar as funcionalidades.
- Utilizar boas práticas de segurança e persistência de dados.

## Tecnologias

As tecnologias previstas para o desenvolvimento são:

| Tecnologia             | Utilização                  |
| ---------------------- | --------------------------- |
| C#                     | Linguagem principal         |
| .NET 10 / ASP.NET Core | Desenvolvimento da API      |
| Entity Framework Core  | ORM e persistência de dados |
| PostgreSQL             | Banco de dados              |
| ASP.NET Core Identity  | Gerenciamento de usuários   |
| JWT                    | Autenticação                |
| xUnit                  | Testes automatizados        |
| Swagger / OpenAPI      | Documentação da API         |
| Docker                 | Containerização             |
| Git e GitHub           | Versionamento               |

**Frontend planejado:** React + TypeScript.

## Funcionalidades planejadas

- [ ] Cadastro e autenticação de usuários.
- [ ] Cadastro e gerenciamento de empresas.
- [ ] Gerenciamento de membros e permissões por empresa.
- [ ] Cadastro e gerenciamento de serviços.
- [ ] Cadastro e gerenciamento de profissionais.
- [ ] Associação de profissionais aos serviços oferecidos.
- [ ] Configuração de horários de funcionamento.
- [ ] Gerenciamento de intervalos e bloqueios de agenda.
- [ ] Consulta de horários disponíveis.
- [ ] Criação e gerenciamento de agendamentos.
- [ ] Cancelamento de agendamentos.
- [ ] Prevenção de conflitos de horários.
- [ ] Histórico de alterações dos agendamentos.
- [ ] Testes unitários e de integração.

## Arquitetura

O Back-End será organizado utilizando **Clean Architecture**, com separação de responsabilidades entre as seguintes camadas:

```text
AgendaPro
├── AgendaPro.Domain
├── AgendaPro.Application
├── AgendaPro.Infrastructure
└── AgendaPro.API
```

A arquitetura busca manter as regras de negócio independentes de detalhes de infraestrutura, facilitando manutenção, testes e evolução do sistema.

## Banco de dados

O PostgreSQL será utilizado para armazenar os dados da aplicação.

A modelagem prevê entidades relacionadas a:

- Usuários e empresas.
- Membros e permissões.
- Serviços e profissionais.
- Horários de funcionamento.
- Intervalos e bloqueios de agenda.
- Agendamentos e histórico de alterações.

## Regras de negócio

Um dos principais focos do projeto é garantir a consistência dos agendamentos.

Entre as regras previstas estão:

- Um agendamento deve respeitar a disponibilidade da empresa e do profissional.
- Um profissional só pode realizar serviços aos quais esteja associado.
- Não devem existir agendamentos conflitantes para o mesmo profissional.
- Os horários devem respeitar a duração do serviço.
- Agendamentos cancelados não devem continuar bloqueando a agenda.
- Os dados de uma empresa devem ser isolados dos dados de outras empresas.
- Alterações nos serviços não devem modificar informações históricas de agendamentos já realizados.

## Status do projeto

\<details>
\<summary>Em desenvolvimento\</summary>

O projeto está na etapa de planejamento técnico e preparação da estrutura inicial.

As funcionalidades serão implementadas gradualmente, começando pelo Back-End e evoluindo posteriormente para o Front-End.

\</details>

## Autor

Desenvolvido como projeto de estudo e portfólio, com foco em desenvolvimento Back-End, arquitetura de software e construção de aplicações utilizando C# e .NET.
