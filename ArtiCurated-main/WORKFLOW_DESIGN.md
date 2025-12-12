# WORKFLOW_DESIGN.md

This document describes the state machines, database schema (overview), and background job flow for ArtiCurated.

1) Order State Machine (text diagram)

PENDING_PAYMENT
  --(PAYMENT_RECEIVED)--> PAID
  --(CANCEL_ORDER)--> CANCELLED  [allowed from PENDING_PAYMENT]

PAID
  --(START_PROCESSING)--> PROCESSING_IN_WAREHOUSE
  --(CANCEL_ORDER)--> CANCELLED  [allowed from PAID]

PROCESSING_IN_WAREHOUSE
  --(SHIP_ORDER)--> SHIPPED  [action: publish GenerateInvoiceEvent]

SHIPPED
  --(DELIVER_ORDER)--> DELIVERED

DELIVERED  (terminal for order lifecycle; returns may be created only when order is DELIVERED)

Notes:
- The `shipOrderAction` publishes a `GenerateInvoiceEvent` (orderId) to application event listeners when SHIPPED.
- State transitions are enforced by `OrderStateMachineConfig.java` and in-service fallback logic in `OrderServiceImpl`.

2) Return State Machine (text diagram)

REQUESTED
  --(APPROVE)--> APPROVED   [manager action]
  --(REJECT)--> REJECTED   [manager action]

APPROVED
  --(SHIP_BACK)--> IN_TRANSIT

