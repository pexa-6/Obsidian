Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Lambda functions</h1> 
</div>
**--------------------------------------------------------**

---
**`lambda`** – это **анонимная функция** которую можно:
- **сохранить в переменную;**
- **передать в другую функцию;**
- **вернуть из функции.**

```Kotlin
val greet = { println("Привет!") }
greet() // вызов

val square = { x: Int -> x * x }
println(square(5)) // 25

val list = listOf(1, 2, 3)
val even = list.filter { it % 2 == 0 } // [2]
```

---

---
**`return@label`** – Специальный return для выхода из лямбды.

**`inline`** – Ключевое слово для оптимизации вызовов с лямбдами.

**`it`** – Ключевое слово для **единственного параметра** в лямбде.

```Kotlin
inline fun processList(numbers: List<Int>, action: (Int) -> Unit) {
    for (number in numbers) {
        if (number == 3) return@processList // return@label — выходим из лямбды, но не из всей функции
        action(number) // вызывает лямбду
    }
}

fun main() {
    val list = listOf(1, 2, 3, 4, 5)

    // Лямбда с параметром — используем it
    val filtered = list.filter { it % 2 == 0 } // it = текущий элемент
    println("Чётные числа: $filtered") // [2, 4]

    // Вызов функции с inline и лямбдой
    processList(list) {
        println("Обработка: $it")
    }

    println("Программа завершена")
}
```

---

**--------------------------------------------------------**