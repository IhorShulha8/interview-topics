# Saga Pattern — Розподілені транзакції в мікросервісах

## Metadata
- **Джерело:** proselyte.net/saga-pattern
- **Тема:** Distributed Transactions, Microservices, Event-Driven
- **Дата:** June 2025
- **Рівень:** Middle/Senior

---

## Проблема: ACID в мікросервісах

```
Монолит (ACID transaction):
┌─────────────────────────────────────────┐
│ BEGIN TRANSACTION                       │
│   1. Create Order                       │
│   2. Reserve Payment                    │
│   3. Update Inventory                   │
│ COMMIT (або ROLLBACK all)               │
└─────────────────────────────────────────┘

Мікросервіси (Database per Service):
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│Order Service │  │Payment Svc   │  │Inventory Svc │
│    [DB1]     │  │    [DB2]     │  │    [DB3]     │
└──────────────┘  └──────────────┘  └──────────────┘
       ❓ Як забезпечити consistency?
```

**2PC (Two-Phase Commit)** — не підходить:
- Блокуючий протокол
- Single point of failure (coordinator)
- Погана масштабованість
- NoSQL не підтримує

---

## Що таке Saga?

**Saga** — послідовність локальних транзакцій, де кожен крок:
1. Виконує операцію в своєму сервісі
2. Публікує подію або викликає наступний крок
3. При помилці запускає **compensating transactions**

```
Успішна Saga:
T1 ──→ T2 ──→ T3 ──→ ✅ Complete

Невдала Saga (помилка на T3):
T1 ──→ T2 ──→ T3 ❌
              │
              ▼
         C2 ←── C1 ←── Compensate
```

**Типи транзакцій у Saga:**
| Тип | Опис |
|-----|------|
| **Compensable** | Можуть бути скасовані (T1, T2) |
| **Pivot** | Точка неповернення (go/no-go) |
| **Retryable** | Гарантовано успішні після pivot |

---

## Два підходи реалізації

### 1. Choreography (Хореографія)

Сервіси обмінюються подіями через Message Broker без центрального координатора.

```
┌─────────────┐    OrderCreated     ┌─────────────┐
│Order Service│ ──────────────────→ │Payment Svc  │
└─────────────┘                     └─────────────┘
       ↑                                   │
       │         PaymentApproved           │
       └───────────────────────────────────┘
       
       ↑         PaymentFailed             │
       └───────────────────────────────────┘
       (Order → Cancelled)
```

**Приклад потоку:**
```
1. Order Service: Create order (PENDING) → publish OrderCreated
2. Payment Service: Subscribe → reserve funds → publish PaymentReserved
3. Inventory Service: Subscribe → reserve items → publish InventoryReserved
4. Order Service: Subscribe → update status (APPROVED)

При помилці:
3. Inventory Service: Failed → publish InventoryFailed
4. Payment Service: Subscribe → refund → publish PaymentRefunded
5. Order Service: Subscribe → cancel order (CANCELLED)
```

### 2. Orchestration (Оркестрація)

Центральний **Saga Orchestrator** керує послідовністю кроків.

```
                    ┌──────────────────┐
                    │ Saga Orchestrator │
                    └────────┬─────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│Order Service │     │Payment Svc   │     │Inventory Svc │
└──────────────┘     └──────────────┘     └──────────────┘
```

**Приклад потоку:**
```
1. Orchestrator: Create order (PENDING)
2. Orchestrator → Payment: ReservePayment command
3. Payment → Orchestrator: PaymentReserved response
4. Orchestrator → Inventory: ReserveInventory command
5. Inventory → Orchestrator: InventoryReserved response
6. Orchestrator: Approve order (APPROVED)

При помилці на кроці 5:
5. Inventory → Orchestrator: InventoryFailed
6. Orchestrator → Payment: RefundPayment (compensation)
7. Orchestrator: Cancel order (CANCELLED)
```

---