IN_TRANSIT
  # WORKFLOW_DESIGN.md

  This document describes the state machines, background job flow, and high-level database schema for ArtiCurated.

  ## 1) Order state machine

  Text diagram

  PENDING_PAYMENT
    --(PAYMENT_RECEIVED)--> PAID
    --(CANCEL_ORDER)--> CANCELLED  [allowed from PENDING_PAYMENT]

  PAID
    --(START_PROCESSING)--> PROCESSING_IN_WAREHOUSE
    --(CANCEL_ORDER)--> CANCELLED  [allowed from PAID]

  PROCESSING_IN_WAREHOUSE
    --(SHIP_ORDER)--> SHIPPED  [action: publish GenerateInvoiceEvent]

  SHIPPED
    --(DELIVER_ORDER)--> DELIVERED

  DELIVERED  (terminal for order lifecycle; returns may be created only when order is DELIVERED)

  Notes
  - `shipOrderAction` publishes a `GenerateInvoiceEvent(orderId)` to application listeners when an order transitions to SHIPPED.
  - State transitions are configured in `OrderStateMachineConfig.java`. Services may include fallback or validation logic to guard transitions.

  ## 2) Return state machine

  REQUESTED
    --(APPROVE)--> APPROVED   [manager action]
    --(REJECT)--> REJECTED   [manager action]

  APPROVED
    --(SHIP_BACK)--> IN_TRANSIT

  IN_TRANSIT
    --(RECEIVE_ITEM)--> RECEIVED

  RECEIVED
    --(PROCESS_REFUND)--> COMPLETED  [action: publish ProcessRefundEvent]

  COMPLETED  (terminal)

  Notes
  - `processRefundAction` publishes `ProcessRefundEvent(returnId)` when a return reaches COMPLETED.
  - Returns are only created for orders that are `DELIVERED` and meet eligibility rules (`ReturnServiceImpl#createReturn` calls `order.canBeReturned()`).

  ## 3) Background jobs & messaging

  Sequence: invoice generation
  1. Order transitions to `SHIPPED`.
  2. `shipOrderAction` publishes `GenerateInvoiceEvent(orderId)` via Spring's `ApplicationEventPublisher`.
  3. `ApplicationEventHandler` (often `@Async`) receives the event and dispatches to an `EventMapper` implementation.
  4. Default `GenerateInvoiceEventMapper` maps the event to `MessageProducer.sendInvoiceGenerationMessage(orderId)`.
  5. `MessageProducer` publishes to RabbitMQ exchange `articurated.exchange` with routing key `invoice.generate`.
  6. `InvoiceMessageConsumer` (`@RabbitListener`) processes the message, generates a PDF (simulated), and sends email (simulated).

  Sequence: refund processing
  1. Return transitions to `COMPLETED`.
  2. `processRefundAction` publishes `ProcessRefundEvent(returnId)`.
  3. `ApplicationEventHandler` delegates to an `EventMapper`.
  4. Default `ProcessRefundEventMapper` maps the event to `MessageProducer.sendRefundProcessingMessage(returnId)`.
  5. `MessageProducer` publishes to `articurated.exchange` with routing key `refund.process`.
  6. `RefundMessageConsumer` receives the message and simulates a payment gateway refund call.

  Extension points
  - `EventMapper` is an interface with `supports(Object event)` and `mapAndSend(Object event)`. Implementations are Spring components discovered by `ApplicationEventHandler`.
  - This decouples state machines from message formats and routing, allowing new mappers to be added without changing domain code.

  Implementation notes
  - Messaging config is under `src/main/java/.../shared/config/RabbitMQConfig` (defines queues, exchange, bindings).
  - Producers use `RabbitTemplate` and consumers use `@RabbitListener`.
  - `ApplicationEventHandler` uses `@Async` where appropriate; RabbitMQ provides durability and delivery guarantees per configuration.

  ## 4) High-level database schema

  Core tables
  - `orders`
    - id (PK), order_number, customer info (email, first_name, last_name), subtotal, tax, shipping, total, created_at, updated_at, current_state

  - `order_items`
    - id (PK), order_id (FK -> orders.id), product_name, price, quantity, total

  - `order_state_history`
    - id (PK), order_id (FK -> orders.id), from_state, to_state, reason, changed_by, changed_at

  - `returns`
    - id (PK), return_number, order_id (FK -> orders.id), reason, refund_amount, approved_by, current_state, created_at

  - `return_state_history`
    - id (PK), return_id (FK -> returns.id), from_state, to_state, reason, changed_by, changed_at

  Migrations
  - Flyway SQL scripts are in `src/main/resources/db/migration/` (e.g. `V1__Create_orders_schema.sql`, `V2_1__Create_returns_schema_fixed.sql`).

  ## 5) API mapping (summary)

  Controllers are under `src/main/java/.../order/controller` and `.../returns/controller`. The Postman collection at `docs/POSTMAN_COLLECTION_FULL.json` documents payloads. Key endpoints:

  Orders
  - POST /api/orders — create order
  - GET /api/orders/{id} — fetch order
  - PUT /api/orders/{id}/transition?event=... — apply state machine event (PAYMENT_RECEIVED, START_PROCESSING, SHIP_ORDER, DELIVER_ORDER, CANCEL_ORDER)
  - GET /api/orders/{id}/history — get state history

  Returns
  - POST /api/returns — create return request (order must be DELIVERED)
  - GET /api/returns/{id} — fetch return
  - PUT /api/returns/{id}/approve?approvedBy=... — approve (manager)
  - PUT /api/returns/{id}/reject?rejectedBy=... — reject (manager)

  ## 6) Operational notes & recommendations

  - For reliable local integration tests use Testcontainers for Postgres and RabbitMQ to avoid environment coupling. Some CI/integration runs previously encountered RabbitMQ auth issues — check `target/surefire-reports` or `target/failsafe-reports` for failure artifacts.
  - Keep business rules in domain/state machine logic; services may perform validation and persistence.
  - For production: configure message retries, dead-letter queues, and adequate timeouts on external calls.

  ## 7) Compact diagrams (text)

  Order flow (compact):

  [User] --> POST /api/orders --> [OrderService#createOrder] --> Order(PENDING_PAYMENT)
  [User] --> PUT /api/orders/{id}/transition?event=PAYMENT_RECEIVED --> Order(PAID)
  [User] --> PUT ...?event=START_PROCESSING --> Order(PROCESSING_IN_WAREHOUSE)
  System --> on SHIP_ORDER --> publish GenerateInvoiceEvent --> RabbitMQ(exchange:articurated.exchange, key:invoice.generate) --> InvoiceMessageConsumer -> generate PDF -> send email

  Return flow (compact):

  [User] --> POST /api/returns (order must be DELIVERED) --> Return(REQUESTED)
  Manager --> PUT /api/returns/{id}/approve --> Return(APPROVED) --> customer ships item back --> Return(IN_TRANSIT) --> Warehouse receives -> Return(RECEIVED) --> PROCESS_REFUND -> publish ProcessRefundEvent -> RabbitMQ(key:refund.process) -> RefundMessageConsumer -> simulate payment refund

  ---

  References
  - Inspect `src/main/java/com/articurated/*`, `docs/POSTMAN_COLLECTION_FULL.json`, and Flyway scripts in `src/main/resources/db/migration/` for exact field names and SQL.

  Change log
  - Cleaned formatting, removed duplicated lines, and clarified messaging sequences (updated: Aug 19, 2025).

  ## State machine diagrams (ASCII)

  Below are compact, human-readable diagrams for the two main state machines. They are suitable for documentation and quick reference.

  Order state machine (ASCII)

  PENDING_PAYMENT
    ├─(PAYMENT_RECEIVED)─► PAID
    │
    └─(CANCEL_ORDER)────► CANCELLED

  PAID
    ├─(START_PROCESSING)─► PROCESSING_IN_WAREHOUSE
    └─(CANCEL_ORDER)────► CANCELLED

  PROCESSING_IN_WAREHOUSE
    └─(SHIP_ORDER)─► SHIPPED    (action: publish GenerateInvoiceEvent)

  SHIPPED
    └─(DELIVER_ORDER)─► DELIVERED  (terminal; returns allowed)

  Notes: cancel transitions are allowed from PENDING_PAYMENT and PAID. Transition actions (e.g., shipOrderAction) should publish domain events only after state persistence succeeds.

  Return state machine (ASCII)

  REQUESTED
    ├─(APPROVE)─► APPROVED   (manager)
    └─(REJECT)──► REJECTED   (manager)

  APPROVED
    └─(SHIP_BACK)─► IN_TRANSIT

  IN_TRANSIT
    └─(RECEIVE_ITEM)─► RECEIVED

  RECEIVED
    └─(PROCESS_REFUND)─► COMPLETED   (action: publish ProcessRefundEvent)

  COMPLETED is terminal. Keep approval/rejection restricted to authorized roles; transitions after APPROVED are typically triggered by external delivery events.

  ## Database schema diagram & state-history strategy

  Below is an ER-style ASCII diagram of the core tables and their relationships, followed by how state history is recorded.

           +-----------+1       *+-------------+
           |  orders   |---------| order_items |
           +-----------+         +-------------+
                | 1
                |
                | *
           +----------------+
           | order_state_history |
           +----------------+

           orders 1 ----- * returns
                 
           returns 1 ----- * return_state_history

  Key tables and important columns (high level)
  - orders: id (PK), order_number, customer_email, subtotal, tax, shipping, total, current_state, created_at, updated_at
  - order_items: id (PK), order_id (FK -> orders.id), product_name, price, quantity, total
  - order_state_history: id (PK), order_id (FK -> orders.id), from_state, to_state, reason, changed_by, changed_at, metadata(json)
  - returns: id (PK), return_number, order_id (FK -> orders.id), reason, refund_amount, approved_by, current_state, created_at
  - return_state_history: id (PK), return_id (FK -> returns.id), from_state, to_state, reason, changed_by, changed_at, metadata(json)

  How state history is stored
  - Each successful state transition should append one row into the corresponding *_state_history table capturing:
    - the originating entity id (order_id / return_id)
    - from_state and to_state
    - who requested or executed the transition (`changed_by`)
    - an optional `reason` or `note`
    - `changed_at` timestamp (UTC)
    - an optional `metadata` column (JSON) for extra context (triggering event id, correlation id, payload snapshot)

  Typical implementation (pseudocode)

  - transaction begin
  - validate event against state machine
  - persist entity new state (update orders.current_state)
  - insert into order_state_history(order_id, from_state, to_state, changed_by, reason, changed_at, metadata)
  - on success commit, then publish integration events (if any)

  Why store history this way
  - Guarantees an append-only audit trail that can reconstruct the complete lifecycle.
  - Keeping history in a separate table avoids denormalizing the `orders` row and simplifies querying state transitions and timelines.

  Operational recommendations
  - Add indexes on (order_id, changed_at) and (return_id, changed_at) for efficient history queries.
  - Consider partitioning or archival for history tables if traffic is high.
  - Use DB transactions to ensure history is only written when the state update succeeds; publish messages only after commit to avoid inconsistencies.

