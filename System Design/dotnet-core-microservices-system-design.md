# System Design in .NET Core Microservices

Designing a microservices architecture in .NET (formerly .NET Core) involves decomposing a system into small, independently deployable services built on ASP.NET Core, supported by cloud-native orchestration, messaging, and resilience patterns.

## 1. Core System Design Principles

### Levels of Design
* **High-Level Design (HLD):** Focuses on the macroscopic blueprint, including major services, load balancers, databases, caches, and request flow.
* **Low-Level Design (LLD):** Zooms into internal component details, covering class structures, database schemas, API contracts, and data structures.

### Essential Building Blocks
* **Networking & Traffic Management:** DNS, Content Delivery Networks (CDNs), API Gateways, and Load Balancers distribute incoming requests evenly and securely.
* **Compute & Architecture:** Monolithic vs. microservices architectures, serverless functions, and stateless application servers handle business logic.
* **Data Storage & Caching:** Relational (SQL) and NoSQL databases, data replication, sharding, and in-memory caches (e.g., Redis) manage persistent and fast-access data.
* **Asynchronous Processing:** Message queues and event-driven brokers (e.g., Kafka, RabbitMQ) decouple heavy tasks to keep systems responsive.

### Key Qualities & Trade-Offs
* **Scalability & Performance:** Balancing vertical vs. horizontal scaling while optimizing latency and throughput.
* **Reliability & Availability:** Eliminating single points of failure using redundancy and replication.
* **Consistency Models:** Navigating distributed system trade-offs governed by the CAP Theorem (Consistency, Availability, Partition Tolerance).

---

## 2. API Gateway & Routing

Instead of exposing internal services directly to clients, requests enter through a single entry point:

* **YARP (Yet Another Reverse Proxy):** Microsoft's high-performance reverse proxy library built directly on ASP.NET Core for routing, load balancing, and rate limiting.
* **Ocelot:** A lightweight open-source .NET API Gateway for straightforward routing, authentication, and request aggregation.
* **Backend for Frontend (BFF):** Tailored gateways for specific client types (e.g., mobile vs. web) to minimize payload sizes and chatty network calls.

---

## 3. Inter-Service Communication

Services communicate across network boundaries while avoiding tight coupling:

* **Synchronous (REST & gRPC):**
  * **REST:** ASP.NET Core Minimal APIs or Controllers for external client-facing APIs.
  * **gRPC:** HTTP/2 with Protocol Buffers for high-performance, strongly typed internal service-to-service communication.
* **Asynchronous (Event-Driven):**
  * **Message Brokers:** RabbitMQ, Apache Kafka, or Azure Service Bus for decoupling workflows.
  * **MassTransit:** Open-source distributed application framework for .NET that abstracts message brokers and simplifies pub/sub, retries, and sagas.

---

## 4. Data Management & Internal Patterns

Each microservice owns its data to remain independently deployable:

* **Database-per-Service:** Pairing each service with an appropriate data store via Entity Framework Core or Dapper (e.g., PostgreSQL/SQL Server for transactional orders, MongoDB for product catalogs, Redis for distributed caching).
* **CQRS & Clean Architecture:** Separating read and write operations (often using MediatR) alongside Domain-Driven Design (DDD) for complex domains, or Vertical Slice Architecture for simpler CRUD services.
* **Distributed Transactions (Saga Pattern):** Maintaining eventual consistency across multiple databases using orchestrated or choreographed sagas rather than two-phase commits.
* **Transactional Outbox Pattern:** Ensuring reliable event publishing by persisting database changes and outgoing integration events within the same local transaction.

---

## 5. Resilience, Orchestration & Observability

Distributed systems require built-in fault tolerance and end-to-end visibility:

* **Resilience (`Microsoft.Extensions.Http.Resilience`):** Built on Polly, providing standard pipelines for retries with exponential backoff, circuit breakers, timeouts, and rate limiting.
* **Local Orchestration (.NET Aspire):** Cloud-native stack simplifying local development by wiring up service discovery, containers (Redis, PostgreSQL, RabbitMQ), and telemetry in a C# `AppHost` project.
* **Observability (OpenTelemetry):** Native .NET integration exporting distributed traces, metrics, and structured logs across service boundaries to tools such as Jaeger, Prometheus, Grafana, or the .NET Aspire Dashboard.
* **Deployment:** Containerizing services with multi-stage Dockerfiles or built-in .NET container publishing, deployed to Kubernetes (AKS) or Azure Container Apps.
