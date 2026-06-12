Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>🔹 Основные логические операторы</h2> 
</div>
---

| **Оператор** | **Описание** |
| :----------: | :----------: |
|     `&&`     |   И (AND)    |
|     \|\|     |   ИЛИ (OR)   |
|     `!`      |   НЕ (NOT)   |

---

<div align="center">  
<h2>🔹 && (AND)</h2> 
</div>
---
```c
int age = 20;

if (age > 18 && age < 30) {
    printf("Access\n");
}
```

📌 `true` только если обе части истинны

---

<div align="center">  
<h2>🔹 || (OR)</h2> 
</div>
---
```c
int score = 90;

if (score > 100 || score == 90) {
    printf("OK\n");
}
```

📌 Достаточно чтобы одна часть была `true`

---

<div align="center">  
<h2>🔹 ! (NOT)</h2> 
</div>
---
```c
int isAdmin = 0;

if (!isAdmin) {
    printf("No access\n");
}
```

📌 Инвертирует значение

---

<div align="center">  
<h2>🔹 Что такое true и false в C</h2> 
</div>
---
**В C:**

- `0` = false
    
- любое другое число = true

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```c
if (1) {
    printf("TRUE\n");
}

if (0) {
    printf("FALSE\n");
}
```

---

<div align="center">  
<h2>🔹 Комбинация операторов</h2> 
</div>
---
```c
int age = 25;
int hasTicket = 1;

if (age >= 18 && hasTicket) {
    printf("Enter\n");
}
```

---

<div align="center">  
<h2>🔹 Сложное условие</h2> 
</div>
---
```c
int x = 10;

if ((x > 5 && x < 20) || x == 100) {
    printf("Valid\n");
}
```

---

<div align="center">  
<h2>🔹 Приоритет операторов</h2> 
</div>
---

| **Приоритет** | **Оператор** |
| :-----------: | :----------: |
|    высокий    |     `!`      |
|    средний    |     `&&`     |
|    низкий     |      `       |

📌 Используй `()` чтобы избежать путаницы

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```c
#include <stdio.h>

int main() {
    int age = 20;
    int hasID = 1;

    if (age >= 18 && hasID) {
        printf("Access granted\n");
    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Путаешь `​=` и `​==`*

*❌ Забываешь скобки*

*❌ Слишком сложные условия*

*❌ Думаешь что `true` и `false` встроены как в C++ 😄*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `&&` = обе части true
    
- `||` = хотя бы одна true
    
- `!` = отрицание
    
- `0` = false

---

**--------------------------------------------------------**