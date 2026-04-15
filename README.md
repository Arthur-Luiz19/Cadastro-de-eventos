# 🎟️ Cadastro de Eventos - Backend (Microservices)

> API RESTful para gestão de eventos desenvolvida com **Java** e **Spring Boot**, utilizando arquitetura de microsserviços com comunicação assíncrona e integração com serviço de e-mail via **Amazon SES**.

![Java](https://img.shields.io/badge/Java-17-orange?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-green?style=flat-square&logo=springboot)
![AWS SES](https://img.shields.io/badge/AWS-SES-orange?style=flat-square&logo=amazonses)

---

## 📋 Índice

- [📖 Sobre o Projeto](#-sobre-o-projeto)
- [🔗 Microsserviços e Integrações](#-microsserviços-e-integrações)
- [✨ Funcionalidades](#-funcionalidades)
- [💻 Tecnologias](#-tecnologias)
- [📋 Pré-requisitos](#-pré-requisitos)
- [🚀 Como Executar](#-como-executar)
- [📡 Endpoints da API](#-endpoints-da-api)
- [🔧 Configurações](#-configurações)
- [📁 Estrutura do Projeto](#-estrutura-do-projeto)
- [🧪 Testes](#-testes)
- [🤝 Contribuindo](#-contribuindo)
- [📄 Licença](#-licença)

---

## 📖 Sobre o Projeto

Backend de um sistema para **cadastro, gestão e participação em eventos**, desenvolvido com **Spring Boot 3** e **Java 17**. Implementa arquitetura de microsserviços com comunicação assíncrona e integração com serviço externo de e-mail via **Amazon SES** para notificações transacionais.

Ideal para ser consumido por frontends web/mobile ou outros microsserviços que necessitem de gestão de eventos escalável e resiliente.

---

## 🔗 Microsserviços e Integrações

Este serviço faz parte de um ecossistema de microsserviços. A tabela abaixo descreve a comunicação entre os serviços:

| Serviço | Responsabilidade | Comunicação | Link |
|---------|-----------------|-------------|------|
| **🎟️ Cadastro de Eventos** (este repositório) | Gestão de eventos, inscrições e regras de negócio | HTTP REST / Webhooks | `./` |
| **📧 Email Service** | Envio de e-mails transacionais via Amazon SES | HTTP REST (webhook) | [🔗 Email-service-uber](https://github.com/Arthur-Luiz19/Email-service-uber) |

### 🔄 Fluxo de Integração: Notificação de Inscrição


> 💡 **Vantagens desta arquitetura:**  
> • **Desacoplamento**: Falha no serviço de e-mail não impede a inscrição  
> • **Escalabilidade**: Cada serviço pode ser escalado independentemente  
> • **Manutenibilidade**: Tecnologias diferentes por serviço (Java/Spring)  
> • **Resiliência**: Retry, timeout e fallback nativos na comunicação entre serviços

---

## ✨ Funcionalidades

### 🎟️ Gestão de Eventos
- ✅ Cria e faz listagem de eventos

### 👥 Inscrições e Participantes
- ✅ Inscrição em eventos com validação de disponibilidade em tempo real

### 📧 Notificações Automáticas
- ✅ Webhook para serviço de e-mail com confirmação de inscrição
- ✅ Templates dinâmicos de e-mail com dados do evento e participante
- ✅ Tratamento de falhas na comunicação com retry exponencial

### 🔐 Segurança e Boas Práticas
- ✅ Validação de entrada com Bean Validation (@NotNull, @Email)
- ✅ Tratamento global de exceções com respostas padronizadas

---

## 💻 Tecnologias

| Categoria | Tecnologias |
|-----------|-------------|
| **Linguagem** | Java 17+ |
| **Framework** | Spring Boot 3.x |
| **Banco de Dados** | Spring Data JPA, Hibernate |
| **Comunicação** | REST, Webhooks, WebClient/RestTemplate |
| **Cloud** | Amazon SES (via serviço externo), AWS SDK |

---

## 📋 Pré-requisitos

- [Java 17 ou superior](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
- [Maven 3.8+](https://maven.apache.org/download.cgi)
- [PostgreSQL](https://www.postgresql.org/)
- [Docker](https://www.docker.com/) *(opcional, para ambiente isolado)*
- Serviço **Email-service-uber** rodando *(ou mock para desenvolvimento)*
- Conta AWS com permissões para **Amazon SES** *(via Email Service)*

---

## 🚀 Como Executar

### 1️⃣ Clone o repositório
```bash
git clone https://github.com/Arthur-Luiz19/Cadastro-de-eventos.git
cd Cadastro-de-eventos
