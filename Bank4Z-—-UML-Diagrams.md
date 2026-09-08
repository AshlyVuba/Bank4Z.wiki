# Bank4Z — UML Diagrams

## 1. Use Case Diagram

Shows the actors interacting with Bank4Z and the core use cases each one triggers.

```mermaid
flowchart LR
    User((User))
    Admin((Admin))
    FraudEngine((Fraud Engine))
    PayShap((External Payment Rail))

    User --> UC1([Register account])
    User --> UC2([Login])
    User --> UC3([View balance & history])
    User --> UC4([Transfer funds])
    User --> UC5([Receive notification])
    User --> UC6([Manage active sessions])

    Admin --> UC7([View audit logs])
    Admin --> UC8([Review flagged transactions])

    UC4 --> UC9([Flag suspicious transaction])
    FraudEngine --> UC9
    UC4 --> UC10([Route external transfer])
    PayShap --> UC10
```

---

## 2. Class Diagram

Core domain model. This maps directly onto your database schema from Iteration 1.

```mermaid
classDiagram
    class User {
        +UUID id
        +String fullName
        +String email
        +String idNumber
        +String passwordHash
        +Role role
        +register()
        +login()
    }

    class Account {
        +UUID id
        +String accountNumber
        +Decimal balance
        +AccountStatus status
        +createAccount()
        +getBalance()
    }

    class Transaction {
        +UUID id
        +Decimal amount
        +TransactionType type
        +TransactionStatus status
        +Timestamp createdAt
        +execute()
        +reverse()
    }

    class FraudFlag {
        +UUID id
        +String reason
        +RiskLevel riskLevel
        +Boolean resolved
        +evaluate()
    }

    class Session {
        +UUID id
        +String deviceInfo
        +Timestamp loginAt
        +Boolean active
        +revoke()
    }

    class AuditLog {
        +UUID id
        +String action
        +String actor
        +Timestamp timestamp
        +record()
    }

    class Notification {
        +UUID id
        +String message
        +NotificationChannel channel
        +Boolean read
        +send()
    }

    User "1" --> "1" Account : owns
    Account "1" --> "many" Transaction : has
    Transaction "1" --> "0..1" FraudFlag : may trigger
    User "1" --> "many" Session : has
    User "1" --> "many" AuditLog : generates
    Transaction "1" --> "many" Notification : triggers
```

---

## 3. Sequence Diagram — Login Flow (Cyber Security elective)

```mermaid
sequenceDiagram
    actor U as User
    participant App as Mobile App
    participant GW as API Gateway
    participant Auth as Auth Service
    participant DB as PostgreSQL
    participant Audit as Audit Log

    U->>App: Enter email + password
    App->>GW: POST /auth/login
    GW->>Auth: Forward request
    Auth->>DB: Verify credentials (BCrypt check)
    DB-->>Auth: Match found
    Auth->>Auth: Generate JWT + refresh token
    Auth->>Audit: Log successful login (device, timestamp)
    Auth-->>GW: Return tokens
    GW-->>App: 200 OK + tokens
    App-->>U: Navigate to dashboard

    Note over Auth,Audit: Failed attempts are logged<br/>and trigger rate-limiting after N tries
```

---

## 4. Sequence Diagram — Transfer with Fraud Check (both electives together)

This is the flow worth walking a marker through live — it shows Cyber Security and Systems Integration working in the same transaction.

```mermaid
sequenceDiagram
    actor U as User
    participant App as Mobile App
    participant GW as API Gateway
    participant Acc as Account Service
    participant Fraud as Fraud Service
    participant MQ as Message Broker
    participant Notif as Notification Service
    participant Ext as External Rail (mock PayShap)

    U->>App: Initiate transfer
    App->>GW: POST /transactions/transfer
    GW->>Acc: Validate & forward request
    Acc->>Fraud: Check transaction risk
    alt Suspicious pattern detected
        Fraud-->>Acc: Flag as high risk
        Acc->>MQ: Publish "transaction.flagged" event
        MQ->>Notif: Consume event
        Notif-->>U: "Hold up, this looks sus 👀 verify it's you"
    else Transaction looks normal
        Fraud-->>Acc: Approved
        Acc->>Acc: Debit sender, credit receiver
        alt External transfer
            Acc->>Ext: Route via mock PayShap rail
            Ext-->>Acc: Confirm settlement
        end
        Acc->>MQ: Publish "transaction.completed" event
        MQ->>Notif: Consume event
        Notif-->>U: "Sent! Money moved, no cap 💸"
    end
```

---

## 5. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : has
    USERS ||--o{ AUDIT_LOGS : generates
    USERS ||--|| ACCOUNTS : owns
    ACCOUNTS ||--o{ TRANSACTIONS : has
    TRANSACTIONS ||--o| FRAUD_FLAGS : may_trigger
    TRANSACTIONS ||--o{ NOTIFICATIONS : triggers

    USERS {
        uuid id PK
        string full_name
        string email
        string id_number
        string password_hash
        string role
        timestamp created_at
    }
    ACCOUNTS {
        uuid id PK
        uuid user_id FK
        string account_number
        decimal balance
        string status
    }
    TRANSACTIONS {
        uuid id PK
        uuid account_id FK
        decimal amount
        string type
        string status
        timestamp created_at
    }
    FRAUD_FLAGS {
        uuid id PK
        uuid transaction_id FK
        string reason
        string risk_level
        boolean resolved
    }
    SESSIONS {
        uuid id PK
        uuid user_id FK
        string device_info
        timestamp login_at
        boolean active
    }
    AUDIT_LOGS {
        uuid id PK
        uuid user_id FK
        string action
        timestamp timestamp
    }
    NOTIFICATIONS {
        uuid id PK
        uuid transaction_id FK
        string message
        string channel
        boolean read
    }
```

---

## 6. Component / Deployment Diagram

Shows how services are physically separated and where the integration boundary sits.

```mermaid
flowchart TB
    subgraph Client["Client tier"]
        MobileApp["Mobile app (React Native/Flutter)"]
    end

    subgraph Gateway["API gateway tier"]
        GW["Spring Security + JWT + rate limiting"]
    end

    subgraph Services["Application services (containerized)"]
        AuthSvc["Auth service"]
        AccSvc["Account service"]
        FraudSvc["Fraud service"]
        NotifSvc["Notification service"]
    end

    subgraph Integration["Integration tier"]
        MQ["Kafka / RabbitMQ"]
        Mock["Mock PayShap rail"]
    end

    subgraph Data["Data tier"]
        DB[("PostgreSQL")]
    end

    MobileApp --> GW
    GW --> AuthSvc
    GW --> AccSvc
    AccSvc --> FraudSvc
    AccSvc --> MQ
    FraudSvc --> MQ
    MQ --> NotifSvc
    AccSvc --> Mock
    AuthSvc --> DB
    AccSvc --> DB
    FraudSvc --> DB
```

---
