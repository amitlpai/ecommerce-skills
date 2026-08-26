---
name: solution-architecture-mermaid
description: Use when designing or documenting solution architecture with Mermaid diagrams. Covers the C4 model (Context → Container → Component), sequence diagrams for request flows, flowcharts for data pipelines and decision logic, ER diagrams for data models, and state diagrams for lifecycle modelling. Invoke when asked to diagram a system, document an architecture decision, map service interactions, or produce architecture artefacts for a design review.
license: MIT
metadata:
  domain: architecture
  triggers: solution architecture, mermaid, C4 model, system design diagram, architecture diagram, sequence diagram, flowchart, ER diagram, container diagram, data flow
  role: specialist
  scope: design
  output-format: diagram
  related-skills: python-api-design, domain-modeling
---

# Solution Architecture with Mermaid

Mermaid renders as diagrams in GitHub, GitLab, Notion, Confluence, and most modern markdown tools. It lives alongside code in the repository — version-controlled, diffable, and never out of sync with a separate drawing tool.

## Diagram Type Selection

Choose the diagram that matches the question being answered.

| Question | Diagram type |
|---|---|
| Who uses this system? What does it talk to? | C4 Context |
| What services/databases/queues make up the system? | C4 Container |
| What are the internal components of one service? | C4 Component |
| How does a specific request flow through the system? | Sequence |
| How does data transform as it moves through a pipeline? | Flowchart (LR) |
| What is the data model? | ER Diagram |
| What states can an entity move through? | State Diagram |
| What are the deployment targets and their relationships? | Flowchart (TB) |

Always start at the highest level of abstraction the audience needs. A developer needs a Container diagram; a business stakeholder needs a Context diagram.

---

## C4 Model

The C4 model is a four-level zoom into a system. Use levels 1–3 for most architecture documentation.

### Level 1 — System Context

Shows the system in its environment: the people who use it and the external systems it integrates with. No implementation details.

```mermaid
C4Context
  title System Context — E-commerce Platform

  Person(customer, "Customer", "Browses and purchases products")
  Person(admin, "Store Admin", "Manages catalogue and orders")

  System(ecommerce, "E-commerce Platform", "Handles product discovery, cart, checkout, and order management")

  System_Ext(payment, "Payment Gateway", "Stripe — processes card payments")
  System_Ext(email, "Email Service", "SendGrid — sends order confirmations and shipping updates")
  System_Ext(erp, "ERP System", "SAP — source of truth for inventory levels")
  System_Ext(shipping, "Shipping Provider", "FedEx API — creates shipments and returns tracking numbers")

  Rel(customer, ecommerce, "Browses, adds to cart, checks out", "HTTPS")
  Rel(admin, ecommerce, "Manages products and orders", "HTTPS")
  Rel(ecommerce, payment, "Authorises and captures payments", "HTTPS/REST")
  Rel(ecommerce, email, "Sends transactional emails", "HTTPS/REST")
  Rel(ecommerce, erp, "Syncs inventory", "SFTP / nightly batch")
  Rel(ecommerce, shipping, "Creates shipments", "HTTPS/REST")
```

### Level 2 — Container Diagram

Zooms into the system boundary and shows services, databases, queues, and front-ends. Each container is a separately deployable unit.

