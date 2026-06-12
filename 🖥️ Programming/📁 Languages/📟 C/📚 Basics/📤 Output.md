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

📌 Для вывода в консоль в C используется библиотека `stdio.h`

---

<div align="center">  
<h3>🔹 printf()</h3> 
</div>
---
```c
printf("Hello, world!\n");
```

📌 Основная функция вывода текста

---

<div align="center">  
<h3>🔹 Вывод текста</h3> 
</div>
---
```c
printf("Hello!\n");
printf("Programming in C\n");
```

---

<div align="center">  
<h3>🔹 Вывод переменных</h3> 
</div>
---
```c
int age = 18;

printf("Age: %d\n", age);
```

📌 `%d` — вывод целого числа

---

<div align="center">  
<h3>🔹 Основные формат-спецификаторы</h3> 
</div>
---

| **Спецификатор** |    **Тип**     |
| :--------------: | :------------: |
|       `%d`       |      int       |
|       `%f`       | float / double |
|       `%c`       |      char      |
|       `%s`       |     string     |
|      `%ld`       |      long      |
|       `%u`       |  unsigned int  |

---

<div align="center">  
<h3>🔹 Вывод float</h3> 
</div>
---
```c
float pi = 3.14f;

printf("%.2f\n", pi);
```

📌 `%.2f` → 2 цифры после точки

---

<div align="center">  
<h3>🔹 Вывод char</h3> 
</div>
---
```c
char letter = 'A';

printf("%c\n", letter);
```

---

<div align="center">  
<h3>🔹 Вывод строки</h3> 
</div>
---
```c
char name[] = "Pexa6";

printf("%s\n", name);
```

---

<div align="center">  
<h3>🔹 puts()</h3> 
</div>
---
```c
puts("Hello!");
```

📌 Автоматически добавляет новую строку (`\n`)

---

<div align="center">  
<h3>🔹 Escape sequences</h3> 
</div>
---

| **Символ** | **Значение**  |
| :--------: | :-----------: |
|    `\n`    | новая строка  |
|    `\t`    |      таб      |
|    `\"`    |    кавычки    |
|    `\\`    | обратный слэш |

---

<div align="center">  
<h3>🔹 Мини-пример</h3> 
</div>
---
```c
#include <stdio.h>

int main() {
    char name[] = "Pexa6";
    int age = 18;

    printf("Name: %s\n", name);
    printf("Age: %d\n", age);

    return 0;
}
```

---

<div align="center">  
<h3>🔹 Частые ошибки</h3> 
</div>
---
*❌ Забыл `#include <stdio.h>`*

*❌ Неправильный формат (`%d`, `%f`)*

*❌ Забыл `\n`*

*❌ Используешь `"` вместо `'` для `char`*

---

<div align="center">  
<h3>💡 Важно понять</h3> 
</div>
---
- `printf()` = основной вывод
    
- `%` = форматирование
    
- `puts()` = быстрый вывод строки
    
- `\n` = новая строка

---

**--------------------------------------------------------**