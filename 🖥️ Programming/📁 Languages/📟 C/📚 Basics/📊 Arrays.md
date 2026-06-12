Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое массив</h2> 
</div>
---
Массив — это набор элементов одного типа, расположенных подряд в памяти.

```c
int numbers[5];
```

📌 Массив из `5` чисел

---

<div align="center">  
<h2>🔹 Инициализация массива</h2> 
</div>
---
```c
int numbers[5] = {1, 2, 3, 4, 5};
```

---

<div align="center">  
<h2>🔹 Доступ к элементам</h2> 
</div>
---
```c
int numbers[3] = {10, 20, 30};

printf("%d\n", numbers[0]);
```

📌 Индексация начинается с `0`

---

<div align="center">  
<h2>🔹 Изменение элемента</h2> 
</div>
---
```c
numbers[1] = 50;
```

---

<div align="center">  
<h2>🔹 Размер массива</h2> 
</div>
---
```c
int size = sizeof(numbers) / sizeof(numbers[0]);
```

📌 Позволяет получить количество элементов

---

<div align="center">  
<h2>🔹 Перебор массива</h2> 
</div>
---
```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", numbers[i]);
}
```

---

<div align="center">  
<h2>🔹 Символьный массив (строка)</h2> 
</div>
---
```c
char name[] = "Pexa6";
```

📌 Строка в C — это массив `char`

---

<div align="center">  
<h2>🔹 Многомерный массив</h2> 
</div>
---
```c
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

📌 Таблица / матрица

---

<div align="center">  
<h2>🔹 Доступ к 2D массиву</h2> 
</div>
---
```c
printf("%d\n", matrix[1][2]);
```

📌 Результат: `6`

---

<div align="center">  
<h2>🔹 Перебор 2D массива</h2> 
</div>
---
```c
for (int i = 0; i < 2; i++) {
    for (int j = 0; j < 3; j++) {
        printf("%d ", matrix[i][j]);
    }

    printf("\n");
}
```

---

<div align="center">  
<h2>🔹 Передача массива в функцию</h2> 
</div>
---
```c
void printArray(int arr[], int size) {
    for (int i = 0; i < size; i++) {
        printf("%d\n", arr[i]);
    }
}
```

📌 Массив передаётся как указатель

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```c
#include <stdio.h>

int main() {
    int numbers[5] = {1, 2, 3, 4, 5};

    for (int i = 0; i < 5; i++) {
        printf("%d\n", numbers[i]);
    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Выход за границы массива 💀*

*❌ Забыл что индексация начинается с `0`*

*❌ Неправильный размер массива*

*❌ Путаешь строку и `char`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- массив хранит элементы подряд в памяти
    
- индексы начинаются с `0`
    
- строки в C = массивы `char`
    
- C не проверяет границы массива 😄

---

**--------------------------------------------------------**