Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Function extension</h1> 
</div>
**--------------------------------------------------------**

---
**`Extension`** – Это способ **добавить новую функцию к уже существующему классу** **не изменяя его исходный код**.

```Kotlin
// Расширяем класс String, добавляя функцию, которая повторяет строку N раз
fun String.repeat(times: Int): String {
    return this.repeat(times)  // Можно использовать стандартный repeat
}

// Используем расширение
fun main() {
    val text = "Привет! "
    println(text.repeat(3))  // Выведет: Привет! Привет! Привет! 
}
```

---

**--------------------------------------------------------**