# Container Diagram: Payment Switch

```mermaid
C4Container
    title Container diagram for Payment Switch
    
    Person(customer, "Customer", "Initiates payments")
    
    System_Boundary(c1, "Payment Switch") {
        Container(api_gw, "API Gateway", "Ocelot / Envoy", "Handles routing, rate limiting, and auth.")
        Container(payment_api, "Payment API", ".NET 10 Web API", "Accepts and validates payment requests.")
        Container(router_worker, "Routing Engine", ".NET Worker", "Determines best route based on rules and costs.")
        
        ContainerDb(cache, "Distributed Cache", "Redis", "Caches routing rules and idempotency keys.")
        ContainerQueue(msg_bus, "Message Bus", "RabbitMQ", "Asynchronous transaction queue.")
        ContainerDb(db, "Transaction Database", "PostgreSQL", "Stores transaction state and audit logs.")
    }
    
    Rel(customer, api_gw, "Makes API calls", "JSON/HTTPS")
    Rel(api_gw, payment_api, "Routes to", "gRPC/HTTP")
    Rel(payment_api, cache, "Checks idempotency", "Redis Protocol")
    Rel(payment_api, msg_bus, "Publishes 'PaymentRequested' event", "AMQP")
    Rel(msg_bus, router_worker, "Consumes events", "AMQP")
    Rel(router_worker, db, "Updates state", "EF Core / SQL")
```
