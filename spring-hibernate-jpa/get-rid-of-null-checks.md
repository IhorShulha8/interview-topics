# Позбавляємось від Null Checks в Java

## METADATA
- **Topic:** Стратегії уникнення NullPointerException, утилітні класи
- **Material Type:** Java Core / Best Practices
- **Tags:** `#java #null #optional #utils #clean-code`
- **Interview Relevance:** Medium

---

## ОСНОВНИЙ КОНСПЕКТ

### Проблема != null перевірок

```java
// Anti-pattern: null checks everywhere
if (user != null) {
    if (user.getAddress() != null) {
        if (user.getAddress().getCity() != null) {
            // finally use the value
        }
    }
}
```

**Проблеми:**
- Захламлений код
- Легко пропустити перевірку
- Погана читабельність

---

### Утилітні класи по типу даних

| Тип | Клас | Метод |
|-----|------|-------|
| String | `StringUtils` | `isEmpty()`, `isBlank()` |
| Object | `ObjectUtils` | `isEmpty()` |
| Collection | `CollectionUtils` | `isEmpty()` |
| Array | `ObjectUtils` | `isEmpty()` |

**Spring/Apache Commons:**

```java
// String
StringUtils.isEmpty(str);   // null or ""
StringUtils.isBlank(str);   // null, "", or whitespace only

// Object
ObjectUtils.isEmpty(obj);   // universal check

// Collection/Map
CollectionUtils.isEmpty(list);   // null or empty
CollectionUtils.isEmpty(map);
```

### ObjectUtils.isEmpty() — під капотом

```java
public static boolean isEmpty(Object obj) {
    if (obj == null) return true;
    if (obj instanceof Optional) return !((Optional<?>) obj).isPresent();
    if (obj instanceof CharSequence) return ((CharSequence) obj).length() == 0;
    if (obj.getClass().isArray()) return Array.getLength(obj) == 0;
    if (obj instanceof Collection) return ((Collection<?>) obj).isEmpty();
    if (obj instanceof Map) return ((Map<?, ?>) obj).isEmpty();
    return false;
}
```

### Нюанс: колекція з null елементами

```java
List<String> list = Collections.singletonList(null);
ObjectUtils.isEmpty(list);  // FALSE! list не пустий

Object[] arr = new Object[] {null, null};
ObjectUtils.isEmpty(arr);   // FALSE!
```

**Перевірка що всі елементи null:**
```java
// List
boolean allNulls = list.stream().allMatch(Objects::isNull);

// Array
boolean allNulls = Arrays.stream(array).allMatch(Objects::isNull);
```

---

### Optional — правильне використання

```java
// Return type
public Optional<User> findById(String id) {
    return Optional.ofNullable(repository.find(id));
}

// Usage
String city = findById("123")
    .map(User::getAddress)
    .map(Address::getCity)
    .orElse("Unknown");

// Strict validation
String value = optional.orElseThrow(
    () -> new IllegalStateException("Value required"));
```

**НЕ використовувати Optional:**
- Як поле класу
- Як параметр методу
- В колекціях `List<Optional<T>>`

---

### Objects utility (java.util.Objects)

```java
// Null checks
Objects.requireNonNull(param, "param must not be null");
Objects.isNull(obj);
Objects.nonNull(obj);

// Safe equals
Objects.equals(a, b);  // handles null

// Hash
Objects.hash(field1, field2, field3);
```

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**Optional overhead:**
- Object allocation для кожного Optional
- Не для hot paths з мільйонами викликів
- Для API boundaries — OK

**@Nullable vs @NonNull annotations:**
```java
public void process(@NonNull String input) { }
```
- Compile-time checks (з IDE/compiler plugins)
- Документація намірів
- NullAway, Checker Framework

**Kotlin interop:**
- Kotlin має nullable types `String?`
- Java API з Kotlin — уважно з nullability

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "Як уникнути NPE?"
- "Коли використовувати Optional?"
- "Різниця isEmpty vs isBlank?"

**Follow-up:**
- "Чому Optional не для полів?"
- "Як перевірити що колекція не null і не пуста?"

**Де помиляються:**
- Використовують Optional.get() без перевірки
- Optional як параметр методу
- Забувають про колекції з null елементами

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:** Стаття поверхнева, варто знати:
> - **Null Object Pattern:**
>   ```java
>   interface Discount { double apply(double price); }
>   class NoDiscount implements Discount {
>       double apply(double price) { return price; }
>   }
>   ```
> - **Fail-fast:** `Objects.requireNonNull()` на початку методу
> - **Optional best practices:**
>   - `orElseGet()` для lazy default (замість `orElse()`)
>   - `ifPresentOrElse()` для branching
>   - `stream()` для інтеграції з streams
> - **Record + validation:**
>   ```java
>   public record User(String name) {
>       public User {
>           Objects.requireNonNull(name);
>       }
>   }
>   ```
