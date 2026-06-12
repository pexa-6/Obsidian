Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое указатель</h2> 
</div>
---
Указатель хранит адрес памяти.

```c
int x = 10;

int *ptr = &x;
```

📌 `ptr` хранит адрес переменной `x`

---

<div align="center">  
<h2>🔹 Оператор &</h2> 
</div>
---
```c
int x = 5;

printf("%p\n", &x);
```

📌 `&` получает адрес переменной

---

<div align="center">  
<h2>🔹 Оператор *</h2> 
</div>
---
```c
int x = 10;

int *ptr = &x;

printf("%d\n", *ptr);
```

📌 `*ptr` получает значение по адресу

---

<div align="center">  
<h2>🔹 Схема</h2> 
</div>
---
```text
x = 10
&x = адрес x
ptr = хранит адрес x
*ptr = значение x
```

---

<div align="center">  
<h2>🔹 Изменение через указатель</h2> 
</div>
---
```c
int x = 10;

int *ptr = &x;

*ptr = 50;
```

📌 Теперь `x = 50`

---

<div align="center">  
<h2>🔹 Указатели и память</h2> 
</div>
---
```c
int x = 10;

int *ptr = &x;
```

```text
x    -> 10
ptr  -> адрес x
```

---

<div align="center">  
<h2>🔹 NULL указатель</h2> 
</div>
---
```c
int *ptr = NULL;
```

📌 Указатель никуда не указывает

⚠️ Никогда не разыменовывай `NULL`

---

<div align="center">  
<h2>🔹 Проверка NULL</h2> 
</div>
---
```c
if (ptr != NULL) {
    printf("%d\n", *ptr);
}
```

---

<div align="center">  
<h2>🔹 Указатели и массивы</h2> 
</div>
---
```c
int arr[3] = {1, 2, 3};

int *ptr = arr;
```

📌 Массив = адрес первого элемента

---

<div align="center">  
<h2>🔹 Pointer arithmetic</h2> 
</div>
---
```c
int arr[3] = {10, 20, 30};

int *ptr = arr;

printf("%d\n", *(ptr + 1));
```

📌 Результат: `20`

---

<div align="center">  
<h2>🔹 Указатель на указатель</h2> 
</div>
---
```c
int x = 10;

int *ptr = &x;

int **pptr = &ptr;
```

---

<div align="center">  
<h2>🔹 Размер указателя</h2> 
</div>
---
```c
printf("%zu\n", sizeof(ptr));
```

**📌 Обычно:**

- 4 байта (32-bit)
    
- 8 байт (64-bit)

---

<div align="center">  
<h2>🔹 Передача по указателю</h2> 
</div>
---
```c
void change(int *x) {
    *x = 100;
}
```

---

<div align="center">  
<h2>🔹 Использование</h2> 
</div>
---
```c
int number = 5;

change(&number);
```

📌 Теперь `number = 100`

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```c
#include <stdio.h>

int main() {
    int x = 10;

    int *ptr = &x;

    printf("Value: %d\n", *ptr);

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Разыменование `NULL` 💀*

*❌ Использование неинициализированного указателя*

*❌ Путаешь `*` и `&`*

*❌ Выход за память через pointer arithmetic*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- указатель = адрес памяти
    
- `&` = получить адрес
    
- `*` = получить значение
    
- массивы тесно связаны с указателями

---

**--------------------------------------------------------**