## Порівняння підходів

| Аспект | Choreography | Orchestration |
|--------|--------------|---------------|
| **Coordinator** | Немає | Є (Orchestrator) |
| **Coupling** | Loose (події) | Medium (команди) |
| **Complexity** | Розподілена логіка | Централізована |
| **Debugging** | Складно | Простіше |
| **Single Point of Failure** | Немає | Orchestrator |
| **Циклічні залежності** | Можливі | Неможливі |
| **Розширюваність** | Легко додати subscriber | Змінювати orchestrator |
| **Testing** | Потрібні всі сервіси | Можна мокати |

### Коли використовувати?

**Choreography:**
- Прості процеси (2-4 кроки)
- Event-driven архітектура
- Максимальна автономність сервісів
- Greenfield проекти

**Orchestration:**
- Складні процеси (5+ кроків)
- Строгий порядок виконання
- Фінансові транзакції
- Легша відладка критична

---

## Реалізація: Orchestration (Spring Boot)

### Order Service з Orchestrator

```java
@Service
public class OrderSagaOrchestrator {
    
    @Autowired
    private OrderRepository orderRepo;
    
    @Autowired
    private PaymentClient paymentClient;
    
    @Autowired
    private InventoryClient inventoryClient;

    @Transactional
    public Order processOrder(Order order) {
        // Step 1: Create order locally
        order.setStatus(OrderStatus.PENDING);
        orderRepo.save(order);
        
        try {
            // Step 2: Reserve payment
            paymentClient.reservePayment(order.getId(), order.getTotal());
            
            // Step 3: Reserve inventory
            inventoryClient.reserveItems(order.getId(), order.getItems());
            
            // Step 4: Approve order
            order.setStatus(OrderStatus.APPROVED);
            orderRepo.save(order);
            
        } catch (PaymentException e) {
            // Compensation: Cancel order
            order.setStatus(OrderStatus.CANCELLED);
            orderRepo.save(order);
            throw new SagaFailedException("Payment failed", e);
            
        } catch (InventoryException e) {
            // Compensation: Refund payment, then cancel order
            compensatePayment(order.getId());
            order.setStatus(OrderStatus.CANCELLED);
            orderRepo.save(order);
            throw new SagaFailedException("Inventory failed", e);
        }
        
        return order;
    }
    
    private void compensatePayment(Long orderId) {
        try {
            paymentClient.cancelPayment(orderId);
        } catch (Exception e) {
            // Log for manual intervention
            log.error("Compensation failed for order {}", orderId, e);
        }
    }
}
```

### Payment Service

```java
@RestController
@RequestMapping("/payments")
public class PaymentController {
    
    @Autowired
    private PaymentService paymentService;
    
    @PostMapping("/{orderId}/reserve")
    public ResponseEntity<?> reserve(
            @PathVariable Long orderId,
            @RequestBody BigDecimal amount) {
        
        boolean success = paymentService.reservePayment(orderId, amount);
        
        if (!success) {
            return ResponseEntity.badRequest()
                .body(new ErrorResponse("Insufficient funds"));
        }
        
        return ResponseEntity.ok().build();
    }
    
    @PostMapping("/{orderId}/cancel")
    public ResponseEntity<?> cancel(@PathVariable Long orderId) {
        paymentService.refundPayment(orderId);
        return ResponseEntity.ok().build();
    }
}
```

---

## Реалізація: Choreography (Kafka)

### Order Service

