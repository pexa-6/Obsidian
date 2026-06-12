Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Behavior modifiers</h1> 
</div>
**--------------------------------------------------------**

---
**`final`** – Нельзя изменять и наследовать.
**По умолчанию он уже стоить**.

**`open`** – Можно изменять и наследовать.

**`override`** – Изменяемо метод/свойство с нуля.

**`abstract`** – Обязаны изменять и наследовать.
**Нельзя создавать объекты именно на родительскому abstract но на наследователи можно.**

<div align="center">  
<h3>Пример open + override + super.:</h3> 
</div>
===========================
```Kotlin
open class Animal {
    open fun sound() = println("Звук животного")
}

class Dog : Animal() {
    override fun sound() {
	    super.sound()
	    println("Гав!")
	}
}
```

**Если не поставить `open` как здесь:**
```Kotlin
class Animal { ... } // без open
```

то будет **ошибка**: `Cannot inherit from 'Animal' because it is final by default`.

===========================

<div align="center">  
<h3>Abstract vs Open:</h3> 
</div>
===========================
**`open`** — можно изменять и наследовать **необязательно**.

**`abstract`** — **нужно переопределить** и сам метод **без тела**.

```Kotlin
abstract class Shape {
    abstract fun draw()  // обязаны переопределить
}

class Circle : Shape() {
    override fun draw() = println("Рисуем круг")
}
```

===========================

---

**--------------------------------------------------------**