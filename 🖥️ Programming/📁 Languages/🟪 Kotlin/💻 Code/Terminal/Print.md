Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Print</h1> 
</div>
**--------------------------------------------------------**
**`print`** – Выводить какие-то дани в консоль.

```Kotlin
print("Hello World")
```
---
**`println`** – Выводить какие-то дани в консоль но следующий любой Print будет з новой строки.

```Kotlin
println("Hello World")
```
**--------------------------------------------------------**

<div align="center">  
<h1>Operations print</h1> 
</div>
**--------------------------------------------------------**
**`\n`** – Пишется в Print и делает текст после \n на следующей строки.

```Kotlin
println("Hello \nWorld")
print("World \nHello")
```
---
**`\`** – Разрешает писать спец символы который нельзя писать в Print.

```Kotlin
print("Quote: \"Lived, beat, did not grieve\"")
```
---
**`+`** – Способ как додавать к Print какие-то переменный и функций.

```Kotlin
val age = 18

print("Age: " + age)
println("Int: " + 10 / 2)
```
---
**`$`** – Способ как додавать к Print какие-то переменный и функций.

```Kotlin
val age = 18

print("Age: $age")
println("Int: ${10 / 2}")
```
**--------------------------------------------------------**