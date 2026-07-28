# ADR 0001: Use RabbitMQ for Asynchronous Payment Processing

**Date:** 2026-07-24
**Status:** Accepted

## Context
The Payment Switch needs to handle high throughput (up to 5,000 TPS) during peak hours. Synchronous processing blocks HTTP threads, leading to timeouts and degraded user experience. We need a message broker to decouple request ingestion from actual processing.

## Options Considered
1. **Kafka:** High throughput, event sourcing capabilities, but high operational complexity and no native dead-letter queue (DLQ) routing.
2. **RabbitMQ:** Excellent routing capabilities, native DLQs, low latency, easy to host and manage.
3. **Azure Service Bus:** Fully managed, but locks us into Azure (we require multi-cloud capabilities).

## Decision
We will use **RabbitMQ**. 
In our specific use case, complex routing (topic exchanges) and immediate Dead Lettering for failed transactions are more critical than infinite event retention (which Kafka provides). Transactions are point-in-time commands, not an event stream that needs replaying.

## Consequences
- **Positive:** API response times will drop to <50ms (just acknowledging the message). Robust failure handling via DLQs.
- **Negative:** We need to manage RabbitMQ clusters and ensure high availability (HA) policies are correctly configured.
