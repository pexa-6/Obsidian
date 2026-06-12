Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Exception handing</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>Try; Catch</h2> 
</div>
---
**`try`** – В try записывают код который если все окей то он будет выполнений.

**`catch`** – В catch записывают код если з код в try какая-та ошибка то будет выполнений catch.

```Kotlin
try {
    val result = 10 / 0
    println(result)
} catch (e: ArithmeticException) {
    println("Ошибка: нельзя делить на ноль!")
}

```

---

<div align="center">  
<h2>Finally</h2> 
</div>
---
**`finally`** – В finaly записывают код который не зависимо от кого он все равно после try або catch будет выполнений. 

```Kotlin
try {
    val array = arrayOf(1, 2, 3)
    println(array[5])
} catch (e: Exception) {
    println("Ошибка: ${e.message}")
} finally {
    println("Этот код выполняется всегда.")
}

```

---

<div align="center">  
<h2>All Errors</h2> 
</div>
---
Exception – Ошибки которые можно обработать.

Error – Критические ошибки, которые не стоит ловить.

<div align="center">  
<h3>Exception</h3> 
</div>
---
**`Exception`** – Общая ошибка всех Exception.

**`ArithmeticException`** – Арифметическая ошибка.

**`NumberFormatException`** – Неправильное преобразование числа.

**`NullPointerException`** – Обращение к `null`.

**`ArrayIndexOutOfBoundsException`** – Выход за пределы массива.

**`IndexOutOfBoundsException`** – Выход за пределы списка.

**`IllegalArgumentException`** – Передан некорректный аргумент.

**`IllegalStateException`** – Состояние объекта некорректное.

**`IOException`** – Ошибка ввода-вывода        (файлы, сеть)

**`UnsupportedOperationException`** – Операция не поддерживается.

**`ConcurrentModificationException`** – Модификация во время итерации.

---

<div align="center">  
<h3>Error</h3> 
</div>
---
**`OutOfMemoryError`** – Закончилась память JVM.

**`StackOverflowError`** – Слишком глубокая рекурсия.

**`VirtualMachineError`** – Проблемы с JVM.

**`ThreadDeath`** – Поток был принудительно остановлен.

---

---

**--------------------------------------------------------**
