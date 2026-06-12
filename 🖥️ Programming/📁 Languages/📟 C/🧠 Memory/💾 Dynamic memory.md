Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое динамическая память</h2> 
</div>
---
Динамическая память выделяется во время выполнения программы.

📌 Используется когда размер данных неизвестен заранее.

---

<div align="center">  
<h2>🔹 Что используется</h2> 
</div>
---
```c
#include <stdlib.h>
```

**📌 Для:**

- `malloc`
    
- `calloc`
    
- `realloc`
    
- `free`

---

<div align="center">  
<h2>🔹 malloc()</h2> 
</div>
---
```c
int *ptr = malloc(sizeof(int));
```

📌 Выделяет память

---

<div align="center">  
<h2>🔹 Проверка malloc</h2> 
</div>
---
```c
int *ptr = malloc(sizeof(int));

if (ptr == NULL) {
    printf("Memory error\n");
}
```

📌 Всегда проверяй результат

---

<div align="center">  
<h2>🔹 Запись значения</h2> 
</div>
---
```c
*ptr = 50;
```

---

<div align="center">  
<h2>🔹 free()</h2> 
</div>
---
```c
free(ptr);
```

📌 Освобождает память

⚠️ Если забыть `free()` → memory leak

---

<div align="center">  
<h2>🔹 malloc для массива</h2> 
</div>
---
```c
int *arr = malloc(5 * sizeof(int));
```

📌 Массив из 5 элементов

---

<div align="center">  
<h2>🔹 Работа с массивом</h2> 
</div>
---
```c
for (int i = 0; i < 5; i++) {
    arr[i] = i;
}
```

---

<div align="center">  
<h2>🔹 calloc()</h2> 
</div>
---
```c
int *arr = calloc(5, sizeof(int));
```

**📌 Отличие от `malloc`:**

- `malloc` → мусор в памяти
    
- `calloc` → память заполнена нулями

---

<div align="center">  
<h2>🔹 realloc()</h2> 
</div>
---
```c
arr = realloc(arr, 10 * sizeof(int));
```

📌 Изменяет размер памяти

---

<div align="center">  
<h2>🔹 Освобождение массива</h2> 
</div>
---
```c
free(arr);
```

---

<div align="center">  
<h2>🔹 Dangling pointer</h2> 
</div>
---
```c
free(ptr);

ptr = NULL;
```

📌 После `free()` лучше ставить `NULL`

---

<div align="center">  
<h2>🔹 Stack vs Heap</h2> 
</div>
---

|       **Stack**       |     **Heap**      |
| :-------------------: | :---------------: |
| автоматическая память | ручное управление |
|        быстро         |     медленнее     |
|  ограниченный размер  |  большой размер   |

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *arr = malloc(5 * sizeof(int));

    if (arr == NULL) {
        return 1;
    }

    for (int i = 0; i < 5; i++) {
        arr[i] = i * 10;
    }

    for (int i = 0; i < 5; i++) {
        printf("%d\n", arr[i]);
    }

    free(arr);

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл `free()` → memory leak 💀*

*❌ Используешь память после `free()`*

*❌ Не проверяешь `NULL`*

*❌ Неправильный размер `malloc`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `malloc` выделяет память
    
- `free` освобождает память
    
- heap требует ручного контроля
    
- C ничего не очистит за тебя 😄

---

**--------------------------------------------------------**