# Database Normalization: 1NF to 5NF

## Metadata
- **Source:** proselyte.net/db-normalization-for-devs
- **Topic:** Database Normalization, Normal Forms (1NF-5NF), Database Design
- **Relevance:** Essential DB knowledge, interview classic, data modeling

---

## Що таке нормалізація

**Нормалізація** — процес організації даних у реляційній БД для усунення надлишковості та аномалій.

**Мета:** Кожен факт зберігається в одному місці.

### Аномалії без нормалізації

| Anomaly | Description | Example |
|---------|-------------|---------|
| **Update** | Зміна в одному місці не відображається в інших | Перейменування товару в різних таблицях |
| **Insert** | Неможливо додати дані без зв'язаних | Не можна додати замовлення без товару |
| **Delete** | Видалення записів втрачає пов'язану інформацію | Видалення останнього співробітника відділу видаляє відділ |

---

## Normal Forms Summary

| NF | Rule | Eliminates |
|----|------|------------|
| **1NF** | Атомарні значення, немає повторюваних груп | Списки в комірках, повторювані колонки |
| **2NF** | 1NF + повна залежність від ключа | Часткові залежності |
| **3NF** | 2NF + немає транзитивних залежностей | Транзитивні залежності |
| **BCNF** | Строгіша 3NF | Усі неключові → ключ |
| **4NF** | BCNF + немає багатозначних залежностей | Незалежні списки |
| **5NF** | 4NF + немає join dependencies | Складні 3+ зв'язки |

---

## 1NF: First Normal Form

### Правило
- Кожне поле містить **атомарне** (неподільне) значення
- Немає **повторюваних груп** колонок
- Є первинний ключ

### Порушення 1NF

```
❌ orders (order_id, customer, product1, product2, product3)
```

Проблеми:
- Що якщо 4+ товарів?
- Пошук по товарах складний

### Рішення

```sql
-- ✅ 1NF: Розбиваємо на дві таблиці
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    order_date DATE,
    customer_name VARCHAR,
    customer_city VARCHAR
);

CREATE TABLE order_items (
    item_id SERIAL PRIMARY KEY,
    order_id INT REFERENCES orders(order_id),
    product_name VARCHAR,
    product_price DECIMAL,
    quantity INT
);
```

---

## 2NF: Second Normal Form

### Правило
- 1NF + **кожен неключовий атрибут повністю залежить від усього ключа**
- Немає часткових залежностей

### Порушення 2NF

В `order_items`: `product_name`, `product_price` залежать тільки від товару, не від `order_id`.

### Рішення

```sql
-- ✅ 2NF: Виносимо товари в окрему таблицю
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    product_name VARCHAR,
    product_price DECIMAL
);

CREATE TABLE order_items (
    item_id SERIAL PRIMARY KEY,
    order_id INT REFERENCES orders(order_id),
    product_id INT REFERENCES products(product_id),
    quantity INT
);
```

---

## 3NF: Third Normal Form

### Правило
- 2NF + **немає транзитивних залежностей**
- Неключові атрибути залежать тільки від ключа, не від інших неключових

### Порушення 3NF

В `orders`: `customer_name`, `customer_city` залежать від клієнта, не від замовлення.

```
order_id → customer_id → customer_name, customer_city
         (транзитивна залежність)
```

### Рішення

```sql
-- ✅ 3NF: Виносимо клієнтів
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    customer_name VARCHAR,
    customer_city VARCHAR
);

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    order_date DATE,
    customer_id INT REFERENCES customers(customer_id)
);
```

---

## BCNF: Boyce-Codd Normal Form

### Правило
- Строгіша версія 3NF
- **Кожна функціональна залежність X → Y: X є суперключем**
- Детермінантами можуть бути тільки ключі

### Приклад порушення

```
Schedule (course, teacher, room)
```

Залежності:
- course → teacher (один курс = один викладач)
- teacher → course (один викладач = один курс)

Ключ: (course, room) або (teacher, room)

### Рішення

```sql
-- ✅ BCNF: Розділяємо
CREATE TABLE course_teachers (
    course_id INT PRIMARY KEY,
    teacher_id INT
);

CREATE TABLE teacher_rooms (
    teacher_id INT,
    room_id INT,
    PRIMARY KEY (teacher_id, room_id)
);
```

---

## 4NF: Fourth Normal Form

### Правило
- BCNF + **немає багатозначних залежностей**
- Незалежні списки зберігаються окремо

### Порушення 4NF

```
❌ product_category_tag (product_id, category, tag)
```

Категорії та теги **незалежні** одне від одного. Якщо продукт має 3 категорії і 5 тегів → 15 рядків замість 3+5=8.

### Рішення