```java
@Service
public class OrderService {
    
    @Autowired
    private OrderRepository orderRepo;
    
    @Autowired
    private KafkaTemplate<String, OrderEvent> kafkaTemplate;
    
    @Transactional
    public Order createOrder(OrderRequest request) {
        Order order = new Order();
        order.setStatus(OrderStatus.PENDING);
        order.setTotal(request.getTotal());
        orderRepo.save(order);
        
        // Publish event
        OrderCreatedEvent event = new OrderCreatedEvent(
            order.getId(), 
            order.getTotal()
        );
        kafkaTemplate.send("order-events", event);
        
        return order;
    }
    
    @KafkaListener(topics = "payment-events")
    public void handlePaymentEvent(PaymentEvent event) {
        Order order = orderRepo.findById(event.getOrderId())
            .orElseThrow();
            
        if (event instanceof PaymentApprovedEvent) {
            order.setStatus(OrderStatus.APPROVED);
        } else if (event instanceof PaymentFailedEvent) {
            order.setStatus(OrderStatus.CANCELLED);
        }
        
        orderRepo.save(order);
    }
}
```

### Payment Service

```java
@Service
public class PaymentService {
    
    @Autowired
    private PaymentRepository paymentRepo;
    
    @Autowired
    private KafkaTemplate<String, PaymentEvent> kafkaTemplate;
    
    @KafkaListener(topics = "order-events")
    @Transactional
    public void handleOrderCreated(OrderCreatedEvent event) {
        try {
            // Local transaction
            Payment payment = new Payment();
            payment.setOrderId(event.getOrderId());
            payment.setAmount(event.getTotal());
            payment.setStatus(PaymentStatus.RESERVED);
            paymentRepo.save(payment);
            
            // Publish success event
            kafkaTemplate.send("payment-events", 
                new PaymentApprovedEvent(event.getOrderId()));
                
        } catch (InsufficientFundsException e) {
            // Publish failure event
            kafkaTemplate.send("payment-events", 
                new PaymentFailedEvent(event.getOrderId(), e.getMessage()));
        }
    }
}
```

---

## Transactional Outbox Pattern

**Проблема:** Dual write — save to DB + send message не атомарні.

```
// ❌ Небезпечно:
orderRepo.save(order);        // 1. Commit DB
kafkaTemplate.send(event);    // 2. Send message
// Що якщо crash між 1 і 2?
```

**Рішення: Outbox Table**

```java
@Transactional
public Order createOrder(OrderRequest request) {
    // Save order
    Order order = new Order();
    orderRepo.save(order);
    
    // Save event to outbox (same transaction)
    OutboxEvent outbox = new OutboxEvent();
    outbox.setAggregateId(order.getId());
    outbox.setType("OrderCreated");
    outbox.setPayload(toJson(new OrderCreatedEvent(order)));
    outboxRepo.save(outbox);
    
    return order;
}

// Окремий процес читає outbox і публікує в Kafka
@Scheduled(fixedDelay = 100)
public void publishOutboxEvents() {
    List<OutboxEvent> events = outboxRepo.findUnpublished();
    for (OutboxEvent event : events) {
        kafkaTemplate.send("order-events", event.getPayload());
        event.setPublished(true);
        outboxRepo.save(event);
    }
}
```

**Альтернатива:** Debezium (CDC) — читає transaction log і публікує зміни.

---

## Обробка помилок

### Idempotency (Ідемпотентність)

Кожна операція має бути безпечною для повторного виклику:

```java
@PostMapping("/{orderId}/reserve")
public ResponseEntity<?> reserve(@PathVariable Long orderId, ...) {
    // Check if already processed
    Optional<Payment> existing = paymentRepo.findByOrderId(orderId);
    if (existing.isPresent()) {
        return ResponseEntity.ok().build(); // Already done
    }
    
    // Process payment
    ...
}
```

### Retry з Exponential Backoff

```java
@Retryable(
    value = {TransientException.class},
    maxAttempts = 3,
    backoff = @Backoff(delay = 1000, multiplier = 2)
)
public void reservePayment(Long orderId, BigDecimal amount) {
    // Call external service
}
```

### Dead Letter Queue (DLQ)

```java
@KafkaListener(topics = "order-events")
public void handle(OrderEvent event) {
    try {
        processEvent(event);
    } catch (Exception e) {
        // Send to DLQ for manual processing
        kafkaTemplate.send("order-events-dlq", event);
    }
}
```

