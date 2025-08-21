# 🛰️ Service Discovery

Este projeto faz parte de uma arquitetura baseada em **Microsserviços** e tem como objetivo centralizar o registro e descoberta de serviços utilizando o **Eureka Server** do **Spring Cloud**.

---

## 📌 Tecnologias utilizadas
- **Java 17+**
- **Spring Boot**
- **Spring Cloud Eureka Server**
- **Spring Web**
- **Gradle**

---

## ⚙️ Funcionalidades
- Registro de microsserviços automaticamente no Eureka Server.
- Descoberta de serviços entre microsserviços registrados.
- Dashboard Web do Eureka acessível pelo navegador.
- Suporte a múltiplos microsserviços (ex: Product Catalog, Shopping Cart, etc).

---

## 🚀 Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/Vitor192/Service-Discovery.git

   🛠️ Configuração

No arquivo application.yml, o Eureka está configurado como server:

yaml 

server:
  port: 8761

spring:
  application:
    name: service-discovery

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false

