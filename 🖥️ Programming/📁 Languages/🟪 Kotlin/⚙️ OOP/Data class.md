Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Data class</h1> 
</div>
**--------------------------------------------------------**

---
**`equals()`** – Сравнивает два объекта по содержимому.

```Kotlin
data class User(val name: String, val age: Int)

val user1 = User("Alice", 25)
val user2 = User("Alice", 25)
println(user1 == user2)  // true
```

---

---
**`hashCode()`** – Возвращает хэш-код на основе свойств объекта.

```Kotlin
println(user1.hashCode() == user2.hashCode())  // true
```

---

---
**`toString()`** – Выводит строку с именем класса и его свойствами.

```Kotlin
println(user1.toString())  // User(name=Alice, age=25)
```

---

---
**`copy()`** – Создает копию объекта с возможностью изменить некоторые свойства.

```Kotlin
val user3 = user1.copy(age = 26)
println(user3)  // User(name=Alice, age=26)
```

---

---
**`componentN()`** – Позволяет деструктурировать объект на отдельные переменные.

```Kotlin
val (name, age) = user1
println("$name is $age years old")  // Alice is 25 years old
```

---

---
```Kotlin
data class User(val name: String, val age: Int)

fun main() {
    val user1 = User("Alice", 25)
    val user2 = User("Alice", 25)

    println(user1 == user2)          // true (equals)
    println(user1.hashCode())        // например, 12345678
    println(user1.toString())        // User(name=Alice, age=25)

    val user3 = user1.copy(age = 26)
    println(user3)                   // User(name=Alice, age=26)

    val (name, age) = user1          // деструктуризация
    println("$name is $age years old")
}
```

---

**--------------------------------------------------------**