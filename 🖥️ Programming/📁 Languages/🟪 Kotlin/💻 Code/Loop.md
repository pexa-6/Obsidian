Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Loop</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>For</h2> 
</div>
---
**`for`** – Цикл for может как просто сколько то раз выполнятся так и перечислить массивы и т.д.

```Kotlin
for (i in 1..5) {
	println("Num: $i)
}
```

---

<div align="center">  
<h2>While</h2> 
</div>
---
**`while`** – Цикл while будет выполнятся столько раз пока значение true.

```Kotlin
var num = 0

while (num >= 10) {
	num += 1
	print(num)
}
```


**`do-while`** – Цикл do-while выполнится 1 раз даже если условия не true.

```Kotlin
var boolean = false
var num = 0

do {
	boolean = true
	
	num += 1
	println(num)
	if (num == 5) {
		boolean = false
	}
} while (boolean)
```

---

<div align="center">  
<h2>Repeat</h2> 
</div>
---
**`repeat`** – Цикл который сколько раз ми напишем столько раз он и повторится.

**`it`** –  Это число какой сейчас раз цикл повторяется.

```Kotlin
repeat(5) {
    println("Привет! $it раз")
}

```

---

**--------------------------------------------------------**