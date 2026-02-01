# Apache Kafka: Extended Capabilities

## Metadata
- **Source:** proselyte.net/kafka-extended-abilitites
- **Topic:** Kafka Connect, CQRS, DLQ, Transactions, Load Testing
- **Relevance:** Production Kafka, event-driven architecture, fintech systems

---

## Kafka Connect

### What is it?
Framework для інтеграції зовнішніх систем без написання коду.

```
┌─────────────┐     ┌───────────────┐     ┌─────────────┐
│ PostgreSQL  │ ──→ │ Kafka Connect │ ──→ │ Kafka Topic │
│ MongoDB     │     │  (Source)     │     │             │
└─────────────┘     └───────────────┘     └─────────────┘

┌─────────────┐     ┌───────────────┐     ┌─────────────┐
│ Kafka Topic │ ──→ │ Kafka Connect │ ──→ │ Elasticsearch│
│             │     │  (Sink)       │     │ S3, etc.    │
└─────────────┘     └───────────────┘     └─────────────┘
```

### Source Connector Example (PostgreSQL)

```json
{
   "name": "postgres-source",
   "config": {
       "connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
       "connection.url": "jdbc:postgresql://db:5432/payments",
       "table.whitelist": "transactions",
       "mode": "timestamp+incrementing",
       "timestamp.column.name": "updated_at",
       "incrementing.column.name": "id",
       "topic.prefix": "postgres-"
   }
}
```

### Modes:
| Mode | Description |
|------|-------------|
| **bulk** | Періодична вибірка всієї таблиці |
| **incrementing** | Тільки нові рядки (по auto-increment ID) |
| **timestamp** | Зміни по timestamp колонці |
| **timestamp+incrementing** | Комбінація (рекомендовано) |

---

## CQRS with Kafka

### Pattern Overview

```
┌───────────────┐      ┌─────────┐      ┌───────────────┐
│ Command       │ ──→  │ Kafka   │ ──→  │ Query         │
│ Service       │      │ (Events)│      │ Service       │
│ (Write)       │      └─────────┘      │ (Read)        │
└───────────────┘                       └───────────────┘
        ↓                                       ↓
  Write to                              Read from
  Event Log                             Materialized View
```

### Kafka Streams Aggregation

```java
StreamsBuilder builder = new StreamsBuilder();
KStream<String, Transaction> transactions = 
    builder.stream("transactions");

// Aggregate balance per account
KTable<String, Double> balances = transactions
    .groupByKey()
    .aggregate(
        () -> 0.0,  // initial
        (accountId, txn, balance) -> balance + txn.getAmount(),
        Materialized.with(Serdes.String(), Serdes.Double())
    );

// Output to topic
balances.toStream().to("account-balances");
```

### Benefits:
- **Scalability** — читання і запис масштабуються окремо
- **Performance** — запити по pre-computed view
- **Resilience** — events зберігаються в Kafka при падінні read service

### Trade-off:
**Eventually Consistent** — баланс оновиться через мілісекунди після транзакції

---

## Dead Letter Queue (DLQ)

### Problem:
Що робити з повідомленнями, які не вдалося обробити?

### Solution: DLQ Pattern

```
┌─────────────┐     ┌──────────┐
│ Main Topic  │ ──→ │ Consumer │
└─────────────┘     └────┬─────┘
                         │
              ┌──────────┴──────────┐
              │                     │
              ↓                     ↓
        [Success]             [Error]
         commit                  │
                                 ↓
                         ┌──────────────┐
                         │ DLQ Topic    │
                         │ (for review) │
                         └──────────────┘
```

### Implementation (Consumer)

```python
for msg in consumer:
    try:
        process(msg.value)
        consumer.commit()
    except Exception as e:
        # Send to DLQ with error context
        dlq_producer.send("payments_DLQ", 
                         key=msg.key, 
                         value=msg.value,
                         headers={"error": str(e)})
        consumer.commit()  # Skip bad message
```

### Kafka Connect DLQ

```json
{
  "errors.tolerance": "all",
  "errors.deadletterqueue.topic.name": "my_connect_DLQ",
  "errors.deadletterqueue.context.headers.enable": "true"
}
```

### DLQ Best Practices:
- **Monitor** DLQ topic (alerts on new messages)
- **Analyze** failures (dashboards, logs)
- **Retry** when appropriate (transient errors)
- **Manual review** for data issues

