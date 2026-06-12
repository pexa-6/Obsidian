Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Array</h1> 
</div>
**--------------------------------------------------------**

---
**`arrayOf`** – Массив фиксированного размера может хранить любой тип данных.
**Можно менять элементы**,
**нельзя менять размер**.

```Kotlin
val arr = arrayOf("Hello", 42, null, 3.14)
arr[1] = "World" // заменили 42 на "World"
println(arr.joinToString())
// Hello, World, null, 3.14
```

---
 **`<T>ArrayOf`** – Массив фиксированного размера может хранишь только определений тип данных. **Можно менять элементы**,
 **нельзя менять размер**.

```Kotlin
val numbers = intArrayOf(1, 2, 3)
numbers[0] = 99
println(numbers.joinToString()) // 99, 2, 3
```

Все типы **\<T>ArrayOf**

```Kotlin
val bytes = byteArrayOf(1, 2, 3)
val shorts = shortArrayOf(1, 2, 3)
val ints = intArrayOf(1, 2, 3)
val longs = longArrayOf(1L, 2L, 3L)
```

```Kotlin
val floats = floatArrayOf(1.0f, 2.0f)
val doubles = doubleArrayOf(1.1, 2.2)
```

```Kotlin
val bools = booleanArrayOf(true, false)
```

```Kotlin
val strings = stringArrayOf("Kotlin", "C++")
val chars = charArrayOf('a', 'b', 'c')
```

---
**`Array`** – Массив фиксированного размера создается сразу с определённым размером и чем будет с началу заполнений с помощью функций. **Можно менять элементы**,
**нельзя менять размер**.

```Kotlin
val arr = Array(4) { index -> index * 10 }
arr[2] = 99
println(arr.joinToString()) // 0, 10, 99, 30
```

Все типы **\<T>Array**

```Kotlin
val bytes = ByteArray(1)
val shorts = ShortArray(2)
val ints = IntArray(3)
val longs = LongArray(4)
```

```Kotlin
val floats = FloatArray(1)
val doubles = DoubleArray(2)
```

```Kotlin
val bools = BooleanArray(2)
```

```Kotlin
val strings = StringArray(2)
val chars = CharArray(1)
```

---
**`arrayOfNulls<String>`** – Массив фиксированного размера создается массив з определённым типом и размером но сначала он будет просто **пустим**.
**Можно менять элементы**,
**нельзя менять размер**.

```Kotlin
val arr = arrayOfNulls<String>(3)
arr[0] = "Kotlin"
println(arr.joinToString())
// Kotlin, null, null
```

---

**--------------------------------------------------------**

<div align="center">  
<h1>Array of arrays</h1> 
</div>
**--------------------------------------------------------**

---
**`arrayOf`** – Массив фиксированного размера.
Массив где каждый элемент это тоже массив может хранить любой тип данных.
**Можно менять элементы**,
**нельзя менять размер**.

```Kotlin
val arr = arrayOf(
    arrayOf(1, 2),
    arrayOf(3, 4)
)
arr[0][1] = 99
println(arr[0].joinToString()) // 1, 99
```

---
**`Array`** – Массив фиксированного размера.
Массив где каждый элемент это тоже массив может хранить любой тип данных.
Создается сразу с определённым размером и чем будет с началу заполнений с помощью функций.
**Можно менять элементы**,
**нельзя менять размер**.

```Kotlin
val arr = Array(2) { i -> Array(2) { j -> i + j } }
arr[1][0] = 42
println(arr[1].joinToString()) // 42, 2
```

---

**--------------------------------------------------------**

<div align="center">  
<h1>List</h1> 
</div>
**--------------------------------------------------------**

---
**`listOf`** – Список фиксированного размера и данных может хранить любой тип данных.
**Нельзя менять элементы**,
**нельзя менять размер**.

```Kotlin
val list = listOf("A", "B", "C")
// list[0] = "Z" ❌ ошибка
println(list.joinToString()) // A, B, C
```

---
**`mutableListOf`** – Список динамического размера и данных может хранить любой тип данных.
**Можно менять элементы**,
**можно менять размер**.

```Kotlin
val mList = mutableListOf("A", "B")
mList.add("C")
mList[0] = "Z"
println(mList.joinToString()) // Z, B, C
mList.removeAt(1)
println(mList.joinToString()) // Z, C
```

---

**--------------------------------------------------------**

<div align="center">  
<h1>List of lists</h1> 
</div>
**--------------------------------------------------------**

---
**`listOf`** – Список фиксированного размера и данных.
Список где каждый элемент это тоже список может хранить любой тип данных.
**Нельзя менять элементы**,
**нельзя менять размер**.

```Kotlin
val list = listOf(
    listOf(1, 2),
    listOf(3, 4)
)
// list[0][1] = 99 ❌ ошибка
println(list[1].joinToString()) // 3, 4
```

---
**`mutableListOf`** – Список динамического размера и данных.
Список где каждый элемент это тоже список может хранить любой тип данных.
**Можно менять элементы**,
**можно менять размер**.

