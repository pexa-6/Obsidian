Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Loop operations</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>Break</h2> 
</div>
---
**`break`** – Останавливает цикл.

```Kotlin
for (i in 1..10) {
    if (i == 5) {
        println("Остановка цинка на: $i")
        break
    }
    println(i)
}
```

---

<div align="center">  
<h2>Continue</h2> 
</div>
---
**`continue`** – Пропускает итерацию.

```Kotlin
for (i in 1..10) {
    if (i == 5) {
        println("Пропускаем: $i")
        continue
    }
    println(i)
}
```

---

<div align="center">  
<h2>Return</h2> 
</div>
---
**`return`** – Выход из функции и вер тает значения.

```Kotlin
fun add(a: Int, b: Int): Int {
    return a + b
}

val result = add(3, 5)
println(result)  // 8
```

---

**--------------------------------------------------------**