```sql
-- ✅ 4NF: Окремі таблиці для незалежних зв'язків
CREATE TABLE product_categories (
    product_id INT REFERENCES products,
    category_id INT REFERENCES categories,
    PRIMARY KEY (product_id, category_id)
);

CREATE TABLE product_tags (
    product_id INT REFERENCES products,
    tag_id INT REFERENCES tags,
    PRIMARY KEY (product_id, tag_id)
);
```

---

## 5NF: Fifth Normal Form

### Правило
- 4NF + **немає join dependencies**
- Таблиця не розкладається на менші частини без втрат

### Приклад

```
❌ supplier_part_consumer (supplier_id, part_id, consumer_id)
```

Три незалежні зв'язки:
- Постачальник → Деталі
- Деталі → Споживачі
- Постачальник → Споживачі

### Рішення

```sql
-- ✅ 5NF: Три окремі зв'язки
CREATE TABLE supplier_parts (
    supplier_id INT, part_id INT,
    PRIMARY KEY (supplier_id, part_id)
);

CREATE TABLE part_consumers (
    part_id INT, consumer_id INT,
    PRIMARY KEY (part_id, consumer_id)
);

CREATE TABLE supplier_consumers (
    supplier_id INT, consumer_id INT,
    PRIMARY KEY (supplier_id, consumer_id)
);
```

---

## Practical Guidelines

### На практиці достатньо 3NF/BCNF

| Level | When to use |
|-------|-------------|
| **3NF** | 99% випадків — достатньо |
| **BCNF** | Кілька candidate keys |
| **4NF** | Явні незалежні many-to-many |
| **5NF** | Теоретично, рідко на практиці |

### Денормалізація (коли порушувати)

Іноді **навмисно** порушують NF для продуктивності:
- Кешування розрахованих значень
- Зменшення JOIN-ів у read-heavy системах
- OLAP / Data Warehouse

```sql
-- Денормалізація: дублюємо customer_name у orders для швидкості
-- Ціна: аномалія оновлення (треба оновлювати в двох місцях)
```

---

## E-commerce Schema Example (3NF)

```sql
-- Customers
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    email VARCHAR UNIQUE,
    city VARCHAR
);

-- Products
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    category_id INT REFERENCES categories
);

-- Categories
CREATE TABLE categories (
    category_id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL
);

-- Orders
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES customers,
    order_date TIMESTAMP DEFAULT NOW(),
    status VARCHAR DEFAULT 'pending'
);

-- Order Items (Many-to-Many: Orders ↔ Products)
CREATE TABLE order_items (
    order_id INT REFERENCES orders,
    product_id INT REFERENCES products,
    quantity INT NOT NULL,
    price_at_order DECIMAL(10,2),  -- Snapshot ціни
    PRIMARY KEY (order_id, product_id)
);
```

---

## Interview Focus

### Поширені питання:

**Q: Що таке нормалізація і навіщо вона потрібна?**
A: Процес організації даних для усунення надлишковості та аномалій. Мета — кожен факт зберігається в одному місці. Переваги: data integrity, легше оновлювати, менше місця.

**Q: Поясніть 1NF, 2NF, 3NF простими словами.**
A: 1NF — атомарні значення, немає списків у комірках. 2NF — всі неключові залежать від УСЬОГО ключа. 3NF — немає транзитивних залежностей (A→B→C).

**Q: Що таке транзитивна залежність?**
A: Коли неключовий атрибут залежить від іншого неключового. Приклад: order_id → customer_id → customer_name. Рішення: винести customer в окрему таблицю.

**Q: Різниця між 3NF і BCNF?**
A: BCNF строгіша — вимагає щоб ВСІ детермінанти були ключами. 3NF допускає залежності від частини альтернативного ключа.

**Q: Коли варто денормалізувати?**
A: Read-heavy системи, OLAP/аналітика, кешування. Приймаємо trade-off: швидкість читання vs складність оновлення + ризик inconsistency.

**Q: До якої форми зазвичай нормалізують?**
A: 3NF або BCNF достатньо для 99% OLTP систем. 4NF/5NF — рідко, більше теоретичні.

---

## Agent Notes

> **Interview tip:** Нормалізація — класика DB interview. Важливо знати 1NF-3NF та вміти пояснити на прикладах.

> **Практична порада:** Завжди починайте з нормалізованої схеми. Денормалізуйте тільки коли є доведена проблема з performance.

> **Common mistakes:**
> - Зберігання списків через кому в одній колонці (порушення 1NF)
> - Дублювання customer info в orders (порушення 3NF)
> - Over-normalization — занадто багато таблиць для простих даних

> **Rule of thumb:** Якщо бачите дублювання даних — ймовірно, потрібна нормалізація.
