Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Class keywords</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>Class</h2> 
</div>
---
**`class`** – это **шаблон** или **план** для создания объектов. Он описывает, какие **данные** (свойства) и **функции** (методы) будут у объектов этого типа.
**У class есть и много дополнений от наследование до модификаторов и т.д.**

```Kotlin
class Person {  
    var name: String = "Безымянный"  
    fun sayHello() {  
        println("Привет, меня зовут $name!")  
    }  
}
```

---

<div align="center">  
<h2>Create a class</h2> 
</div>
---
**Create a class** – Сам по себе class не будет работать если его не создать в основному main.

```Kotlin
val person = Person()
person.name = "Алекс"
person.sayHello()  // Привет, меня зовут Алекс!
```

---

<div align="center">  
<h2>Constructor</h2> 
</div>
---
**`constructor`** – Конструкторы это особые методы, которые вызываются при создании объекта и отвечают за его инициализацию. В Kotlin есть несколько типов конструкторов: **первичный** и **вторичные**.

**`Primary constructor`** – **Первичный конструктор** это основной способ инициализации объекта в Kotlin. Он указывается прямо в заголовке класса.

**`Secondary constructor`** – **Вторичный конструктор** это дополнительный способ инициализации объекта. Он объявляется внутри тела класса с помощью ключевого слова `constructor`.

<div align="center">  
<h3>Primary constructor</h3> 
</div>
```Kotlin
class Person(val name: String, var age: Int) {  
    init {  
        println("Создан объект с именем $name и возрастом $age")  
    }  
}
```

```Kotlin
val person = Person("Алекс", 25)  
```

<div align="center">  
<h3>Secondary constructor</h3> 
</div>
```Kotlin
class Person {  
    var name: String  
    var age: Int  

    constructor(name: String, age: Int) {  
        this.name = name  
        this.age = age  
    }
}
```

```Kotlin
val person = Person("Алекс", 25)  
```

---

<div align="center">  
<h2>This.</h2> 
</div>
---
**`this.`** – Он нужен чтобы небыли путанице з одинаковыми названиями перемен. 

```Kotlin
class Car(name: String) {
    val name: String

    init {
        this.name = name  // Явно говорим: "свойство name = аргумент name"
    }
}
```

---

<div align="center">  
<h2>Init</h2> 
</div>
---
**`init`** – Это блок который будет выполнений при созданий class в данному приклады когда ми созидаемо class заодно будет print потому что  прописанный в нашему init.
**``init`` может бить много в одному class**

```Kotlin
class Person(val name: String) {
    init {
        println("Создан человек с именем $name")
    }
}
```

```Kotlin
val person = Person("Алекс")
```

---

<div align="center">  
<h2>Super.</h2> 
</div>
---
**`super.`** – Обращения к родительскому классу и вызов какое-то функций из основного классу.

```Kotlin
open class Animal {
    open fun sound() {
        println("Животное издает звук")
    }
}

class Dog : Animal() {
    override fun sound() {
        super.sound()  // вызываем метод родителя
        println("Собака лает: Гав!")
    }
}

fun main() {
    val dog = Dog()
    dog.sound()
}
```

---

**--------------------------------------------------------**