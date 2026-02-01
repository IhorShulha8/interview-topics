# Apache Kafka: Message Ordering Guarantees

## Metadata
- **Source:** proselyte.net/kafka-ordering-guarantees
- **Topic:** Kafka ordering, partitions, consumer groups, rebalancing
- **Relevance:** Distributed systems design, microservices, event-driven architecture

---

## Core Ordering Guarantee

### Kafka guarantees order **ONLY within a single partition**

```
Partition 0: [A] → [B] → [C] → [D]
                 ↓
Consumer reads: A, B, C, D (strict order)
```

**NO global ordering** across partitions!

---

## Message Key = Partition Assignment

### How partitioning works:

```java
// Producer sends with key
kafkaTemplate.send("UserEvents", userId, eventPayload);

// Kafka computes: partition = hash(userId) % numPartitions
// Same key → Same partition → Same order
```

### Best Practice:
Використовуйте **business ID** як ключ (userId, orderId, etc.)

| Domain | Good Key | Why |
|--------|----------|-----|
| E-commerce | orderId | All events for one order in sequence |
| Banking | accountId | Transaction ordering per account |
| User Activity | userId | User actions in order |

---

## Consumer Groups & Partitions

### Rule: 1 Partition = 1 Consumer (at any moment)

```
Topic: UserEvents (3 partitions)
Consumer Group: UserEventProcessor

  P0 ──→ Consumer A
  P1 ──→ Consumer B  
  P2 ──→ Consumer C
```

- Якщо consumers > partitions → деякі consumers idle
- Якщо consumers < partitions → один consumer читає кілька partitions

---

## Rebalancing Problem

### What triggers rebalance:
- Consumer joins group
- Consumer leaves/crashes
- Partition count changes

### Eager Rebalancing (old):

```
1. ALL consumers STOP
2. ALL partitions REVOKED
3. New assignment calculated
4. Resume with new assignment
```

**Problems:**
- Processing pause (latency spike)
- Potential duplicate processing
- State migration overhead

### Cooperative Rebalancing (new):

```
1. Only AFFECTED partitions revoked
2. Incremental reassignment
3. Other partitions continue working
```

---

## Partition Assignment Strategies

| Strategy | Behavior | Migration | Best For |
|----------|----------|-----------|----------|
| **RangeAssignor** | Splits by ranges | Medium | Default, simple |
| **RoundRobinAssignor** | Round-robin all | High | Load balance |
| **StickyAssignor** | Minimizes changes | Low | Stateful, ordering |
| **CooperativeStickyAssignor** | Sticky + incremental | Lowest | **Production recommended** |

### Configure in Spring Boot:

```yaml
spring:
  kafka:
    consumer:
      properties:
        partition.assignment.strategy: org.apache.kafka.clients.consumer.CooperativeStickyAssignor
```

---

## Ordering Violations & Solutions

### Problem 1: Parallel processing during rebalance

```
Consumer A processing message X...
   ↓ rebalance triggered
Consumer B starts processing X (duplicate!)
```

**Solution:** Proper `onPartitionsRevoked` handling

```java
@Override
public void onPartitionsRevoked(Collection<TopicPartition> partitions) {
    // 1. Stop processing
    // 2. Commit offsets
    // 3. Flush buffers
}
```

### Problem 2: Long processing → Rebalance

```
max.poll.interval.ms = 300000 (5 min default)

If processing takes longer → consumer considered dead → rebalance
```

**Solutions:**
- Increase `max.poll.interval.ms`
- Use `pause()`/`resume()` for long tasks
- Break into smaller chunks

### Problem 3: Duplicate processing

**Solution: Idempotent processing**

```java
@KafkaListener(topics = "orders")
public void process(OrderEvent event) {
    // Check if already processed
    if (processedEventRepository.exists(event.getId())) {
        return; // Skip duplicate
    }
    
    // Process and mark as done
    processOrder(event);
    processedEventRepository.save(event.getId());
}
```

---

## Static Group Membership

### Problem: Frequent restarts cause rebalances

**Solution:** `group.instance.id`

```yaml
spring:
  kafka:
    consumer:
      properties:
        group.instance.id: ${HOSTNAME}
```

- Consumer restarts with same ID → no rebalance
- Kafka remembers partition assignment

**Caveat:** If consumer dies permanently, partition "stuck" until `session.timeout.ms`

---

## Best Practices Summary

### ✅ Do:

1. **Use message keys** for related events
2. **CooperativeStickyAssignor** for production
3. **Idempotent processing** (expect duplicates)
4. **Proper RebalanceListener** implementation
5. **Static membership** for stable deployments
6. **Monitor rebalances** in logs

### ❌ Don't:

1. Expect global ordering across partitions
2. Process longer than `max.poll.interval.ms`
3. Mix eager and cooperative consumers in same group
4. Change partition count frequently

---

## Interview Focus

### Поширені питання:

**Q: Як Kafka гарантує порядок повідомлень?**
A: Тільки в рамках однієї partition. Повідомлення з однаковим key завжди йдуть в одну partition завдяки hash(key) % numPartitions.

**Q: Що таке rebalancing і коли відбувається?**
A: Перерозподіл partitions між consumers. Відбувається при: join/leave consumer, crash, зміна кількості partitions.

**Q: Чому StickyAssignor краще для ordering?**
A: Мінімізує міграцію partitions. Менше переміщень = менше дублікатів = краще ordering. CooperativeStickyAssignor ще краще — incremental rebalance.

**Q: Як уникнути duplicate processing?**
A: Idempotent consumers: зберігати processed event IDs, перевіряти перед обробкою. Або Kafka Transactions для exactly-once.

**Q: Як обробляти довгі повідомлення без rebalance?**
A: Збільшити `max.poll.interval.ms`, або використовувати `pause()`/`resume()` щоб продовжувати heartbeats.

---

## Agent Notes

> **Interview tip:** Питання про ordering — класика Kafka interviews. Важливо показати розуміння trade-off між ordering і parallelism.

> **Production wisdom:**
> - Завжди використовуйте keys для business events
> - CooperativeStickyAssignor — default для production
> - Моніторьте rebalance частоту

> **Common mistakes:**
> - Очікувати global ordering
> - Ігнорувати duplicate handling
> - Не налаштовувати max.poll.interval.ms для heavy processing

> **Design pattern:** "Partition per aggregate" — всі події одного aggregate (Order, User) в одній partition