---

## Saga Frameworks

| Framework | Опис |
|-----------|------|
| **Axon Framework** | Event Sourcing + Saga для Spring |
| **Eventuate Tram** | Chris Richardson, Saga orchestration |
| **Temporal** | Durable execution, workflows |
| **Camunda** | BPMN-based orchestration |
| **MassTransit** | .NET message-based Saga |
| **AWS Step Functions** | Serverless orchestration |

### Temporal приклад

```java
@WorkflowInterface
public interface OrderWorkflow {
    @WorkflowMethod
    void processOrder(OrderRequest request);
}

@WorkflowImpl
public class OrderWorkflowImpl implements OrderWorkflow {
    
    private final PaymentActivity paymentActivity = 
        Workflow.newActivityStub(PaymentActivity.class);
    private final InventoryActivity inventoryActivity = 
        Workflow.newActivityStub(InventoryActivity.class);
    
    @Override
    public void processOrder(OrderRequest request) {
        Saga saga = new Saga(new Saga.Options.Builder().build());
        
        try {
            // Step 1: Reserve payment
            saga.addCompensation(
                () -> paymentActivity.refund(request.getOrderId())
            );
            paymentActivity.reserve(request.getOrderId(), request.getAmount());
            
            // Step 2: Reserve inventory
            saga.addCompensation(
                () -> inventoryActivity.release(request.getOrderId())
            );
            inventoryActivity.reserve(request.getOrderId(), request.getItems());
            
        } catch (Exception e) {
            saga.compensate(); // Auto rollback
            throw e;
        }
    }
}
```

---

## Best Practices

### ✅ Рекомендації

| Практика | Опис |
|----------|------|
| **Idempotent operations** | Безпечний retry |
| **Compensation design** | Продумати всі rollback сценарії |
| **Transactional Outbox** | Атомарність DB + messaging |
| **Correlation ID** | Трасування всієї Saga |
| **Timeout handling** | Не чекати вічно |
| **Monitoring** | Метрики для кожного кроку |
| **Manual intervention** | План для невідновлюваних помилок |

### ❌ Антипатерни

| Антипатерн | Проблема |
|------------|----------|
| **Nested Sagas** | Надто складна логіка |
| **Long-running Saga** | Блокування ресурсів |
| **Missing compensation** | Inconsistent state |
| **Synchronous everything** | Tight coupling, timeouts |
| **No idempotency** | Duplicate processing |

---

## Interview Focus 🎯

### Часті питання

1. **Що таке Saga Pattern?**
   - Послідовність локальних транзакцій
   - Compensating transactions для rollback
   - Eventual consistency замість ACID

2. **Choreography vs Orchestration?**
   - Choreography: події, loose coupling, складна відладка
   - Orchestration: координатор, простіше трасування

3. **Як обробляти помилки?**
   - Compensating transactions
   - Idempotency
   - Retry + Dead Letter Queue

4. **Що таке Transactional Outbox?**
   - Запис події в ту ж транзакцію що й бізнес-дані
   - Окремий процес публікує в message broker

5. **Коли НЕ використовувати Saga?**
   - Якщо можна зробити в одному сервісі
   - Якщо потрібен strict ACID
   - Прості CRUD операції

---

## Agent Notes 🤖

### Критичні концепції

1. **Saga = Local transactions + Compensations**
2. **Eventual consistency** — не immediate
3. **Compensating transaction ≠ Rollback** — це логічний undo
4. **Idempotency** — обов'язкова для retry
5. **Pivot transaction** — точка неповернення

### Зв'язок з іншими темами

- **Event Sourcing** — природне поєднання з Saga
- **CQRS** — часто разом
- **Message Brokers** — Kafka, RabbitMQ
- **Circuit Breaker** — fault tolerance
- **Distributed Tracing** — Jaeger, Zipkin
- **API Gateway** — entry point для Saga
