# PayGate — Backend engineering case study

> A local engineering prototype using simulated payments, not a regulated payment service or an integration with real funds.

## Problem

Payment processing must distinguish a retry from a new transaction, persist state across failures and handle asynchronous delivery without assuming that a message arrives exactly once.

## Architecture and decisions

PayGate explores these concerns using Java 21, Spring Boot, PostgreSQL, Flyway, Kafka and Resilience4j.

- **Idempotency:** request keys and consumer deduplication.
- **Transactional outbox:** application state and pending events are persisted before asynchronous publication. Delivery is at least once; consumers deduplicate.
- **Failure isolation:** a relay failure for one event does not stop the remainder of the batch.
- **Concurrency:** simulation configuration updates are atomic; invalid values and malformed identifiers are rejected.
- **Observability:** local Prometheus, Grafana and Zipkin services. Demo controls are disabled by default; the local demonstration explicitly opts in.

## Verification

The [validated CI run](https://github.com/luizhenriqmatos/PayGate/actions/runs/52591163163) completed successfully:

- 106 unit tests.
- 21 integration tests with PostgreSQL and Kafka.
- 13 strict Compose E2E checks.
- Operations-panel stub test, landing build and configured coverage gates.

[Source](https://github.com/luizhenriqmatos/PayGate/tree/db108736c69203da5a607a8566e81a62ad010015) · [Architecture decision record](https://github.com/luizhenriqmatos/PayGate/blob/main/docs/ADR-001.md) · [Reproduction instructions](https://github.com/luizhenriqmatos/PayGate#reproduce-the-verification)

No measured throughput, service uptime, coverage percentage, production reliability or real-world revenue is claimed. Production would require authentication, authorization, provider reconciliation, independent failure domains and further security and operational work.

## Contribution and learning

This project is part of my backend engineering portfolio. AI-assisted implementation and verification support the project; I am deepening my understanding of transaction boundaries, idempotency, asynchronous delivery and failure recovery so I can explain and reproduce the system independently.