```mermaid
C4Container
  title Container Diagram — E-commerce Platform

  Person(customer, "Customer")
  Person(admin, "Store Admin")

  System_Boundary(platform, "E-commerce Platform") {
    Container(spa, "Storefront SPA", "React 19", "Product browsing, cart, checkout")
    Container(admin_ui, "Admin Portal", "React 19", "Catalogue and order management")

    Container(api_gw, "API Gateway", "Kong", "Auth, rate limiting, routing")

    Container(order_svc, "Order Service", "Python / FastAPI", "Order lifecycle management")
    Container(product_svc, "Product Service", "Python / FastAPI", "Catalogue and pricing")
    Container(inventory_svc, "Inventory Service", "Python / FastAPI", "Stock levels and reservations")
    Container(notification_svc, "Notification Service", "Python / FastAPI", "Email and push notifications")

    ContainerDb(order_db, "Order DB", "PostgreSQL", "Orders, line items, status history")
    ContainerDb(product_db, "Product DB", "PostgreSQL", "Products, variants, pricing")
    ContainerDb(inventory_db, "Inventory DB", "PostgreSQL", "Stock levels per SKU per warehouse")
    ContainerDb(cache, "Cache", "Redis", "Product listings, sessions, rate-limit counters")

    Container(queue, "Message Broker", "RabbitMQ", "Async event bus between services")
  }

  System_Ext(payment, "Payment Gateway")
  System_Ext(email, "Email Service")
  System_Ext(shipping, "Shipping Provider")

  Rel(customer, spa, "Uses", "HTTPS")
  Rel(admin, admin_ui, "Uses", "HTTPS")
  Rel(spa, api_gw, "API calls", "HTTPS/REST")
  Rel(admin_ui, api_gw, "API calls", "HTTPS/REST")

  Rel(api_gw, order_svc, "Routes to", "HTTP/REST")
  Rel(api_gw, product_svc, "Routes to", "HTTP/REST")
  Rel(api_gw, inventory_svc, "Routes to", "HTTP/REST")

  Rel(order_svc, order_db, "Reads/writes", "SQL")
  Rel(product_svc, product_db, "Reads/writes", "SQL")
  Rel(product_svc, cache, "Caches listings", "Redis protocol")
  Rel(inventory_svc, inventory_db, "Reads/writes", "SQL")

  Rel(order_svc, queue, "Publishes OrderPlaced, OrderCancelled", "AMQP")
  Rel(notification_svc, queue, "Subscribes to order events", "AMQP")
  Rel(inventory_svc, queue, "Subscribes to OrderPlaced", "AMQP")

  Rel(order_svc, payment, "Charges card", "HTTPS")
  Rel(order_svc, shipping, "Creates shipment", "HTTPS")
  Rel(notification_svc, email, "Sends email", "HTTPS")
```

### Level 3 — Component Diagram

Zooms into one container and shows its internal structure. Draw this only for complex services where the internals need explanation.

```mermaid
C4Component
  title Component Diagram — Order Service

  Container_Boundary(order_svc, "Order Service (FastAPI)") {
    Component(router, "Order Router", "FastAPI APIRouter", "HTTP endpoints: POST /orders, DELETE /orders/{id}")
    Component(service, "Order Service", "Python class", "Business rules: create, cancel, fulfil")
    Component(repo, "Order Repository", "SQLAlchemy async", "CRUD queries against order_db")
    Component(publisher, "Event Publisher", "aio-pika", "Publishes domain events to RabbitMQ")
    Component(payment_client, "Payment Client", "httpx", "Calls Stripe /charge and /refund")
    Component(shipping_client, "Shipping Client", "httpx", "Calls FedEx /shipments")
  }

  ContainerDb(order_db, "Order DB", "PostgreSQL")
  Container(queue, "Message Broker", "RabbitMQ")
  System_Ext(payment, "Stripe")
  System_Ext(shipping, "FedEx API")

  Rel(router, service, "Calls")
  Rel(service, repo, "Reads / writes via")
  Rel(service, publisher, "Emits events via")
  Rel(service, payment_client, "Charges / refunds via")
  Rel(service, shipping_client, "Creates shipments via")
  Rel(repo, order_db, "SQL", "asyncpg")
  Rel(publisher, queue, "AMQP")
  Rel(payment_client, payment, "HTTPS")
  Rel(shipping_client, shipping, "HTTPS")
```

---

## Sequence Diagrams

Use for tracing a single request or event through multiple services. Show only the actors and steps relevant to the flow being documented — do not try to capture every possible branch in one diagram.

### Synchronous request flow

```mermaid
sequenceDiagram
  autonumber
  actor Customer
  participant GW as API Gateway
  participant OS as Order Service
  participant IS as Inventory Service
  participant PS as Payment Gateway (Stripe)
  participant MQ as Message Broker

  Customer->>GW: POST /orders {items, card_token}
  GW->>OS: forward (JWT validated)

  OS->>IS: POST /reservations {items}
  IS-->>OS: 200 {reservation_id}

  OS->>PS: POST /charge {amount, card_token}
  PS-->>OS: 200 {transaction_id}

  OS->>OS: persist Order (status=confirmed)
  OS->>MQ: publish OrderPlaced {order_id}
  OS-->>GW: 201 {order_id, status}
  GW-->>Customer: 201 {order_id, status}

  Note over MQ: async from here
  MQ-->>NS: OrderPlaced event
  NS->>Customer: confirmation email
```

