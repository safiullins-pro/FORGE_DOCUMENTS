# Microservices Architecture

## ЧТО:
Архитектурный стиль, где приложение состоит из множества небольших, независимых сервисов, каждый выполняющий одну бизнес-задачу.

## КТО использует:
- **Netflix** → Eureka, Hystrix
- **Uber** → Cadence workflow engine
- **Amazon** → 200+ микросервисов
- **Google** → gRPC

## ПОЧЕМУ:

### Преимущества:
- ✅ Independent scaling - масштабируй только нужный сервис
- ✅ Technology diversity - каждый сервис может использовать свой стек
- ✅ Fault isolation - падение одного не сваливает всё
- ✅ Easy deployment - CI/CD отдельного сервиса
- ✅ Team ownership - каждой команде свой сервис

### Недостатки:
- ❌ Network latency - больше network calls
- ❌ Distributed complexity - hard to debug
- ❌ Data consistency - eventual consistency challenges
- ❌ Operational overhead - нужен мониторинг ВСЕГО

## ЗАЧЕМ:
Когда система растет > 50-100 разработчиков и > 1000 RPS. До этого - монолит проще.

## КАК:

### Service Boundary Decisions:

**По доменам (DDD - Domain-Driven Design):**
- Orders Service (управляет заказами)
- Payments Service (управляет платежами)
- Inventory Service (управляет складом)
- Users Service (управляет пользователями)

**По командам (Team Topology):**
- Team A → Orders + Inventory
- Team B → Payments + Users
- Team C → Analytics + Notifications

**По функциям (Functional Decomposition):**
- Read Service (для queries)
- Write Service (для commands)
- Cache Service
- Search Service


## КУДА:
- **Применяется:** Netflix, Amazon, Uber, Google, Facebook
- **Tech Stack:** Docker + Kubernetes, gRPC, Service Mesh (Istio)
- **Monitoring:** Distributed tracing (Jaeger), metrics (Prometheus)

## Communication Patterns:

**Sync:** REST, gRPC  
**Async:** RabbitMQ, Kafka, AWS SQS  
**Service Discovery:** Consul, Eureka, Kubernetes DNS  
**Load Balancing:** NGINX, HAProxy, Kubernetes Services

## Challenges & Solutions:

### Challenge: Network calls latency
**Solution:** Circuit breaker (Hystrix), Caching, Async

### Challenge: Distributed transactions
**Solution:** Saga pattern (Choreography/Orchestration)

### Challenge: Data consistency
**Solution:** Event sourcing, eventual consistency

### Challenge: Debugging
**Solution:** Distributed tracing (Jaeger, Zipkin)

---

**Reference:** Used in LOVABLE_GEN_2.0 for multi-agent architecture
