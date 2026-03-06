# AgendaCerta

AgendaCerta é uma aplicação fullstack para gestão de agendamentos de pequenos negócios, com foco em reduzir faltas, organizar atendimentos e facilitar o preenchimento de horários vagos.

A proposta do sistema é ajudar profissionais e estabelecimentos que ainda controlam agenda por WhatsApp, planilhas ou anotações manuais, centralizando o processo de marcação, confirmação e acompanhamento de atendimentos.

## Problema

Muitos pequenos negócios enfrentam dificuldades para organizar seus atendimentos no dia a dia. Entre os principais problemas estão:

- agendamentos espalhados em conversas de WhatsApp
- esquecimentos e faltas de clientes
- remarcações desorganizadas
- horários vagos não reaproveitados
- dificuldade para acompanhar a agenda do dia

## Solução

O AgendaCerta foi desenvolvido para centralizar a rotina de agendamentos em uma única plataforma, permitindo:

- cadastro de serviços
- cadastro de clientes
- criação de agendamentos
- controle de status do atendimento
- confirmação de presença
- remarcação e cancelamento
- visualização da agenda
- gerenciamento de fila de espera para horários vagos

## Funcionalidades

### MVP
- Cadastro de clientes
- Cadastro de serviços
- Cadastro de agendamentos
- Listagem de agenda
- Atualização de status do atendimento
- Cancelamento e remarcação
- Dashboard com resumo diário

### Funcionalidades planejadas
- Autenticação com JWT
- Link público para agendamento
- Lembretes automáticos
- Integração com WhatsApp ou e-mail
- Relatórios de comparecimento
- Multiusuário por estabelecimento

## Tecnologias utilizadas

### Backend
- .NET / ASP.NET Core Web API
- Entity Framework Core
- SQLite ou PostgreSQL
- Swagger

### Frontend
- React
- Vite
- Axios
- React Router
- CSS / Tailwind

## Arquitetura

O projeto foi dividido em duas aplicações:

- **backend**: API responsável pelas regras de negócio, persistência e endpoints REST
- **frontend**: interface web para gerenciamento da agenda e visualização dos dados

## Regras de negócio

- Um agendamento deve possuir cliente, serviço, data, horário e status
- Os status possíveis podem ser: `Agendado`, `Confirmado`, `Concluído`, `Cancelado`
- Um horário cancelado pode ser reaproveitado
- Cada serviço possui uma duração definida
- O dashboard deve exibir informações resumidas da agenda do dia

## Objetivo do projeto

Este projeto foi desenvolvido com fins de estudo e portfólio, com o objetivo de praticar desenvolvimento fullstack utilizando .NET e React em um problema de negócio real.

Além do CRUD básico, a proposta é demonstrar:

- construção de API REST
- integração frontend e backend
- organização de regras de negócio
- modelagem de dados
- componentização no frontend
- experiência voltada para um cenário real de mercado

## Como executar o projeto

### Backend
```bash
cd backend
dotnet restore
dotnet run
