# Apache Kafka: Guaranteed Delivery & Storage Architecture

## Metadata
- **Source:** proselyte.net/kafka-guaranteed-data-delivery
- **Topic:** Kafka internals, message delivery guarantees, storage architecture
- **Relevance:** Backend systems, distributed systems interviews, event-driven architecture

---

## Core Concepts

### Kafka = Distributed Commit Log

Kafka — це **append-only distributed log**, де повідомлення зберігаються на диску та реплікуються між брокерами.

```
Producer → Leader Broker → Replicas → Consumer
              ↓
         Disk (append-only)
```

---

## Message Delivery Guarantees

### Producer Acknowledgments (acks)

| Setting | Behavior | Durability | Latency |
|---------|----------|------------|---------|
| `acks=0` | Не чекає підтвердження | Найгірша (може втратити) | Найшвидша |
| `acks=1` | Чекає запису на лідера | Середня (втрата при падінні лідера) | Швидка |
| `acks=all` | Чекає запису на **всі ISR** | Найкраща (committed) | Найповільніша |

### Committed Message

**Committed** = записано на **всі In-Sync Replicas (ISR)**.

- Консумери бачать тільки committed повідомлення
- Гарантія: якщо хоч одна репліка жива — дані не втрачені

```
Producer → Leader writes → Replicas sync → ACK to Producer
                                              ↓
                                    Consumer reads (only committed)
```

---

## Storage Architecture

### Partition Structure

```
Topic
  └── Partition 0
        ├── Segment 0 (offset 0-999)
        │     ├── 00000000000000000000.log    (data)
        │     ├── 00000000000000000000.index  (offset → position)
        │     └── 00000000000000000000.timeindex
        ├── Segment 1 (offset 1000-1999)
        └── ... (active segment - writes here)
```

### Key Points:

- **Partition** = ordered, immutable log
- **Segment** = файл на диску (default ~1GB або 7 днів)
- **Index files** = швидкий пошук по offset/timestamp
- **Append-only** = ніколи не змінюємо старі дані

### Retention Policies

| Policy | Behavior |
|--------|----------|
| **delete** | Видаляє старі сегменти (default: 7 днів) |
| **compact** | Залишає тільки останнє значення для кожного key |
| **compact+delete** | Компактує, потім видаляє старе |

---

## Replication & Fault Tolerance

### Replication Model

```
Partition P0:
  Broker 1: Leader    ← Producers write here
  Broker 2: Follower  (ISR)
  Broker 3: Follower  (ISR)
```

- **Leader** — приймає записи та читання
- **Followers** — постійно fetch-ать від лідера
- **ISR (In-Sync Replicas)** — репліки, що не відстають

### Leader Election

При падінні лідера:
1. Controller детектує падіння
2. Вибирає нового лідера з ISR
3. Клієнти перенаправляються на нового лідера

**Гарантія:** Новим лідером стає тільки ISR репліка (всі committed дані збережені)

---

## Consumer Model: Pull vs Push

### Kafka = Pull Model

```java
// Consumer сам запитує дані
while (true) {
    ConsumerRecords<K, V> records = consumer.poll(Duration.ofMillis(100));
    // process records
    consumer.commitSync();
}
```

**Чому Pull?**
- Consumer контролює швидкість читання
- Backpressure nature
- Можна робити паузи, recover

---

## Performance Optimizations

### Why Kafka is Fast:

1. **Sequential I/O** — append-only, без random access
2. **Page Cache** — ОС кешує файли, Kafka не дублює
3. **Zero-copy** — sendfile() syscall
4. **Batching** — producer/consumer працюють батчами
5. **No fsync per message** — репликація замість sync на диск

### fsync Strategy

По дефолту Kafka **НЕ робить fsync** на кожне повідомлення:
- Покладається на page cache ОС
- Durability через репликацію
- Якщо всі брокери впадуть одночасно — можлива втрата

---

## Configuration Cheat Sheet

### Producer Settings

```properties
# Durability
acks=all
retries=3
enable.idempotence=true

# Performance
batch.size=16384
linger.ms=5
compression.type=snappy
```

### Broker Settings

```properties
# Replication
default.replication.factor=3
min.insync.replicas=2

# Retention
log.retention.hours=168
log.segment.bytes=1073741824
```

---

## Interview Focus

### Поширені питання:

**Q: Як Kafka гарантує доставку повідомлень?**
A: Через репликацію + acks=all. Повідомлення committed коли записано на всі ISR. Консумери бачать тільки committed повідомлення.

**Q: Що таке ISR?**
A: In-Sync Replicas — репліки, що не відстають від лідера більше ніж replica.lag.time.max.ms. Тільки ISR може стати новим лідером.

**Q: Як Kafka досягає високої продуктивності?**
A: Sequential I/O (append-only), page cache ОС, zero-copy (sendfile), batching, без fsync на кожне повідомлення.

**Q: Pull vs Push model в Kafka?**
A: Pull — консумер сам запитує дані. Переваги: backpressure, consumer контролює швидкість, можна робити паузи.

**Q: Що станеться при падінні лідера?**
A: Controller вибере нового лідера з ISR. Якщо acks=all — жодне committed повідомлення не втрачено.

**Q: Коли можна втратити повідомлення?**
A: 1) acks=0 або acks=1 при падінні лідера. 2) Всі брокери впали одночасно до fsync. 3) Unclean leader election (disabled by default).

---

## Agent Notes

> **Interview tip:** Kafka — класика для distributed systems interviews. Важливо розуміти trade-offs між durability та latency (acks settings).

> **Production wisdom:**
> - Завжди `acks=all` + `min.insync.replicas=2` для критичних даних
> - `enable.idempotence=true` для exactly-once semantics
> - Моніторити ISR shrinking

> **Common mistakes:**
> - acks=1 думаючи що це "надійно"
> - Не розуміння що consumer бачить тільки committed
> - Плутати replication factor з min.insync.replicas

> **Remember:** "Kafka is a distributed commit log, not a message queue"
