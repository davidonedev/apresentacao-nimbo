# Nimbo

Sistema de agendamento online para comércios locais, como barbearias. O cliente reserva pelo celular, e o negócio administra agenda, equipe e serviços em um só lugar.

Atualmente o projeto está em um processo de testes e em constantes melhorias.

**Site:** https://nimbo-dusky.vercel.app

> Este repositório é a apresentação do projeto. O código-fonte é privado.

![Página inicial do Nimbo](imagens/pagina-inicial.png)

## Telas

As imagens do agendamento e do painel usam dados fictícios de demonstração.

### Agendamento pelo cliente

| 1. Serviço | 2. Data e horário | 3. Confirmação |
|---|---|---|
| ![Escolha do serviço](imagens/cliente-1-servicos.png) | ![Escolha de data e horário](imagens/cliente-2-horario.png) | ![Dados do cliente](imagens/cliente-3-dados.png) |

### Painel do estabelecimento

**Visão geral**

![Painel](imagens/dono-painel.png)

**Agenda da semana**

![Agenda](imagens/dono-agenda.png)

**Lista de agendamentos**

![Agendamentos](imagens/dono-agendamentos.png)

**Profissionais**

![Profissionais](imagens/dono-profissionais.png)

## O que o sistema faz

**Para o cliente**
- Agendamento online pelo link do estabelecimento, sem instalar aplicativo
- Confirmação pelo WhatsApp
- Consulta, cancelamento e remarcação dos próprios horários

**Para o dono do negócio**
- Agenda com aprovação de pedidos e alteração de horários
- Cadastro de serviços, profissionais e clientes
- Horário de almoço e bloqueios por profissional
- Painel com indicadores e faturamento
- Lembretes automáticos por WhatsApp

**Para a equipe e a plataforma**
- Área própria para cada profissional, com a agenda dele
- Área de administração da plataforma, com vários estabelecimentos isolados entre si

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, React Router, Recharts, Motion |
| Backend | Java 21, Spring Boot 3.3, Spring Security (JWT) |
| Banco de dados | PostgreSQL, com migrações Flyway |
| Testes | Vitest, JUnit, Testcontainers |
| Entrega | GitHub Actions, Docker, Vercel, Render, Supabase |

## Arquitetura em alto nível

```mermaid
flowchart LR
    C[Cliente, dono e profissional] --> F[Frontend React]
    F -->|API REST| B[Backend Spring Boot]
    B --> D[(PostgreSQL)]
    B --> W[WhatsApp]
```

## Práticas aplicadas

- Separação de dados entre estabelecimentos (multi-tenant)
- Acesso por papéis: plataforma, dono e profissional
- Limite de tentativas em rotas sensíveis
- Testes de integração com banco PostgreSQL real
- Integração contínua em cada pull request

## Autor

[davidonedev](https://github.com/davidonedev)
