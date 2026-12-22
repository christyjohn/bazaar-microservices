# Bazaar Microservices – E-Commerce Application

**Bazaar Microservices** is a microservices-based e-commerce application developed while following the Udemy course [Master Spring Boot Microservices with Kubernetes & Docker](https://www.udemy.com/course/java-spring-boot-microservices-with-spring-cloud-k8s-docker/) by [Faisal Memon (EmbarkX)](https://www.udemy.com/user/faisal-memon-3/).

The repository contains my code implementations, exercises, and learning outcomes as I work through the course. The project focuses on understanding how to design, develop, secure, communicate, containerize, and deploy independently deployable services using the Spring ecosystem and modern cloud-native technologies.

The objective is to build a practical understanding of microservices architecture and explore the engineering principles involved in developing distributed, scalable, resilient, and observable applications.

## Learning Resource

This project follows the Udemy course:

**[Master Spring Boot Microservices with Kubernetes & Docker](https://www.udemy.com/course/java-spring-boot-microservices-with-spring-cloud-k8s-docker/)**

- **Instructor:** [Faisal Memon (EmbarkX)](https://www.udemy.com/user/faisal-memon-3/)
- **Course focus:** Spring Boot, Microservices, Spring Cloud, Kafka, Docker, Kubernetes, and distributed application development.
- **Framework update:** The course description indicates an update to Spring Framework 7 and Spring Boot 4.

This is an independent learning repository and is not an official repository of the instructor or EmbarkX. Course-derived implementations are attributed accordingly.

## Project Scope

The course's e-commerce implementation provides an opportunity to explore the decomposition of an application into independently developed and deployed services.

The intended functional areas include:

- **Product Catalog Service** – Product information and catalog operations.
- **Authentication and Authorization** – User authentication and access control.
- **Order Management Service** – Order creation and management.
- **Payment Service** – Payment-related operations and integration.

The project also explores the infrastructure and architectural capabilities needed to operate these services as a distributed application.

## Technology Stack

The following technologies are covered by the course and form the learning scope of this repository. The actual implementation and versions will be documented as the project progresses.

### Backend Development

- Java
- Spring Framework
- Spring Boot
- Spring Web / REST APIs
- Spring Data JPA
- Hibernate
- PostgreSQL
- MongoDB

### Microservices and Distributed Systems

- Spring Cloud
- Spring Cloud Gateway
- Spring Cloud Config Server
- Netflix Eureka Service Discovery
- Inter-service communication
- Spring Cloud OpenFeign
- RestClient / RestTemplate
- Domain-driven design fundamentals
- Monolith-to-microservices decomposition

### Messaging and Event-Driven Architecture

- Apache Kafka
- Spring Cloud Stream
- Asynchronous communication
- Event-driven architecture
- RabbitMQ (where applicable to the course material)

### Security

- Spring Security
- Keycloak
- OAuth 2.0
- JWT
- Authorization Code Flow
- PKCE
- Client Credentials Flow
- Token and refresh-token strategies
- Secure configuration and encryption

### Containerization and Orchestration

- Docker
- Docker Compose
- Kubernetes
- Multi-container application deployment

### Observability and Resilience

- Spring Boot Actuator
- Micrometer
- Zipkin
- Distributed tracing
- Grafana
- Loki
- Resilience4j
- Circuit breakers
- Retries and rate limiting

### Testing and Quality

- Unit testing
- Integration testing
- API testing
- End-to-end testing

## Architecture and Engineering Focus

Beyond implementing individual services, this project is intended to explore the architectural concerns involved in building distributed systems:

- Identifying service boundaries and responsibilities.
- Managing independent service lifecycles.
- Designing REST APIs and service contracts.
- Choosing synchronous versus asynchronous communication.
- Managing distributed configuration and service discovery.
- Implementing authentication and authorization across services.
- Handling failures and service unavailability.
- Managing data across multiple services and databases.
- Implementing event-driven workflows.
- Containerizing and orchestrating services.
- Monitoring application health and distributed requests.
- Testing individual services and end-to-end workflows.

## Repository Structure

The repository will evolve as the course implementation progresses. The following is an indicative structure:

```text
bazaar-microservices/
├── services/
│   ├── product-service/
│   ├── auth-service/
│   ├── order-service/
│   └── payment-service/
│
├── infrastructure/
│   ├── api-gateway/
│   ├── config-server/
│   ├── discovery-server/
│   ├── keycloak/
│   ├── kafka/
│   ├── databases/
│   └── observability/
│
├── deployment/
│   ├── docker/
│   ├── kubernetes/
│   └── compose.yaml
│
├── docs/
│   ├── architecture/
│   ├── diagrams/
│   ├── api/
│   └── decisions/
│
├── .github/
│   └── workflows/
│
├── .gitignore
└── README.md
```

The final structure will reflect the actual services, infrastructure components, and deployment configurations implemented.

## Learning Objectives

Through this project, I aim to strengthen my understanding of:

1. Microservices architecture and service decomposition.
2. Spring Boot application development.
3. Distributed service communication and service discovery.
4. Event-driven architecture using Kafka.
5. API security using Spring Security, OAuth 2.0, JWT, and Keycloak.
6. Database integration with PostgreSQL and MongoDB.
7. Docker-based application packaging and deployment.
8. Kubernetes orchestration and service management.
9. Distributed tracing, metrics, logging, and observability.
10. Resilience patterns and failure management.
11. Automated testing of distributed applications.

## Future Exploration

After completing the core course implementation, this repository may be extended with independent experiments and improvements, such as:

- Deeper exploration of service boundaries and domain-driven design.
- Improved automated testing and test coverage.
- CI/CD pipelines.
- Performance and scalability experiments.
- Distributed transaction management and consistency patterns.
- Improved observability and operational dashboards.
- Architecture documentation and technical decision records.
- Additional resilience and security improvements.

Any independent extensions will be distinguished from the original course implementations.

## Related Project

**Bazaar – Full-Stack E-Commerce Application**

The companion project explores a conventional full-stack e-commerce application using Spring Boot and React.

This repository explores the microservices approach to building an e-commerce application, providing an opportunity to study distributed architecture and its associated engineering trade-offs.

## Acknowledgements

Special thanks to **[Faisal Memon (EmbarkX)](https://www.udemy.com/user/faisal-memon-3/)** for the course material and practical guidance.

- [Udemy Course – Master Spring Boot Microservices with Kubernetes & Docker](https://www.udemy.com/course/java-spring-boot-microservices-with-spring-cloud-k8s-docker/)
- [EmbarkX](https://embarkx.com/)

---

**Project:** Bazaar Microservices  
**Purpose:** Learning, experimentation, and portfolio development  
**Primary Learning Resource:** EmbarkX – Faisal Memon  
**Status:** In development