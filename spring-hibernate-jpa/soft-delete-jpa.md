# Soft Delete в Spring Boot JPA

## Metadata
- **Source:** proselyte.net/soft-delete-spring-boot-jpa
- **Topic:** Soft Delete, @SQLDelete, @SQLRestriction, Hibernate Filters, JPA
- **Relevance:** Data integrity, audit requirements, practical JPA patterns

---

## Technical Summary

### Що таке Soft Delete

**Soft Delete** — підхід, при якому запис позначається як видалений (флаг `is_deleted = true`), але фізично залишається в БД.

**Переваги:**
- Збереження історії та аудит
- Можливість відновлення даних
- Цілісність зв'язків (FK не порушуються)
- Compliance requirements (закони про зберігання даних)

---

## Implementation Strategies

### Strategy 1: @SQLDelete + @SQLRestriction (Recommended)

**Статичний підхід — завжди активний:**

```java
@Entity
@Table(name = "users")
@SQLDelete(sql = "UPDATE users SET is_deleted = true WHERE id = ?")
@SQLRestriction("is_deleted = false")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    
    @Column(name = "is_deleted")
    private boolean deleted = false;
}
```

**Як працює:**
- `@SQLDelete` — замінює `DELETE` на `UPDATE` при виклику `repository.delete()`
- `@SQLRestriction` — автоматично додає `WHERE is_deleted = false` до ВСІХ запитів

**Результат:**
```sql
-- findById(1)
SELECT * FROM users WHERE id = 1 AND is_deleted = false

-- findAll()
SELECT * FROM users WHERE is_deleted = false

-- delete(user)
UPDATE users SET is_deleted = true WHERE id = 1
```

### Strategy 2: Hibernate Filters (@Filter)

**Динамічний підхід — вмикається за потребою:**

```java
@Entity
@FilterDef(name = "deletedFilter", 
           parameters = @ParamDef(name = "isDeleted", type = Boolean.class))
@Filter(name = "deletedFilter", condition = "is_deleted = :isDeleted")
public class User {
    // fields...
}
```

**Активація:**
```java
Session session = entityManager.unwrap(Session.class);
session.enableFilter("deletedFilter").setParameter("isDeleted", false);

List<User> users = userRepository.findAll(); // Only active users
```

**Переваги фільтрів:**
- Можна вмикати/вимикати динамічно
- Параметризовані умови
- Підходить для multi-tenancy

### Strategy 3: @Where (Deprecated)

```java
@Entity
@Where(clause = "is_deleted = false") // Deprecated since Hibernate 6.3
public class User { ... }
```

⚠️ **Використовуйте @SQLRestriction замість @Where**

---

## Comparison: @SQLRestriction vs @Filter

| Aspect | @SQLRestriction | @Filter |
|--------|-----------------|---------|
| **Activation** | Always active | Manual enable |
| **Parameters** | Static | Dynamic |
| **Use case** | Simple soft delete | Multi-tenancy, role-based |
| **Complexity** | Low | Medium |
| **Risk** | None (automatic) | Forgetting to enable |

### Коли що використовувати:

**@SQLRestriction:**
- Завжди приховувати видалені записи
- Простий soft delete без винятків
- Не потрібен доступ до видалених даних

**@Filter:**
- Іноді потрібно бачити видалені (admin panel)
- Multi-tenant системи (різний tenant_id)
- Role-based filtering
- Складні умови з параметрами

---

## Parent-Child Soft Delete

### Entity Configuration

```java
@Entity
@SQLDelete(sql = "UPDATE parents SET is_deleted = true WHERE id = ?")
@SQLRestriction("is_deleted = false")
public class Parent {
    @Id
    private Long id;
    
    @Column(name = "is_deleted")
    private boolean deleted = false;
    
    @OneToMany(mappedBy = "parent", cascade = CascadeType.ALL)
    @SQLRestriction("is_deleted = false")  // Filter children too!
    private List<Child> children = new ArrayList<>();
}

@Entity
@SQLDelete(sql = "UPDATE children SET is_deleted = true WHERE id = ?")
@SQLRestriction("is_deleted = false")
public class Child {
    @Id
    private Long id;
    
    @Column(name = "is_deleted")
    private boolean deleted = false;
    
    @ManyToOne
    private Parent parent;
}
```

### ⚠️ Important Caveats

**Cascade NOT automatic for soft delete:**
```java
parentRepository.delete(parent);
// Parent.is_deleted = true
// Children.is_deleted = FALSE (unchanged!)
```

Для каскадного soft delete — реалізуйте вручну:
```java
@Transactional
public void softDeleteParent(Long parentId) {
    Parent parent = parentRepository.findById(parentId).orElseThrow();
    parent.getChildren().forEach(child -> child.setDeleted(true));
    parent.setDeleted(true);
    parentRepository.save(parent);
}
```

**orphanRemoval = true проблема:**
- Може фізично видалити orphans, обходячи soft delete
- Тестуйте ретельно або уникайте

---

## Performance: Indexes

