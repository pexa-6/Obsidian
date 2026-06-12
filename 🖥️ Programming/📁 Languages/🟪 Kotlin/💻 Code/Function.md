Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Fun</h1> 
</div>
**--------------------------------------------------------**

---
**`fun`** – Функций создают поза функций main они сами по себе не чего не делаю пока ми их не призовем в main и еще функций можно создавать в классе.

```Kotlin
fun main() {
    greetUser("Олег")
    val result = sum(5, 7)
    println("Сумма: $result")
    println("факториал 5: ${factorial(5)}")
}

// Функция без возврата (Unit)
fun greetUser(name: String) {
    println("Привет, $name!")
}

// Функция с возвратом значения
fun sum(a: Int, b: Int): Int {
    return a + b
}

// Однострочная функция
fun multiply(a: Int, b: Int) = a * b

// Рекурсивная функция (факториал)
fun factorial(n: Int): Int {
    return if (n <= 1) 1 else n * factorial(n - 1)
}
```

---

**--------------------------------------------------------**