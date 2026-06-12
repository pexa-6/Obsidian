Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Readln</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>readln()</h2> 
</div>
---
  **`readln`** – Используют для вода информация через терминал не нужно указывать какой будет тип данных.
**Любой тип данных.**

```Kotlin
val name = readln()
println("Привет $name!")
```

---

<div align="center">  
<h2>readln().to\'T'()</h2> 
</div>
---
**`readln().to<T>()`** – Используют для вода информация через терминал нужно указывать какой будет тип данных и надо будет только эго вписывать иначе будет ошибка.
**Только один определений тип данных.**

```Kotlin
val age = readln().toInt()
val pi = readln().toDouble()
val isActive = readln().toBoolean()
```

Все типы **`readln().to<T>()`**

```Kotlin
val Byte = readln().toByte()
val Short = readln().toShort()
val Int = readln().toInt()
val Long = readln().toLong()
```

```Kotlin
val Float = readln().toFloat()
val Double = readln().toDouble()
```

```Kotlin
val Boolean = readln().toBoolean()
```

```Kotlin
val CharArray = readln().toCharArray()
val Char = readln().first()
val Char = readln().single()
```

---

**--------------------------------------------------------**