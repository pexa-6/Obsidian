Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🔹 Что используется</h3> 
</div>
---
```c
#include <stdio.h>
```

📌 Для ввода данных в C используется `stdio.h`

---

<div align="center">  
<h3>🔹 scanf()</h3> 
</div>
---
```c
int age;

scanf("%d", &age);
```

📌 Основная функция ввода данных

---

<div align="center">  
<h3>🔹 Ввод int</h3> 
</div>
---
```c
int number;

printf("Enter number: ");
scanf("%d", &number);

printf("Number: %d\n", number);
```

📌 `&number` → адрес переменной

---

<div align="center">  
<h3>🔹 Ввод float</h3> 
</div>
---
```c
float pi;

scanf("%f", &pi);
```

---

<div align="center">  
<h3>🔹 Ввод char</h3> 
</div>
---
```c
char letter;

scanf("%c", &letter);
```

---

<div align="center">  
<h3>🔹 Ввод строки</h3> 
</div>
---
```c
char name[50];

scanf("%s", name);
```

📌 Для массива `&` не нужен

⚠️ `scanf("%s")` не умеет читать строки с пробелами

---

<div align="center">  
<h3>🔹 fgets() — безопаснее для строк</h3> 
</div>
---
```c
char text[100];

fgets(text, sizeof(text), stdin);
```

📌 Лучше использовать для строк

---

<div align="center">  
<h3>🔹 Основные формат-спецификаторы</h3> 
</div>
---

| **Спецификатор** | **Тип** |
| :--------------: | :-----: |
|       `%d`       |   int   |
|       `%f`       |  float  |
|      `%lf`       | double  |
|       `%c`       |  char   |
|       `%s`       | string  |

---

<div align="center">  
<h3>🔹 Почему нужен &</h3> 
</div>
---
```c
scanf("%d", &x);
```

**📌 `scanf` должен знать:**

- куда записывать данные
    
- адрес переменной в памяти

👉 `&` = address of

---

<div align="center">  
<h3>🔹 Мини-пример</h3> 
</div>
---
```c
#include <stdio.h>

int main() {
    int age;
    char name[50];

    printf("Enter name: ");
    scanf("%s", name);

    printf("Enter age: ");
    scanf("%d", &age);

    printf("Hello %s, age: %d\n", name, age);

    return 0;
}
```

---

<div align="center">  
<h3>🔹 Частые ошибки</h3> 
</div>
---
*❌ Забыл `&`*

*❌ Неправильный формат (`%d`, `%f`)*

*❌ Маленький размер массива для строки*

*❌ Используешь `scanf("%s")` для текста с пробелами*

---

<div align="center">  
<h3>💡 Важно понять</h3> 
</div>
---
- `scanf()` = основной ввод
    
- `&` = адрес переменной
    
- `%` = формат данных
    
- `fgets()` безопаснее для строк

---

**--------------------------------------------------------**