```sql
-- Simple index
CREATE INDEX idx_users_deleted ON users (is_deleted);

-- Composite index for common queries
CREATE INDEX idx_users_deleted_tenant ON users (is_deleted, tenant_id);
```

**Важливо:** Без індексу фільтрація по `is_deleted` буде повільною на великих таблицях.

---

## Centralized Filter Management

```java
@Component
public class HibernateFilterService {
    @Autowired
    private EntityManager entityManager;
    
    public void enableSoftDeleteFilter() {
        Session session = entityManager.unwrap(Session.class);
        session.enableFilter("deletedFilter")
               .setParameter("isDeleted", false);
    }
    
    public void enableTenantFilter(Long tenantId) {
        Session session = entityManager.unwrap(Session.class);
        session.enableFilter("tenantFilter")
               .setParameter("tenantId", tenantId);
    }
}
```

Можна викликати в `@ControllerAdvice` або Interceptor.

---

## Best Practices

### 1. Зберігайте час видалення
```java
@Column(name = "deleted_at")
private LocalDateTime deletedAt;

// При видаленні:
entity.setDeletedAt(LocalDateTime.now());
```

### 2. Soft Delete на всіх пов'язаних entities
Якщо Parent має @SQLDelete, Child теж повинен мати.

### 3. Уникайте orphanRemoval з soft delete
```java
// ⚠️ Може фізично видалити!
@OneToMany(orphanRemoval = true)
private List<Child> children;
```

### 4. Тестуйте SQL логування
```properties
spring.jpa.show-sql=true
logging.level.org.hibernate.SQL=DEBUG
```

### 5. Unique constraints
```sql
-- Проблема: unique constraint може конфліктувати
CREATE UNIQUE INDEX idx_users_email ON users (email);

-- Рішення: partial index (PostgreSQL)
CREATE UNIQUE INDEX idx_users_email_active 
ON users (email) WHERE is_deleted = false;
```

---

## Common Mistakes

### 1. Забули @SQLRestriction на колекції
```java
@OneToMany(mappedBy = "parent")
// ❌ Видалені діти все ще повертаються!
private List<Child> children;

@OneToMany(mappedBy = "parent")
@SQLRestriction("is_deleted = false")  // ✅
private List<Child> children;
```

### 2. Native query без фільтра
```java
@Query(value = "SELECT * FROM users", nativeQuery = true)
// ⚠️ @SQLRestriction НЕ застосовується до native queries!
// Потрібно вручну додати WHERE is_deleted = false
```

### 3. Забули enable filter
```java
// Фільтр не включений — повертає ВСІ записи!
List<User> users = userRepository.findAll();
```

### 4. JDBC без врахування soft delete
```java
// JdbcTemplate обходить Hibernate — фільтри не працюють
jdbcTemplate.query("SELECT * FROM users", ...);
// Потрібно вручну: WHERE is_deleted = false
```

---

## Interview Focus

### Поширені питання:

**Q: Що таке soft delete і навіщо він потрібен?**
A: Soft delete — логічне видалення через флаг замість фізичного DELETE. Потрібен для: збереження історії, аудиту, можливості відновлення, дотримання compliance requirements, збереження referential integrity.

**Q: Як реалізувати soft delete в JPA/Hibernate?**
A: Два основних підходи: (1) @SQLDelete + @SQLRestriction — статичний, завжди активний. (2) Hibernate @Filter — динамічний, вмикається за потребою. Перший простіший, другий гнучкіший.

**Q: Різниця між @SQLRestriction і @Filter?**
A: @SQLRestriction — статичне условие, завжди додається до запитів, не можна відключити. @Filter — динамічний, потребує явного enableFilter(), можна параметризувати і вмикати/вимикати.

**Q: Як працює soft delete з parent-child зв'язками?**
A: @SQLDelete НЕ каскадується автоматично. При delete(parent) діти залишаються з is_deleted=false. Потрібно: (1) вручну видаляти дітей, (2) додати @SQLRestriction на колекцію щоб фільтрувати видалених дітей.

**Q: Які проблеми з unique constraints при soft delete?**
A: Якщо email unique і користувач "видалений", новий користувач з таким же email не зможе зареєструватись. Рішення: partial unique index WHERE is_deleted = false.

**Q: Чи працює soft delete з native queries?**
A: @SQLRestriction НЕ застосовується до native queries автоматично. Потрібно вручну додавати WHERE is_deleted = false.

---

## Agent Notes

> **Практична тема:** Soft delete — реальна задача майже в кожному enterprise проекті. Знання нюансів (@Filter vs @SQLRestriction, cascade issues) показує практичний досвід.

> **Interview tip:** Якщо питають про видалення даних — згадайте soft delete як альтернативу. Покаже архітектурне мислення.

> **Типова помилка:** Думати що CascadeType.ALL автоматично soft-delete-не дітей — НІ, тільки фізичне видалення каскадується.

> **PostgreSQL bonus:** Partial indexes (`WHERE is_deleted = false`) — elegant solution для unique constraints з soft delete.
