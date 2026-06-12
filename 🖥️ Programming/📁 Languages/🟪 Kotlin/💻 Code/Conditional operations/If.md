Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>If</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>If</h2> 
</div>
---
**`if`** – Если проверка будет равна true код будет выполнений. 

```Kotlin
val num = 1

if (num != 0) {
	print("num: $num")
}
```

---

<div align="center">  
<h2>Else if</h2> 
</div>
---
**`else if`** – Дополнения для if работа все также сама. 

```Kotlin
if (10 >= 11) {
	println("if")
} else if (10 == 10) {
	println("else if")
}
```

---

<div align="center">  
<h2>Else</h2> 
</div>
---
**`else`** – Если if и все else if не true то будет выполнений else.

```Kotlin
if (5 > 6) {
	println("if")
} else if (1 == 2) {
	println("else if")
} else {
	println("else")
}
```

---

<div align="center">  
<h2>When</h2> 
</div>
---
**`when`** – Альтернатива If если очень много проверок луче использовать when.

```Kotlin
val day = 3

when (day) {
    1 -> println("Понеділок")
    2 -> println("Вівторок")
    3 -> println("Середа")
    4 -> println("Четвер")
    5 -> println("П'ятниця")
    6, 7 -> println("Вихідний день")
    else -> println("Невідомий день")
}
```

---

**--------------------------------------------------------**
