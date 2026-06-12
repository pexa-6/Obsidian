Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Dynamic Memory</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Dynamic Memory</h2> 
</div>
---
Dynamic Memory (динамическая память) — это память, которая выделяется во время работы программы.

В отличие от обычных переменных, размер данных можно определять во время выполнения.

📌 Выделение памяти происходит в **Heap (куче)**.

---

<div align="center">  
<h2>🔹 Stack и Heap</h2> 
</div>
---

|         **Stack**         |         **Heap**          |
| :-----------------------: | :-----------------------: |
| автоматическое управление |     ручное управление     |
|          быстрее          |         медленнее         |
|    ограниченный размер    |   обычно намного больше   |
|  удаляется автоматически  | нужно освобождать вручную |

---

<div align="center">  
<h2>🔹 Переменная в Stack</h2> 
</div>
---
```cpp
int number = 10;
```

📌 Память освободится автоматически.

---

<div align="center">  
<h2>🔹 Выделение памяти через new</h2> 
</div>
---
```cpp
int* ptr = new int;
```

📌 Создаётся число в Heap.

---

<div align="center">  
<h2>🔹 Запись значения</h2> 
</div>
---
```cpp
*ptr = 100;
```

---

<div align="center">  
<h2>🔹 Чтение значения</h2> 
</div>
---
```cpp
std::cout << *ptr;
```

---

<div align="center">  
<h2>🔹 Удаление памяти</h2> 
</div>
---
```cpp
delete ptr;
```

📌 Освобождает память.

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
int* ptr = new int;

*ptr = 42;

std::cout << *ptr << "\n";

delete ptr;
```

---

<div align="center">  
<h2>🔹 Почему delete обязателен</h2> 
</div>
---
**Если забыть:**

```cpp
int* ptr = new int;
```

**📌 Возникнет:**

```text
Memory Leak
```

---

<div align="center">  
<h2>🔹 Memory Leak</h2> 
</div>
---
Memory Leak — память выделена,  
но никогда не освобождена.

```cpp
while (true) {

    new int;

}
```

⚠️ Очень опасная ошибка.

---

<div align="center">  
<h2>🔹 nullptr</h2> 
</div>
---
```cpp
int* ptr = nullptr;
```

📌 Указатель никуда не указывает.

---

<div align="center">  
<h2>🔹 После delete</h2> 
</div>
---
**Хорошая практика:**

```cpp
delete ptr;
ptr = nullptr;
```

---

<div align="center">  
<h2>🔹 Dynamic Array</h2> 
</div>
---

<div align="center">  
<h2>🔹 Создание массива</h2> 
</div>
---
```cpp
int* numbers = new int[5];
```

📌 Массив создаётся в Heap.

---

<div align="center">  
<h2>🔹 Использование</h2> 
</div>
---
```cpp
numbers[0] = 10;
numbers[1] = 20;
```

---

<div align="center">  
<h2>🔹 Удаление массива</h2> 
</div>
---
```cpp
delete[] numbers;
```

⚠️ Не просто `delete`.

---

<div align="center">  
<h2>🔹 Ошибка</h2> 
</div>
---
```cpp
delete numbers;
```

📌 Для массива это неправильно.

---

<div align="center">  
<h2>🔹 Dynamic String</h2> 
</div>
---
```cpp
std::string* text =
    new std::string("Hello");
```

---

<div align="center">  
<h2>🔹 Удаление</h2> 
</div>
---
```cpp
delete text;
```

---

<div align="center">  
<h2>🔹 Проверка выделения памяти</h2> 
</div>
---
```cpp
if (ptr != nullptr) {

}
```

---

<div align="center">  
<h2>🔹 bad_alloc</h2> 
</div>
---
**Если памяти не хватит:**

```cpp
std::bad_alloc
```

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
try {

    int* data =
        new int[1000000000];

}
catch (const std::bad_alloc& e) {

    std::cout << e.what();

}
```

---

<div align="center">  
<h2>🔹 Современный C++</h2> 
</div>
---
В современном C++ стараются избегать ручного управления памятью.

**Вместо:**

```cpp
new
delete
```

**обычно используют:**

```cpp
std::vector
std::string
std::unique_ptr
std::shared_ptr
```

---

<div align="center">  
<h2>🔹 std::vector</h2> 
</div>
---
```cpp
#include <vector>

std::vector<int> numbers;
```

📌 Сам управляет памятью.

---

<div align="center">  
<h2>🔹 unique_ptr</h2> 
</div>
---
```cpp
#include <memory>

auto ptr =
    std::make_unique<int>(10);
```

📌 Освободится автоматически.

---

<div align="center">  
<h2>🔹 shared_ptr</h2> 
</div>
---
```cpp
auto ptr =
    std::make_shared<int>(10);
```

📌 Несколько владельцев объекта.

---

<div align="center">  
<h2>🔹 RAII</h2> 
</div>
---
**Одна из главных идей C++:**

```text
Resource Acquisition
Is Initialization
```

📌 Ресурсы освобождаются автоматически.

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>

int main() {

    int* ptr = new int;

    *ptr = 100;

    std::cout << *ptr << "\n";

    delete ptr;
    ptr = nullptr;

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл `delete` → memory leak 💀*

*❌ Использовал `delete` вместо `delete[]`*

*❌ Использовал память после `delete`*

*❌ Разыменовал `nullptr`*

*❌ Двойной `delete`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `new` выделяет память в Heap
    
- `delete` освобождает память
    
- для массивов используется `delete[]`
    
- память нужно освобождать всегда
    
- в современном C++ лучше использовать:
    
    - `std::vector`
        
    - `std::string`
        
    - `std::unique_ptr`
        
    - `std::shared_ptr`

---

**----------------------------------------------------------**