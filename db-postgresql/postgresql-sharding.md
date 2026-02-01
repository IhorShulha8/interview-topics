# PostgreSQL Sharding: Architecture & Algorithms

## Metadata
- **Source:** proselyte.net/sharding-postgresql
- **Topic:** Database Sharding, Horizontal Scaling, Distributed Systems
- **Relevance:** System Design interviews, scaling databases, production architecture

---

## Що таке Sharding

**Sharding** — метод горизонтального масштабування, коли дані розподіляються між кількома серверами. Кожен сервер зберігає лише частину (шард) загальної бази.

### Sharding vs Replication vs Partitioning

| Aspect | Sharding | Replication | Partitioning |
|--------|----------|-------------|--------------|
| **Data** | Унікальна частина на кожному вузлі | Повна копія на кожному вузлі | Частини в одній БД |
| **Servers** | Кілька незалежних | Master + Replicas | Один сервер |
| **Scales** | Write + Read + Storage | Read only | Нічого (оптимізує) |
| **Complexity** | Висока | Низька | Низька |

---

## Sharding Algorithms

### 1. Range-Based Sharding

```
user_id 1-1,000,000      → Shard 1
user_id 1,000,001-2M     → Shard 2
user_id 2,000,001+       → Shard 3
```

**Pros:**
- Простота розуміння
- Ефективні range queries
- Добре для time-series даних

**Cons:**
- Hot spots (неравномірна нагрузка)
- Resharding при зростанні

### 2. Hash-Based Sharding

```
shard_id = hash(user_id) % num_shards

user_id=2001 → hash=548291 → 548291 % 3 = 2 → Shard 2
```

**Pros:**
- Рівномірний розподіл навантаження
- Немає hot spots

**Cons:**
- Range queries на всі шарди
- Resharding при додаванні шардів
- Consistent hashing для мітігації

### 3. Directory-Based Sharding

```
┌─────────────┐
│  Catalog    │
│ user_id=123 │ → Shard 1
│ user_id=456 │ → Shard 2
└─────────────┘
```

**Pros:**
- Гнучкість (можна переміщати окремих користувачів)
- Custom routing logic

**Cons:**
- Single point of failure (каталог)
- Додатковий lookup

### 4. Geographic Sharding

```
region=EU   → EU Datacenter
region=US   → US Datacenter
region=APAC → Asia Datacenter
```

**Use case:** Low latency для глобальних додатків

---

## Sharding Architecture

```
┌──────────┐      ┌────────────┐      ┌─────────┐
│  Client  │ ──── │  Router/   │ ──── │ Shard 1 │
│          │      │ Coordinator│      │ Shard 2 │
└──────────┘      └────────────┘      │ Shard 3 │
                                      └─────────┘
```

**Router** визначає шард по shard key і перенаправляє запит.

---

## PostgreSQL Sharding Approaches

### 1. Manual (Application-Level)

```java
// Application decides which shard to use
int shardId = userId % NUM_SHARDS;
DataSource ds = shardDataSources.get(shardId);
// Execute query on selected shard
```

**Pros:** Full control, no dependencies
**Cons:** Complex, no cross-shard joins/transactions

**Used by:** Instagram, AliExpress, Asana

### 2. Citus Extension

```sql
-- Create distributed table
CREATE EXTENSION citus;
CREATE TABLE orders (...);
SELECT create_distributed_table('orders', 'user_id');
```

- **Coordinator node** + **Worker nodes**
- Transparent sharding
- Supports distributed queries, 2PC
- Reference tables (broadcast)
- Co-located tables (same shard key)

### 3. Foreign Data Wrapper (FDW)

```sql
-- Parent table with partitions as foreign tables
CREATE TABLE orders (
    order_id INT,
    user_id INT,
    ...
) PARTITION BY HASH(user_id);

-- Each partition is a foreign table on remote server
CREATE FOREIGN TABLE orders_0
    PARTITION OF orders FOR VALUES WITH (MODULUS 2, REMAINDER 0)
    SERVER shard0_server;
```

**Limitations:**
- No full query pushdown
- No automatic rebalancing
- Manual DDL on each shard
- Limited distributed transactions

---

## Sharding Pros & Cons

### ✅ Advantages

1. **Horizontal scaling** — більше серверів = більше throughput
2. **Storage scaling** — вийти за межі одного диска
3. **Geographic locality** — дані ближче до користувачів
4. **Fault isolation** — падіння одного шарда не втрачає все

### ❌ Disadvantages

