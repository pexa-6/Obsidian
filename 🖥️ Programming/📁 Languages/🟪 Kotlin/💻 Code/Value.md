Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Value type</h1> 
</div>
**--------------------------------------------------------**
**`val`** – Тип данных который нельзя менять.

---
**`var`** – Тип данных который можно менять значения. 

**--------------------------------------------------------**

<div align="center">  
<h1>Value</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>Data</h2> 
</div>
---
**`Byte`** – От -128 до 127 | 8 Bit

**`Short`** – От -32768 до 32767 | 16 Bit

**`Int`** – От -2147483648 до 2147483647 | 32 Bit

**`Long`** – От -9223372036854775808L до 9223372036854775807L | 64 Bit

```Kotlin
val TitleB: Byte = 123
val TitleS: Short = 12345
val TitleI: Int = 12345678910
val TitleL: Long = 1234567891011121314151617181920L
```

---

<div align="center">  
<h2>Data comma</h2> 
</div>
---
**`Float`** – От 1.4E-45F до 3.4028235E38F | 32 Bit

**`Double`** – От 4.9E-324 до 1.7976931348623157E308 | 64 Bit

```Kotlin
val TitleF: Float = 0,12345F
val TitleD: Double = 0,1234567891011121314151617181920
```

---

<div align="center">  
<h2>Text</h2> 
</div>
---
**`Char`** – 1 любой символ 

**`String`** – 123... много символом

```Kotlin
val TitleC: Char = ' '
val TitleS: Sting = "Hello World!"
```

---

<div align="center">  
<h2>Logical</h2> 
</div>
---
**`Boolean`** – true або false 

```Kotlin
var TitleB: Boolean = true
TitleB = false
```

---

<div align="center">  
<h2>U</h2> 
</div>
---
**`U`** – Это тип данных который может бути только плюсовым або нулём но и при этом он больше имеет хранения чисел.
**Может бить использован только при Data**

**`UByte`** – От 0u до 255u | 8 Bit

**`UShort`** – От 0u до 65535u | 16 Bit

**`UInt`** – От 0u до 4294967295u | 32 Bit

**`ULong`** – От 0u до 18446744073709551615u | 64 Bit

```Kotlin
val TitleUByte: UByte = 123u
val TitleUShort: UShort = 12345u
val TitleUInt: UInt = 12345678910u
val TitleULong: ULong = 1234567891011121314151617181920u
```

---

<div align="center">  
<h2>?</h2> 
</div> 
---
**`<T>?`** – Переменная может поместить значения которое ми присвоили або **null**.

```Kotlin
var name: String? = null

var name: String = null // ❌ Ошибка!
```

**`?.`** – Безопасный доступ к свойствам если переменная **null** то и просто выведет null а если какое-то значения по будет и оно.

```Kotlin
val length = name?.length
```

**`?:`** – Запасной план если у тебя переменная **null** то присвоиться какое-то значения которые ми напишем справа от ?: в примеру будет 0.

```Kotlin
val length = name?.length ?: 0
```

**`!!`** – Это функция убирает все преет осторожности **null** но если ты уже словил null на функций з !! то будет краш программы. 

```Kotlin
val length = name!!.length
```

---

**--------------------------------------------------------**
