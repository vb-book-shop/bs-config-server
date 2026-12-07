# bs-config-server

**Spring Cloud Config Server for BookStore Microservices**  
*The centralized configuration management server that aggregates, versions, and distributes configuration properties to all BookStore microservices.*

---

## 🎯 Purpose

In a distributed microservices architecture, managing configuration across multiple environments and services is critical. 

The `bs-config-server` acts as the central hub for configuration management. It pulls configuration files from the **[bs-config-repo](https://github.com/vb-book-shop/bs-config-repo)** (Git backend) and exposes them via a REST API. This allows microservices to fetch their configurations at startup and dynamically refresh them at runtime without requiring redeployments.

---

## 🛠 Tech Stack

- **Java 25**
- **Spring Boot 4.2.0**
- **Spring Cloud 2026.0.0**
- **Spring Cloud Config Server**
- **Spring Boot Actuator** (For monitoring and config refresh)
- **Maven**
