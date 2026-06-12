Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>🔹 Как работают ошибки в C</h2> 
</div>
---
**В C ошибки обычно обрабатываются через:**

- возвращаемые значения
    
- `NULL`
    
- коды ошибок
    
- `errno`

---

<div align="center">  
<h2>🔹 Проверка return value</h2> 
</div>
---
```c
int result = divide(a, b);

if (result == -1) {
    printf("Error\n");
}
```

📌 Часто функция возвращает специальное значение при ошибке

---

<div align="center">  
<h2>🔹 Проверка NULL</h2> 
</div>
---
```c
FILE *file = fopen("data.txt", "r");

if (file == NULL) {
    printf("File error\n");
}
```

📌 Очень важно при работе с памятью и файлами

---

<div align="center">  
<h2>🔹 errno</h2> 
</div>
---
```c
#include <errno.h>
```

📌 Хранит код последней ошибки

---

<div align="center">  
<h2>🔹 Пример errno</h2> 
</div>
---
```c
#include <stdio.h>
#include <errno.h>

FILE *file = fopen("missing.txt", "r");

if (file == NULL) {
    printf("Error code: %d\n", errno);
}
```

---

<div align="center">  
<h2>🔹 perror()</h2> 
</div>
---
```c
FILE *file = fopen("missing.txt", "r");

if (file == NULL) {
    perror("Error");
}
```

📌 Выводит понятное описание ошибки

---

<div align="center">  
<h2>🔹 strerror()</h2> 
</div>
---
```c
#include <string.h>

printf("%s\n", strerror(errno));
```

📌 Превращает код ошибки в текст

---

<div align="center">  
<h2>🔹 Проверка malloc()</h2> 
</div>
---
```c
int *ptr = malloc(sizeof(int));

if (ptr == NULL) {
    printf("Memory allocation failed\n");
}
```

📌 Никогда не доверяй `malloc()` без проверки

---

<div align="center">  
<h2>🔹 exit()</h2> 
</div>
---
```c
#include <stdlib.h>

exit(1);
```

📌 Завершает программу с кодом ошибки

---

<div align="center">  
<h2>🔹 Коды завершения</h2> 
</div>
---

|   **Код**    |    **Значение**    |
| :----------: | :----------------: |
|     `0`      |       успех        |
|     `1`      |       ошибка       |
| другое число | специальная ошибка |

---

<div align="center">  
<h2>🔹 assert()</h2> 
</div>
---
```c
#include <assert.h>

assert(x > 0);
```

📌 Останавливает программу если условие ложное

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```c
#include <stdio.h>

int main() {
    FILE *file = fopen("data.txt", "r");

    if (file == NULL) {
        perror("Open failed");
        return 1;
    }

    printf("File opened\n");

    fclose(file);

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Не проверяешь `NULL`*

*❌ Игнорируешь return value*

*❌ Забыл `fclose()`*

*❌ Думаешь что C сам обработает ошибку 😄*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- C не любит автоматическую магию
    
- почти всё нужно проверять вручную
    
- `NULL` и return value — основа обработки ошибок
    
- `errno` помогает понять причину

---

**--------------------------------------------------------**