---

## Exactly-Once Transactions

### Problem:
At-least-once delivery може призвести до дублікатів.

### Solution: Kafka Transactions

```java
Properties props = new Properties();
props.put("transactional.id", "payment-service-1");
props.put("enable.idempotence", "true");

KafkaProducer<String, Event> producer = new KafkaProducer<>(props);
producer.initTransactions();

try {
    producer.beginTransaction();
    
    // Send multiple messages atomically
    producer.send(new ProducerRecord<>("accounts", fromAccount, debitEvent));
    producer.send(new ProducerRecord<>("accounts", toAccount, creditEvent));
    
    // Include consumer offset in transaction
    producer.sendOffsetsToTransaction(offsets, "consumer-group");
    
    producer.commitTransaction();
} catch (Exception e) {
    producer.abortTransaction();
}
```

### Key Components:

| Component | Role |
|-----------|------|
| `transactional.id` | Унікальний ID продюсера |
| `enable.idempotence` | Запобігає дублікатам |
| `sendOffsetsToTransaction` | Атомарний commit offset |
| `read_committed` | Consumer бачить тільки committed |

### Transaction Flow:

```
Producer                    Coordinator               Broker
   │                            │                        │
   ├─ beginTransaction() ──────→│                        │
   ├─ send(msg1) ───────────────┼───────────────────────→│
   ├─ send(msg2) ───────────────┼───────────────────────→│
   ├─ commitTransaction() ─────→│                        │
   │                            ├── Prepare ────────────→│
   │                            ├── Commit ─────────────→│
   │←── ACK ────────────────────┤                        │
```

### Consumer Isolation:

```yaml
# Consumer config
isolation.level: read_committed  # See only committed transactions
```

---

## Load Testing Kafka

### Built-in Tools

```bash
# Producer performance test
kafka-producer-perf-test.sh \
  --topic perf_test \
  --num-records 1000000 \
  --record-size 200 \
  --throughput -1 \
  --producer-props bootstrap.servers=localhost:9092 acks=all

# Consumer performance test
kafka-consumer-perf-test.sh \
  --topic perf_test \
  --messages 1000000 \
  --broker-list localhost:9092
```

### k6 with xk6-kafka

```javascript
import { Writer, Reader } from 'k6/x/kafka';

export const options = {
  vus: 50,
  duration: '30s'
};

export default function () {
  const writer = new Writer({ brokers: ['localhost:9092'], topic: 'test' });
  writer.produce({ value: `ping-${__VU}-${__ITER}` });
}
```

### Key Metrics:

| Metric | What to watch |
|--------|---------------|
| **Throughput** | msg/sec, bytes/sec |
| **Latency** | p95, p99 latency |
| **Consumer Lag** | Unprocessed messages |
| **Error Rate** | Failed produces/consumes |

---

## Interview Focus

### Поширені питання:

**Q: Що таке Kafka Connect?**
A: Framework для інтеграції зовнішніх систем (БД, файлові системи) з Kafka без коду. Source connectors читають дані в Kafka, Sink connectors виписують з Kafka.

**Q: Як Kafka підходить для CQRS?**
A: Kafka як event log між write і read сервісами. Write публікує events, Read будує materialized views. Eventually consistent, але scalable.

**Q: Що таке DLQ і навіщо потрібен?**
A: Dead Letter Queue — окремий топік для повідомлень, які не вдалося обробити. Дозволяє не втрачати дані і не блокувати основний потік.

**Q: Як працюють транзакції в Kafka?**
A: Producer з transactional.id може atomically записати кілька повідомлень. Coordinator робить 2PC. Consumer з read_committed бачить тільки committed.

**Q: Коли використовувати exactly-once?**
A: Фінансові операції, платежі — де дублікати критичні. Trade-off: трохи повільніше через coordination overhead.

---

## Agent Notes

> **Production tip:** Kafka Connect — must-have для CDC (Change Data Capture) з legacy БД.

> **CQRS wisdom:** Завжди враховуйте eventual consistency в UI/UX. Показуйте "processing" status.

> **DLQ pattern:** Без моніторингу DLQ — безглуздо. Налаштуйте alerts.

> **Transaction gotcha:** Kafka transactions працюють тільки в межах одного Kafka cluster. Для cross-system — Outbox pattern.

> **Load testing:** Тестуйте не тільки happy path, але й failure scenarios (broker down, network partition).
