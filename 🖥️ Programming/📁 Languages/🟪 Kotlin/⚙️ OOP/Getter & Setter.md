Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Getter & Setter</h1> 
</div>
**--------------------------------------------------------**

---
**`get`** – Это **функция чтения значения свойства**.  
Когда ты обращаешься к переменной (например `user.name`) Kotlin вызывает **геттер** — функцию `get()`.

---
**`set`** – Это **функция установки нового значения свойства**.  
Когда ты пишешь `user.age = 25`, Kotlin вызывает **сеттер** — `set(value)`.

---
**`field`** – Это **автоматически созданная скрытая переменная**, в которой Kotlin хранит значение свойства.
Ты **не можешь использовать `field` вне `get` и `set`** он существует только внутри этих функций.

---
**`value`** – это **входной параметр сеттера**.  
Когда ты пишешь `user.name = "Neo"` то `"Neo"` — это `value`.

---
```Kotlin
class User {

    var name: String = "Без имени"
        set(value) {
            // Ставим имя с заглавной буквы
            field = value.trim().replaceFirstChar { it.uppercase() }
        }

    var age: Int = 0
        set(value) {
            // Ограничение возраста
            if (value in 0..120) {
                field = value
            } else {
                println("❌ Неверный возраст: $value")
            }
        }

    var email: String = "none@example.com"
        get() {
            // Показываем только домен
            return field.substringAfter("@")
        }
        set(value) {
            // Просто записываем как есть
            field = value
        }
}
```

---

**--------------------------------------------------------**