### Error / rollback flow

Show failure paths as separate diagrams, not `alt` blocks crammed into the happy-path diagram.

```mermaid
sequenceDiagram
  autonumber
  actor Customer
  participant OS as Order Service
  participant IS as Inventory Service
  participant PS as Payment Gateway

  Customer->>OS: POST /orders {items, card_token}
  OS->>IS: POST /reservations {items}
  IS-->>OS: 422 {error: "insufficient_stock", sku: "PROD-42"}

  OS-->>Customer: 422 {error: "insufficient_stock", sku: "PROD-42"}
  Note over OS: No charge attempted — reservation failed first
```

```mermaid
sequenceDiagram
  autonumber
  actor Customer
  participant OS as Order Service
  participant IS as Inventory Service
  participant PS as Payment Gateway

  Customer->>OS: POST /orders {items, card_token}
  OS->>IS: POST /reservations {items}
  IS-->>OS: 200 {reservation_id}

  OS->>PS: POST /charge {amount, card_token}
  PS-->>OS: 402 {error: "card_declined"}

  OS->>IS: DELETE /reservations/{reservation_id}
  IS-->>OS: 204

  OS-->>Customer: 402 {error: "payment_failed"}
```

### Async / event-driven flow

```mermaid
sequenceDiagram
  participant OS as Order Service
  participant MQ as RabbitMQ
  participant IS as Inventory Service
  participant NS as Notification Service
  participant FS as Fulfilment Service

  OS->>MQ: publish OrderPlaced {order_id, items}

  par Parallel consumers
    MQ-->>IS: OrderPlaced
    IS->>IS: deduct stock
    IS->>MQ: publish StockDeducted {order_id}
  and
    MQ-->>NS: OrderPlaced
    NS->>NS: send confirmation email
  and
    MQ-->>FS: OrderPlaced
    FS->>FS: create pick list
    FS->>MQ: publish OrderReadyToShip {order_id}
  end
```

---

## Flowcharts

### Data pipeline (left-to-right)

```mermaid
flowchart LR
  S1[(Raw Events\nS3)] --> I1[Kafka Connect\nSource Connector]
  I1 --> K1[[orders.raw\nKafka Topic]]

  K1 --> T1[Flink Job\nValidate & Enrich]
  T1 -->|valid| K2[[orders.enriched\nKafka Topic]]
  T1 -->|invalid| K3[[orders.dlq\nDead Letter Queue]]

  K2 --> T2[Flink Job\nAggregate by hour]
  T2 --> DW[(Data Warehouse\nSnowflake)]
  T2 --> C1[(Real-time Cache\nRedis)]

  K3 --> AL[Alert\nPagerDuty]
```

### Decision logic / branching (top-to-bottom)

```mermaid
flowchart TD
  A([Order submitted]) --> B{Items in stock?}
  B -- Yes --> C{Payment authorised?}
  B -- No --> D[Release reservation\nReturn 422]

  C -- Yes --> E[Persist order\nstatus=confirmed]
  C -- No --> F[Release reservation\nReturn 402]

  E --> G[Publish OrderPlaced]
  G --> H([End — customer notified])
  D --> I([End — customer notified])
  F --> I
```

### Infrastructure / deployment topology

```mermaid
flowchart TB
  subgraph Internet
    CDN[CloudFront CDN]
  end

  subgraph AWS["AWS us-east-1"]
    subgraph VPC["VPC 10.0.0.0/16"]
      subgraph Public["Public Subnets"]
        ALB[Application\nLoad Balancer]
      end

      subgraph Private["Private Subnets"]
        subgraph EKS["EKS Cluster"]
          API[API Gateway Pod]
          OS[Order Service Pods\n×3]
          PS[Product Service Pods\n×2]
        end

        RDS[(RDS PostgreSQL\nMulti-AZ)]
        EC[ElastiCache Redis\nCluster Mode]
        MQ[Amazon MQ\nRabbitMQ]
      end
    end

    S3[(S3\nProduct Images)]
    SM[Secrets Manager]
  end

  CDN --> ALB
  ALB --> API
  API --> OS & PS
  OS --> RDS & MQ & SM
  PS --> RDS & EC & S3 & SM
```

---

## ER Diagrams

Use for documenting a service's data model. Show only the tables owned by the service being documented — not the full cross-service schema.

