Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Reading files</h1> 
</div>
**--------------------------------------------------------**

---
**`readText()`** – Прочитать весь файл в строку.

```Kotlin
val text = File("file.txt").readText()
```

---

---
**`readLines()`** – Прочитать файл построчно (список).

```Kotlin
val lines = File("file.txt").readLines()
```

---

---
**`forEachLine {}`** – Обработать файл по строкам.

```Kotlin
File("file.txt").forEachLine { println(it) }
```

---

**--------------------------------------------------------**