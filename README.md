# ![Digital Wallet POC](https://img.shields.io/badge/Digital%20Wallet-POC-blue) Digital Wallet POC

> Prova de conceito de **carteira digital e transferências Pix**, baseada em **event-driven architecture**, BaaS e observabilidade.

---

## 🚀 Visão Geral

Digital Wallet POC é uma **prova de conceito de plataforma financeira digital**, simulando funcionalidades típicas de fintechs:

* Cadastro de usuários e chaves Pix
* Solicitação e processamento de transferências assíncronas
* Dead Letter Queue (DLQ) para mensagens com falha
* Observabilidade integrada com logs e tracing

Arquitetura baseada em **.NET + MediatR + Kafka**, com **event-driven patterns** e endpoints REST.

---

## 🧩 Funcionalidades Principais

| Funcionalidade        | Evento                                           | DLQ                      |
| --------------------- | ------------------------------------------------ | ------------------------ |
| Cadastro de usuário   | `USER_CREATED`                                   | `USER_CREATED_DLQ`       |
| Registro de chave Pix | `PIX_KEY_REGISTERED`                             | `PIX_KEY_REGISTERED_DLQ` |
| Transferência Pix     | `PIX_TRANSFER_REQUEST`                           | `PIX_TRANSFER_DLQ`       |
| Status transferência  | `PIX_TRANSFER_COMPLETED` / `PIX_TRANSFER_FAILED` | —                        |

**Observabilidade:** logs de request/response e CorrelationId para tracing.

---

## 🏗️ Arquitetura

```
[API .NET] --> [Kafka: PIX_TRANSFER_REQUEST] --> [Worker/Consumer] --> [Kafka: PIX_TRANSFER_COMPLETED / FAILED]
                      |
                      +--> [Kafka DLQ: PIX_TRANSFER_DLQ]
```

* API REST (.NET) → expõe endpoints
* Kafka → transporte assíncrono de eventos
* Workers → processam transferências e publicam eventos de resposta
* DLQ → mensagens com erro são armazenadas e reprocessadas

---

## 🔧 Tecnologias

* **Backend:** .NET 8 + MediatR
* **Mensageria:** Kafka (event-driven)
* **Banco de Dados:** PostgreSQL / SQL Server
* **Observabilidade:** Datadog (logs e tracing)
* **Outros:** Docker e Docker Compose para ambiente local

---

## ⚡ Endpoints

| Endpoint     | Método | Evento disparado       |
| ------------ | ------ | ---------------------- |
| `/users`     | POST   | `USER_CREATED`         |
| `/pix-keys`  | POST   | `PIX_KEY_REGISTERED`   |
| `/transfers` | POST   | `PIX_TRANSFER_REQUEST` |

---

## 🐳 Rodando com Docker + Kafka

1. Clonar o repositório

```bash
git clone https://github.com/galileoeduardo/digital-wallet-poc.git
cd digital-wallet-poc
```

2. Subir serviços com Docker Compose

```bash
docker-compose up -d
```

3. Rodar API e Worker

```bash
dotnet run --project DigitalWallet.API
dotnet run --project DigitalWallet.Worker
```

---

## 🧪 Próximos Passos

* Adicionar autenticação JWT
* Integração com **sandbox BaaS real** (Celcoin / Dock)
* Dashboards e alertas em Datadog
* Testes unitários e integração completa
* Observabilidade avançada com tracing distribuído

---

## 📚 Referências

* [Celcoin API](https://www.celcoin.com.br)
* [Docker](https://www.docker.com)
* [Kafka](https://kafka.apache.org)
* [MediatR](https://github.com/jbogard/MediatR)

---