```Kotlin
val mList: MutableList<MutableList<Int>> = mutableListOf(  
    mutableListOf(1, 2),  
    mutableListOf(3, 4)  
)  
  
mList[0][1] = 99  
mList.add(mutableListOf(5, 6))  
println(mList[0].joinToString()) // 1, 99  
  
mList[1].remove(3) // удалить значение 3  
println(mList[1].joinToString()) // 4  
  
mList.removeAt(1)  
println(mList.joinToString { it.joinToString() }) // 1, 99 | 5, 6
```

---

**--------------------------------------------------------**

<div align="center">  
<h1>Array methods</h1> 
</div>
**--------------------------------------------------------**
**`forEach`** – Пробегает **по всем** элементам и оказывает действие.

```Kotlin
val fruits = listOf("яблоко", "банан", "вишня")

fruits.forEach { fruit ->
    println("Я люблю есть $fruit")
}
```

---
**`forEachIndexed`** – Пробегает **по всем** элементам и оказывает действие еще с **индексом**.

```Kotlin
val fruits = listOf("яблоко", "банан", "вишня")

fruits.forEachIndexed { index, fruit ->
    println("${index + 1}) $fruit")
}
```

---
**`joinToString`** – **Склеивает** элементы в строку с разделителем.

```Kotlin
val fruits = listOf("яблоко", "банан", "вишня")

val result = fruits.joinToString(" и ")

println(result) // яблоко и банан и вишня
```

---
**`get(index)`** *или* **`[index]`** – **Получить** элемент по индексу.

```Kotlin
val list = listOf(100, 200, 300)
println(list.get(1))  // 200
println(list[2])      // 300
```

---
**`filter`** – Оставляет только те элементы что **проходят проверку**.

```Kotlin
val numbers = listOf(1, 2, 3, 4, 5)

val evenNumbers = numbers.filter { it % 2 == 0 }

println(evenNumbers) // [2, 4]
```

---
**`map`** – **Переделывает** каждый элемент в новый.

```Kotlin
val numbers = listOf(1, 2, 3)

val squared = numbers.map { it * it }

println(squared) // [1, 4, 9]
```

---
**`any`** – Проверяет есть ли **хоть один** элемент удовлетворяющий условию.

```Kotlin
val numbers = listOf(1, 3, 5, 8)

val hasEven = numbers.any { it % 2 == 0 }

println(hasEven) // true
```

---
**`all`** – Проверяет соответствуют ли **все** элементы условию.

```Kotlin
val numbers = listOf(2, 4, 6)

val allEven = numbers.all { it % 2 == 0 }

println(allEven) // true
```

---
**`none`** – Проверяет что **ни один** элемент коллекции не соответствует условию.

```Kotlin
val numbers = listOf(1, 2, 3, 4, 5)

// Проверяем: нет ли чисел больше 10?
val result = numbers.none { it > 10 }

println(result)  // true (да ни одно число не больше 10)
```

---
**`size`** – **Количество** элементов в коллекции.

```Kotlin
val list = listOf(10, 20, 30)
println(list.size)  // 3
```

---
**`first()`** – Возвращает **первый элемент** коллекции.

```Kotlin
val list = listOf("яблоко", "банан", "киви")
println(list.first())  // яблоко
```

---
**`last()`** – Возвращает **последний элемент** коллекции.

```Kotlin
val list = listOf("собака", "кошка", "попугай")
println(list.last())  // попугай
```

---
**`isEmpty()`** – Проверяет **пустая** ли коллекция.

```Kotlin
val list = emptyList<Int>()
println(list.isEmpty())  // true
```

---
**`isNotEmpty()`** – Проверяет **не пустая** ли коллекция.

```Kotlin
val list = listOf(1, 2, 3)
println(list.isNotEmpty())  // true
```

---
**`contains(element)`** – Проверяет **содержит** ли коллекция элемент.

```Kotlin
val list = listOf("a", "b", "c")
println(list.contains("b"))  // true
println(list.contains("z"))  // false
```

---
**`indexOf(element)`** – Находит **индекс первого** вхождения элемента.

```Kotlin
val list = listOf("яблоко", "груша", "яблоко")
println(list.indexOf("яблоко"))  // 0
println(list.indexOf("апельсин"))  // -1
```

---
**`lastIndexOf(element)`** – Находит **последний индекс** переданного элемента в коллекции.

```Kotlin
val list = listOf("яблуко", "груша", "яблуко", "вишня")
println(list.lastIndexOf("яблуко"))  // 2
println(list.lastIndexOf("банан"))   // -1
```

---
**`sorted()`** – **Отсортировать** коллекцию.

```Kotlin
val list = listOf(5, 1, 4, 2)
val sortedList = list.sorted()
println(sortedList)  // [1, 2, 4, 5]
```

---
**`reversed()`** – **Перевернуть** коллекцию.

```Kotlin
val list = listOf(1, 2, 3)
val reversedList = list.reversed()
println(reversedList)  // [3, 2, 1]
```

---
**`distinct()`** – **Удалить дубликаты** оставить только уникальные элементы.

```Kotlin
val list = listOf(1, 2, 2, 3, 3, 3)
val unique = list.distinct()
println(unique)  // [1, 2, 3]
```

---
**`subList()`** – **Вырезает** кусок списка.

```Kotlin
val list = listOf("a", "b", "c", "d")
val sub = list.subList(1, 3)
println(sub)  // [b, c]
```

---

**--------------------------------------------------------**