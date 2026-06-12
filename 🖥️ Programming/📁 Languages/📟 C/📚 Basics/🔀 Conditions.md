Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>🔹 if</h2> 
</div>
---
```c
int age = 18;

if (age >= 18) {
    printf("Adult\n");
}
```

📌 Код выполнится если условие `true`

---

<div align="center">  
<h2>🔹 else</h2> 
</div>
---
```c
int age = 16;

if (age >= 18) {
    printf("Adult\n");
} else {
    printf("Minor\n");
}
```

📌 `else` выполняется если условие `false`

---

<div align="center">  
<h2>🔹 else if</h2> 
</div>
---
```c
int score = 85;

if (score >= 90) {
    printf("A\n");
} else if (score >= 70) {
    printf("B\n");
} else {
    printf("C\n");
}
```

📌 Проверяет несколько условий

---

<div align="center">  
<h2>🔹 Операторы сравнения</h2> 
</div>
---

| **Оператор** |   **Описание**   |
| :----------: | :--------------: |
|    `​==`     |      равно       |
|     `!=`     |     не равно     |
|     `>`      |      больше      |
|     `<`      |      меньше      |
|     `>=`     | больше или равно |
|     `<=`     | меньше или равно |
|              |                  |

---

<div align="center">  
<h2>🔹 Логические операторы</h2> 
</div>
---

| **Оператор** | **Описание** |
| :----------: | :----------: |
|     `&&`     |      И       |
|     \|\|     |     ИЛИ      |
|     `!`      |      НЕ      |

---

<div align="center">  
<h2>🔹 Сложное условие</h2> 
</div>
---
```c
int age = 20;
int hasTicket = 1;

if (age >= 18 && hasTicket) {
    printf("Enter\n");
}
```

---

<div align="center">  
<h2>🔹 switch</h2> 
</div>
---
```c
int day = 2;

switch (day) {
    case 1:
        printf("Monday\n");
        break;

    case 2:
        printf("Tuesday\n");
        break;

    default:
        printf("Unknown\n");
}
```

📌 `switch` удобен для выбора из нескольких вариантов

---

<div align="center">  
<h2>🔹 break в switch</h2> 
</div>
---
```c
case 1:
    printf("Hello\n");
    break;
```

📌 Без `break` выполнение пойдёт дальше

---

<div align="center">  
<h2>🔹 Тернарный оператор</h2> 
</div>
---
```c
int age = 20;

(age >= 18) ? printf("Adult") : printf("Minor");
```

📌 Короткая форма `if/else`

---

<div align="center">  
<h2>🔹 Вложенные условия</h2> 
</div>
---
```c
if (age >= 18) {
    if (hasID) {
        printf("Access\n");
    }
}
```

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```c
#include <stdio.h>

int main() {
    int number = 10;

    if (number > 0) {
        printf("Positive\n");
    } else {
        printf("Negative or zero\n");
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

*❌ Забыл `break` в `switch`*

*❌ Слишком сложные условия*

*❌ Лишние вложенности (`if` внутри `if` внутри `if` 💀)*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `if` = проверка условия
    
- `else` = иначе
    
- `switch` = выбор варианта
    
- `break` останавливает `switch`

---

**--------------------------------------------------------**