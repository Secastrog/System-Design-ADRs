# System Context: High-Traffic Payment Switch

This diagram illustrates the high-level context of the Payment Switch system.

```mermaid
C4Context
    title System Context diagram for Payment Switch
    
    Person(customer, "Customer", "A customer with a bank account or credit card.")
    
    System(payment_switch, "Payment Switch", "Processes and routes payment transactions in real-time.")
    
    System_Ext(bank_a, "Core Banking A", "External banking system.")
    System_Ext(bank_b, "Core Banking B", "External banking system.")
    System_Ext(fraud_system, "Fraud Detection API", "Third-party fraud scoring system.")
    
    Rel(customer, payment_switch, "Initiates payment", "HTTPS")
    Rel(payment_switch, fraud_system, "Scores transaction", "gRPC")
    Rel(payment_switch, bank_a, "Routes payment", "mTLS / REST")
    Rel(payment_switch, bank_b, "Routes payment", "mTLS / REST")
```