```mermaid
erDiagram
  ORDER {
    uuid id PK
    uuid customer_id
    varchar status
    varchar shipping_address
    decimal total
    timestamp created_at
    timestamp updated_at
  }

  ORDER_ITEM {
    uuid id PK
    uuid order_id FK
    uuid product_id
    int quantity
    decimal unit_price
    decimal subtotal
  }

  ORDER_STATUS_HISTORY {
    uuid id PK
    uuid order_id FK
    varchar from_status
    varchar to_status
    varchar reason
    timestamp changed_at
    uuid changed_by
  }

  PAYMENT {
    uuid id PK
    uuid order_id FK
    varchar provider
    varchar transaction_id
    decimal amount
    varchar status
    timestamp processed_at
  }

  ORDER ||--o{ ORDER_ITEM : "contains"
  ORDER ||--o{ ORDER_STATUS_HISTORY : "tracks"
  ORDER ||--|| PAYMENT : "charged via"
```

---

## State Diagrams

Use for documenting entity lifecycle — when an object has named states and constrained transitions.

```mermaid
stateDiagram-v2
  [*] --> Pending : order placed

  Pending --> Confirmed : payment authorised
  Pending --> Cancelled : customer cancels\nor payment fails

  Confirmed --> Processing : warehouse picks items
  Confirmed --> Cancelled : customer cancels\n(before processing)

  Processing --> Shipped : carrier collects
  Processing --> OnHold : stock discrepancy found

  OnHold --> Processing : discrepancy resolved
  OnHold --> Cancelled : cannot fulfil

  Shipped --> Delivered : carrier confirms delivery
  Shipped --> ReturnRequested : customer raises issue

  Delivered --> ReturnRequested : within return window

  ReturnRequested --> ReturnApproved : customer service approves
  ReturnRequested --> ReturnRejected : outside policy

  ReturnApproved --> Refunded : payment reversed

  Cancelled --> [*]
  Delivered --> [*]
  Refunded --> [*]
  ReturnRejected --> [*]
```

---

## Conventions

### Naming

- Use plain-English labels, not technical identifiers: `"Order Service"` not `order_svc`.
- Include the technology in parentheses on the second line of a container/component: `"Order Service\n(FastAPI)"`.
- Label every relationship arrow. A line without a label is an unanswered question.
- Label the protocol where it matters: `"HTTPS/REST"`, `"AMQP"`, `"SQL/asyncpg"`.

### Scope

- One diagram answers one question. A diagram that tries to show context, containers, components, and sequence flows simultaneously is unreadable.
- Draw the happy path and failure paths as separate sequence diagrams.
- Container diagrams do not show internal code structure — that's the component diagram's job.

### Detail level

- C4 Context: no technology details, no protocols.
- C4 Container: technology and protocol on every container and relationship.
- C4 Component: internal class/module names, dependency direction.
- Sequence: method/endpoint names, payload fields only when relevant to the scenario.

### Layout hints

Use `flowchart LR` for pipelines that flow left to right (data flows).
Use `flowchart TD` for hierarchies and decision trees.
Use `flowchart TB` for deployment topology (top = public internet, bottom = private data layer).

---

## Anti-Patterns

| Anti-pattern | Why it fails | Fix |
|---|---|---|
| Putting everything in one diagram | Unreadable; no clear audience | One diagram per question, at the right abstraction level |
| Unlabelled arrows | Leaves the relationship undefined | Every `Rel()` and `-->` must have a label |
| Mixing abstraction levels | Context diagram that shows SQL tables; component diagram that shows external users | Strict C4 level discipline — each level has a defined scope |
| Drawing the happy path only | Reviewers miss failure modes and compensating transactions | Separate sequence diagrams for each significant error path |
| Technology in Context diagrams | Distracts stakeholders with implementation detail | Context shows what, not how |
| Duplicate sequence diagrams across services | Ownership is unclear; they drift out of sync | One canonical sequence diagram owned by the service initiating the flow |
| State diagrams with unlabelled transitions | Reviewer can't tell what triggers the state change | Every transition arrow must describe the event or condition |
| `graph` instead of `C4Container` for container diagrams | Loses semantic types (ContainerDb, System_Ext etc.) and consistent layout | Use C4 diagram types for architecture, `flowchart` for data flows and deployment |
