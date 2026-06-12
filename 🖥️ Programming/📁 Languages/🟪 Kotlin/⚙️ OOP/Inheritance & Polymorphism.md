Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Inheritance</h1> 
</div>
**--------------------------------------------------------**

---
**`inheritance`** – Это принцип ООП который позволяет **одному классу взять свойства и поведение другого класса** чтобы **не писать одно и то же по сто раз**.

```Kotlin
// Родительский (базовый) класс
open class Animal {
    val name = "Животное"

    open fun makeSound() {
        println("Издаёт звук")
    }
}
```

```Kotlin
// Дочерний класс
class Dog : Animal() {
    override fun makeSound() {
        println("Гав-гав!")
    }
}
```

```Kotlin
fun main() {
    val dog = Dog()
    println(dog.name)       // 👉 Животное
    dog.makeSound()         // 👉 Гав-гав!
}
```

---

**--------------------------------------------------------**

<div align="center">  
<h1>Polymorphism</h1> 
</div>
**--------------------------------------------------------**

---
**`polymorphism`** – Это принцип ООП при котором **один и тот же метод может вести себя по-разному** в зависимости от того **какой объект его реализует**.

---
**`Subtype / Inclusion`** – Поведение зависит от **наследуемого класса** или **интерфейса**.

```Kotlin
open class Animal {
    open fun speak() {
        println("Животное издаёт звук")
    }
}

class Dog : Animal() {
    override fun speak() {
        println("Гав!")
    }
}

class Cat : Animal() {
    override fun speak() {
        println("Мяу!")
    }
}

fun makeSound(animal: Animal) {
    animal.speak()
}

fun main() {
    val dog = Dog()
    val cat = Cat()

    makeSound(dog)   // 👉 Гав!
    makeSound(cat)   // 👉 Мяу!
}
```

---
**`Ad-hoc`** – Один и тот же метод **имеет несколько версий** (перегрузка функций).

```Kotlin
fun showInfo(value: Int) {
    println("Целое число: $value")
}

fun showInfo(value: String) {
    println("Строка: $value")
}

fun main() {
    showInfo(123)             // 👉 Целое число: 123
    showInfo("Котлин!")       // 👉 Строка: Котлин!
}
```

---
**`Parametric`** – Один и тот же код работает с разными типами данных через **дженерики**.

```Kotlin
fun <T> printValue(value: T) {
    println("Значение: $value")
}

fun main() {
    printValue(42)            // 👉 Значение: 42
    printValue("Привет")      // 👉 Значение: Привет
    printValue(true)          // 👉 Значение: true
}
```

---

**--------------------------------------------------------**