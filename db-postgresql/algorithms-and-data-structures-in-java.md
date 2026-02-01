# Алгоритми та структури даних в Java

## METADATA
- **Topic:** Основи алгоритмів, Big-O нотація, базові структури
- **Material Type:** Java Core / Fundamentals
- **Tags:** `#java #algorithms #data-structures #big-o #complexity #search #sort`
- **Interview Relevance:** High

---

## ОСНОВНИЙ КОНСПЕКТ

### Структура даних — визначення

**Структура даних** — програмна одиниця для зберігання та обробки логічно пов'язаних даних.

**Приклади:** масив, список, HashMap, дерево, граф, клас User

### Алгоритм — визначення

**Алгоритм** — набір інструкцій для досягнення результату.

**Вимоги:**
- Кінцева кількість кроків
- Чіткі інструкції
- Видає результат

### Способи опису алгоритмів

1. **Блок-схема** — візуальне представлення
2. **Псевдокод** — текстовий опис без синтаксису мови

```
METHOD linearSearch(array, searchItem):
    FOR index FROM 0 -> length(array):
        IF array[index] == searchItem
            RETURN index
    RETURN -1
```

---

### Big-O нотація — оцінка складності

**Часова складність** — скільки операцій потрібно  
**Просторова складність** — скільки пам'яті потрібно

| Позначення | Назва | Приклад |
|------------|-------|---------|
| O(1) | Константна | Array access by index |
| O(log n) | Логарифмічна | Binary search |
| O(n) | Лінійна | Linear search |
| O(n log n) | Лінеарифмічна | Merge sort, Quick sort |
| O(n²) | Квадратична | Bubble sort, nested loops |
| O(2ⁿ) | Експоненційна | Recursive Fibonacci |

**Правила спрощення:**
- O(10n) → O(n)
- O(n² + n) → O(n²)
- O(100) → O(1)

---

### Linear Search — O(n)

```java
public static int linearSearch(int[] arr, int key) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == key) {
            return i;
        }
    }
    return -1;
}
```

**Характеристики:**
- Worst case: O(n) — елемент в кінці або відсутній
- Best case: O(1) — перший елемент
- Не вимагає сортування

---

### Binary Search — O(log n)

```java
public static int binarySearch(int[] sorted, int key, int low, int high) {
    if (low > high) return -1;
    
    int mid = low + (high - low) / 2;
    
    if (key < sorted[mid]) {
        return binarySearch(sorted, key, low, mid - 1);
    } else if (key > sorted[mid]) {
        return binarySearch(sorted, key, mid + 1, high);
    } else {
        return mid;
    }
}
```

**Характеристики:**
- **Вимагає відсортований масив!**
- Кожна ітерація зменшує простір пошуку вдвічі
- 1000 елементів → max 10 порівнянь

---

### Приклади складності на практиці

**O(1) — Константна:**
- `array[i]` — доступ по індексу
- `HashMap.get(key)` — average case
- `stack.push()` / `stack.pop()`

**O(n) — Лінійна:**
- Пошук в невідсортованому масиві
- `ArrayList.contains()`
- Підрахунок суми елементів

**O(log n) — Логарифмічна:**
- Binary search
- `TreeMap.get()`
- Операції в збалансованих деревах

**O(n²) — Квадратична:**
- Вкладені цикли по масиву
- Bubble sort, Selection sort
- Порівняння кожного з кожним

---

### Базові структури даних в Java

| Структура | Операція | Complexity |
|-----------|----------|------------|
| **Array** | Access | O(1) |
| | Search | O(n) |
| | Insert/Delete | O(n) |
| **ArrayList** | Get/Set | O(1) |
| | Add (end) | O(1) amortized |
| | Add (middle) | O(n) |
| **LinkedList** | Add/Remove (ends) | O(1) |
| | Access by index | O(n) |
| **HashMap** | Get/Put | O(1) average |
| | Worst case | O(n) |
| **TreeMap** | Get/Put | O(log n) |
| **HashSet** | Add/Contains | O(1) average |

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**Array vs ArrayList:**
- Array — примітиви, фіксований розмір
- ArrayList — objects, динамічний, autoboxing overhead

**LinkedList vs ArrayList:**
- LinkedList — часті insert/delete на початку/середині
- ArrayList — random access, memory locality
- **На практиці:** ArrayList майже завжди краще (cache-friendly)

**HashMap collision:**
- Java 8+: bucket → linked list → tree (при >8 елементів)
- Хороший hashCode критичний для performance

**Time vs Space trade-off:**
- Кешування результатів (memoization) — більше пам'яті, швидше
- Ліниві обчислення — менше пам'яті, можуть бути повільніші

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "Що таке Big-O?" — оцінка росту складності
- "Порівняйте linear і binary search"
- "Складність операцій ArrayList vs LinkedList?"
- "Коли HashMap O(1), а коли O(n)?"

**Follow-up:**
- "Як покращити hashCode для рівномірного розподілу?"
- "Чому binary search вимагає сортування?"
- "Що таке amortized complexity?"

**Де помиляються:**
- Плутають average і worst case
- Не знають про collision в HashMap
- Переоцінюють LinkedList

**Типова задача:**
```
Знайти два числа в масиві що дають задану суму.
- Brute force: O(n²)
- HashSet: O(n)
```

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:** Стаття дуже базова, для Senior треба знати:
> - **Amortized analysis:** ArrayList.add() — O(1) amortized, бо resize рідко
> - **Load factor:** HashMap resize при 75% заповненості
> - **Sorting algorithms:**
>   - Arrays.sort(primitives) — Dual-Pivot Quicksort
>   - Arrays.sort(objects) — TimSort (stable)
>   - Collections.sort() — TimSort
> - **Space complexity важлива:**
>   - Merge sort: O(n) extra space
>   - Quick sort: O(log n) stack space
>   - Heap sort: O(1) extra space
> - **Cheat sheet:** https://www.bigocheatsheet.com/
