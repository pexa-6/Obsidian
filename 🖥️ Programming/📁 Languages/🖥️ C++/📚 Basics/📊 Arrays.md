Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Arrays</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Array</h2> 
</div>
---
**Array (массив) — это набор элементов:**

- одного типа
    
- хранящихся подряд в памяти
    
- под одним именем

📌 Каждый элемент имеет индекс.

---

<div align="center">  
<h2>🔹 Зачем нужны массивы</h2> 
</div>
---
**Массивы используются когда нужно хранить:**

- список чисел
    
- игроков
    
- координаты
    
- оценки
    
- строки
    
- большие наборы данных

---

<div align="center">  
<h2>🔹 Создание массива</h2> 
</div>
---
```cpp
int numbers[5];
```

**📌 Здесь:**

- `int` → тип
    
- `numbers` → имя
    
- `[5]` → размер массива

---

<div align="center">  
<h2>🔹 Индексы</h2> 
</div>
---
```cpp
numbers[0]
```

📌 Первый элемент имеет индекс `0`.

---

<div align="center">  
<h2>🔹 Визуально</h2> 
</div>
---

| **Индекс** | **Значение** |
| :--------: | :----------: |
|     0      |      ?       |
|     1      |      ?       |
|     2      |      ?       |
|     3      |      ?       |
|     4      |      ?       |

---

<div align="center">  
<h2>🔹 Инициализация массива</h2> 
</div>
---
```cpp
int numbers[5] = {1, 2, 3, 4, 5};
```

---

<div align="center">  
<h2>🔹 Автоматический размер</h2> 
</div>
---
```cpp
int numbers[] = {1, 2, 3};
```

📌 Компилятор сам определит размер.

---

<div align="center">  
<h2>🔹 Доступ к элементу</h2> 
</div>
---
```cpp
std::cout << numbers[0];
```

---

<div align="center">  
<h2>🔹 Изменение элемента</h2> 
</div>
---
```cpp
numbers[1] = 50;
```

---

<div align="center">  
<h2>🔹 Вывод массива</h2> 
</div>
---
```cpp
for (int i = 0; i < 5; i++) {
    std::cout << numbers[i] << "\n";
}
```

---

<div align="center">  
<h2>🔹 sizeof array</h2> 
</div>
---
```cpp
sizeof(numbers)
```

📌 Возвращает размер массива в байтах.

---

<div align="center">  
<h2>🔹 Размер массива</h2> 
</div>
---
```cpp
int size =
    sizeof(numbers) / sizeof(numbers[0]);
```

📌 Классический способ получить размер.

---

<div align="center">  
<h2>🔹 Out of bounds</h2> 
</div>
---
```cpp
numbers[100]
```

⚠️ Очень опасно.

**📌 Выход за границы массива:**

- undefined behavior
    
- мусор
    
- краши
    
- баги

---

<div align="center">  
<h2>🔹 char array</h2> 
</div>
---
```cpp
char text[] = "Hello";
```

📌 C-style строка.

---

<div align="center">  
<h2>🔹 Массив строк</h2> 
</div>
---
```cpp
std::string names[3] = {
    "Alex",
    "John",
    "Pexa6"
};
```

---

<div align="center">  
<h2>🔹 Многомерный массив</h2> 
</div>
---
```cpp
int matrix[2][3];
```

**📌 Таблица:**

- 2 строки
    
- 3 столбца

---

<div align="center">  
<h2>🔹 Инициализация matrix</h2> 
</div>
---
```cpp
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

---

<div align="center">  
<h2>🔹 Доступ к matrix</h2> 
</div>
---
```cpp
matrix[1][2]
```

**📌 Результат:**

```text
6
```

---

<div align="center">  
<h2>🔹 Nested loops</h2> 
</div>
---
```cpp
for (int row = 0; row < 2; row++) {

    for (int col = 0; col < 3; col++) {

        std::cout
            << matrix[row][col]
            << " ";

    }

}
```

---

<div align="center">  
<h2>🔹 Range-based for</h2> 
</div>
---
```cpp
for (int number : numbers) {
    std::cout << number << "\n";
}
```

📌 Современный стиль C++.

---

<div align="center">  
<h2>🔹 std::array</h2> 
</div>
---
```cpp
#include <array>
```

📌 Более безопасный массив из STL.

---

<div align="center">  
<h2>🔹 Пример std::array</h2> 
</div>
---
```cpp
std::array<int, 5> numbers = {
    1, 2, 3, 4, 5
};
```

---

<div align="center">  
<h2>🔹 at()</h2> 
</div>
---
```cpp
numbers.at(0);
```

📌 Проверяет выход за границы.

---

<div align="center">  
<h2>🔹 Array vs std::array</h2> 
</div>
---

|   **Array**    | **std::array** |
| :------------: | :------------: |
|  старый стиль  |   modern C++   |
|     unsafe     |     safer      |
| меньше функций | много функций  |

---

<div align="center">  
<h2>🔹 Array vs vector</h2> 
</div>
---

|      **Array**       |     **vector**      |
| :------------------: | :-----------------: |
| фиксированный размер | динамический размер |
|       быстрее        |        гибче        |
|     stack memory     |     heap memory     |

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>

int main() {

    int numbers[5] = {
        10, 20, 30, 40, 50
    };

    for (int number : numbers) {
        std::cout << number << "\n";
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

*❌ Неправильный индекс*

*❌ Забываешь размер массива*

*❌ Путаешь `[]` и `()`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- массив хранит элементы одного типа
    
- индексация начинается с `0`
    
- элементы лежат подряд в памяти
    
- `std::array` безопаснее обычного массива

---

**----------------------------------------------------------**