1. **Complexity** — багато компонентів, більше точок відмови
2. **No global constraints** — UNIQUE, FK між шардами
3. **Distributed transactions** — 2PC повільний, eventual consistency
4. **Cross-shard queries** — scatter-gather, повільні агрегати
5. **Resharding** — складна міграція при зміні топології
6. **Hot shards** — неправильний shard key

---

## Shard Key Selection

### Good Shard Key:

- **High cardinality** — багато унікальних значень
- **Even distribution** — рівномірний розподіл
- **Query affinity** — більшість запитів фільтрують по цьому ключу
- **Immutable** — не змінюється

### Examples:

| Domain | Good Key | Bad Key |
|--------|----------|---------|
| Multi-tenant SaaS | tenant_id | created_at (hot spot) |
| E-commerce | user_id | order_status |
| Social Network | user_id | country (uneven) |

---

## Distributed Transactions

### Options:

| Type | Consistency | Performance | Use Case |
|------|-------------|-------------|----------|
| **Local** | Single shard only | Fast | Default, most cases |
| **2PC (XA)** | Strong (ACID) | Slow | Financial, critical |
| **BASE/Saga** | Eventual | Medium | High throughput |

### Best Practice:
Design data model so transactions are **local to one shard**.

```java
// All order data for one user on same shard
public void createOrder(long userId, Order order) {
    // userId determines shard
    // All order tables co-located by userId
}
```

---

## Apache ShardingSphere

### Architecture

```yaml
dataSources:
  shard0_master:
    jdbcUrl: jdbc:postgresql://server1:5432/db0
  shard0_replica:
    jdbcUrl: jdbc:postgresql://server2:5432/db0
  shard1_master:
    jdbcUrl: jdbc:postgresql://server3:5432/db1

rules:
- !SHARDING
  tables:
    orders:
      actualDataNodes: shard${0..1}.orders_${0..1}
      databaseStrategy:
        standard:
          shardingColumn: user_id
          shardingAlgorithmName: db_hash
  shardingAlgorithms:
    db_hash:
      type: INLINE
      props:
        algorithm-expression: shard${user_id % 2}

- !READWRITE_SPLITTING
  dataSources:
    shard0:
      writeDataSourceName: shard0_master
      readDataSourceNames: [shard0_replica]
```

### Spring Boot Integration

```java
@Service
public class OrderService {

    @Transactional
    @ShardingTransactionType(TransactionType.XA)  // For cross-shard
    public void transferBetweenShards(Order from, Order to) {
        // ShardingSphere coordinates 2PC
    }
}
```

---

## Interview Focus

### Поширені питання:

**Q: Що таке sharding і навіщо потрібен?**
A: Горизонтальне масштабування БД — розподіл даних між кількома серверами. Кожен сервер зберігає частину даних (шард). Потрібен коли: один сервер не справляється з навантаженням, дані не поміщаються на один диск, потрібна geographic locality.

**Q: Різниця між sharding і replication?**
A: Replication — копії однакових даних на кількох серверах (масштабує читання). Sharding — різні частини даних на різних серверах (масштабує все). Часто комбінують: кожен шард має свої репліки.

**Q: Як вибрати shard key?**
A: High cardinality (багато значень), even distribution (рівномірно), query affinity (більшість запитів по цьому ключу), immutable. Приклад: user_id для multi-tenant SaaS.

**Q: Проблеми з cross-shard queries?**
A: JOINs між шардами — scatter-gather (запит на всі шарди, агрегація результатів). Рішення: денормалізація, co-located tables (однаковий shard key), reference tables (broadcast).

**Q: Як працюють розподілені транзакції?**
A: 2PC (XA) — coordinator збирає prepare від всіх, потім commit/rollback. Повільно, але ACID. Альтернатива: Saga pattern (eventual consistency), compensating transactions.

**Q: Що таке hot shard?**
A: Шард з непропорційно високим навантаженням (неправильний shard key). Рішення: resharding, consistent hashing, краще планування ключа.

---

## Agent Notes

> **System Design tip:** Sharding — це завжди про trade-offs. Важливо показати розуміння коли sharding потрібен (і коли ні).

> **Interview signal:** Знання про 2PC, eventual consistency, CAP theorem показує глибину.

> **Production wisdom:**
> - Start with replication, shard only when needed
> - Design shard key carefully upfront
> - Local transactions >> distributed transactions
> - Monitor for hot shards

> **Common mistakes:**
> - Premature sharding (unnecessary complexity)
> - Wrong shard key (hot spots)
> - Ignoring cross-shard query patterns
> - Not planning for resharding

> **Rule of thumb:** "Sharding is a solution to have when you need it, not before"
