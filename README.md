## Загрузка классов (ClassLoader → Metaspace)

Перед запуском `main`:

- **Bootstrap ClassLoader** загружает `Object`, `String`, `System`, `Integer`, `PrintStream`
- **Application ClassLoader** загружает `JvmComprehension`

Структуры классов размещаются в **Metaspace**

## Запуск `main()` → создаётся стек-фрейм

В **стековом фрейме main** будут локальные переменные `i`, `o`, `ii`

## Построчное выполнение

### **(1) `int i = 1;`**
- Примитив `i` хранится в стеке
- В heap ничего не создаётся

### **(2) `Object o = new Object();`**
- Создаётся объект `Object` в **Heap**
- В стеке хранится ссылка `o`

### **(3) `Integer ii = 2;`**
- Работает `Integer.valueOf(2)`
- Используется IntegerCache → новый объект не создаётся
- В стеке лежит ссылка на кешированный объект

### **(4) `printAll(o, i, ii);`**
- Создаётся новый **стек-фрейм printAll**
- Параметры копируются в локальные переменные этого фрейма

## Выполнение `printAll`

### **(5) `Integer uselessVar = 700;`**
- `Integer.valueOf(700)` создаёт новый объект (не в кэше)
- В heap создаётся `Integer(700)`
- Ссылка хранится в стеке фрейма `printAll`

После выхода из метода объект станет мусором

### **(6) `System.out.println(o.toString() + i + ii);`**
Выполняются вызовы:

- `o.toString()` → создаётся один фрейм
- `new StringBuilder()` → объект в heap, без фрейма
- `StringBuilder.append(...)` → несколько фреймов (по одному на метод)
- `StringBuilder.toString()` → фрейм
- `PrintStream.println(...)` → фрейм

Также создаются временные строки и `StringBuilder` в heap → позже их соберёт **GC**

##Возвращение в `main`

### **(7) `System.out.println("finished");`**
- Литерал `"finished"` хранится в String Pool (Heap)
- Один стек-фрейм для вызова `println`

После завершения `main` оставшиеся объекты без ссылок становятся мусором.

---

## Итог по областям памяти

### **Metaspace**
- Структуры классов: `JvmComprehension`, `Object`, `String`, `Integer`, `System`, `PrintStream`

### **Heap**
- `new Object()`
- IntegerCache (в т.ч. `Integer(2)`)
- `Integer(700)` (сборка после выхода из printAll)
- временные строки и StringBuilder

### **Stack**
- Фрейм `main`: `i`, `o`, `ii`
- Фрейм `printAll`: `o`, `i`, `ii`, `uselessVar`
- временные фреймы вызовов методов (`toString`, `append`, `println`)

### **GC**
Удалит:
- `Integer(700)`
- временные строки и builder’ы
- объект `Object`, после завершения программы