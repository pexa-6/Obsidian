Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Pointers</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Pointer</h2> 
</div>
---
Pointer (указатель) — это переменная, которая хранит адрес другой переменной в памяти.

📌 Указатель хранит не значение, а адрес.

---

<div align="center">  
<h2>🔹 Зачем нужны указатели</h2> 
</div>
---
**Указатели используются для:**

- работы с памятью
    
- динамической памяти
    
- массивов
    
- функций
    
- структур
    
- классов
    
- STL
    
- операционных систем
    
- embedded-разработки

📌 Указатели — одна из самых важных тем в C и C++.

---

<div align="center">  
<h2>🔹 Обычная переменная</h2> 
</div>
---
```cpp
int number = 10;
```

**📌 В памяти хранится значение:**

```text
10
```

---

<div align="center">  
<h2>🔹 Адрес переменной</h2> 
</div>
---
```cpp
&number
```

📌 Оператор `&` получает адрес объекта.

---

<div align="center">  
<h2>🔹 Вывод адреса</h2> 
</div>
---
```cpp
std::cout << &number;
```

**Пример:**

```text
0x61ff08
```

📌 Адреса будут разными на каждом запуске.

---

<div align="center">  
<h2>🔹 Создание указателя</h2> 
</div>
---
```cpp
int* ptr;
```

📌 `ptr` может хранить адрес `int`.

---

<div align="center">  
<h2>🔹 Получение адреса</h2> 
</div>
---
```cpp
int number = 10;

int* ptr = &number;
```

---

<div align="center">  
<h2>🔹 Визуально</h2> 
</div>
---
```text
number = 10

Адрес:
0x100
```

```text
ptr
↓
0x100
```

---

<div align="center">  
<h2>🔹 Разыменование</h2> 
</div>
---
```cpp
*ptr
```

📌 Получить значение по адресу.

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
int number = 10;

int* ptr = &number;

std::cout << *ptr;
```

**Результат:**

```text
10
```

---

<div align="center">  
<h2>🔹 Изменение значения через указатель</h2> 
</div>
---
```cpp
*ptr = 50;
```

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
int number = 10;

int* ptr = &number;

*ptr = 100;

std::cout << number;
```

**Результат:**

```text
100
```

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
<h2>🔹 Проверка nullptr</h2> 
</div>
---
```cpp
if (ptr != nullptr) {

}
```

---

<div align="center">  
<h2>🔹 Опасность nullptr</h2> 
</div>
---
```cpp
int* ptr = nullptr;

std::cout << *ptr;
```

⚠️ Часто приводит к крашу программы.

---

<div align="center">  
<h2>🔹 Указатель на указатель</h2> 
</div>
---
```cpp
int number = 10;

int* ptr = &number;

int** ptr2 = &ptr;
```

---

<div align="center">  
<h2>🔹 Разыменование</h2> 
</div>
---
```cpp
**ptr2
```

📌 Получение исходного значения.

---

<div align="center">  
<h2>🔹 Указатели и массивы</h2> 
</div>
---
```cpp
int numbers[3] = {
    10, 20, 30
};
```

---

<div align="center">  
<h2>🔹 Имя массива</h2> 
</div>
---
```cpp
numbers
```

📌 Фактически является адресом первого элемента.

---

<div align="center">  
<h2>🔹 Эквивалентность</h2> 
</div>
---
```cpp
numbers[0]
```

**То же самое что:**

```cpp
*(numbers + 0)
```

---

<div align="center">  
<h2>🔹 Следующий элемент</h2> 
</div>
---
```cpp
*(numbers + 1)
```

**📌 Получим:**

```text
20
```

---

<div align="center">  
<h2>🔹 Арифметика указателей</h2> 
</div>
---
```cpp
ptr++;
```

📌 Указатель перейдёт к следующему элементу типа.

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
int numbers[3] = {
    10, 20, 30
};

int* ptr = numbers;

ptr++;
```

---

<div align="center">  
<h2>🔹 const pointer</h2> 
</div>
---
```cpp
const int* ptr;
```

📌 Нельзя менять данные через указатель.

---

<div align="center">  
<h2>🔹 Pointer const</h2> 
</div>
---
```cpp
int* const ptr = &number;
```

📌 Нельзя менять адрес.

---

<div align="center">  
<h2>🔹 Полный const</h2> 
</div>
---
```cpp
const int* const ptr = &number;
```

**📌 Нельзя менять:**

- данные
    
- адрес

---

<div align="center">  
<h2>🔹 Передача указателя в функцию</h2> 
</div>
---
```cpp
void print(int* ptr) {

}
```

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
void increase(int* value) {

    (*value)++;

}
```

---

<div align="center">  
<h2>🔹 Вызов</h2> 
</div>
---
```cpp
int x = 10;

increase(&x);
```

---

<div align="center">  
<h2>🔹 new и указатели</h2> 
</div>
---
```cpp
int* ptr = new int(100);
```

📌 Выделение памяти в Heap.

---

<div align="center">  
<h2>🔹 delete</h2> 
</div>
---
```cpp
delete ptr;
```

📌 Освобождение памяти.

---

<div align="center">  
<h2>🔹 Висячий указатель</h2> 
</div>
---
```cpp
delete ptr;
```

**После этого:**

```cpp
*ptr
```

⚠️ Undefined Behavior.

---

<div align="center">  
<h2>🔹 Правильный вариант</h2> 
</div>
---
```cpp
delete ptr;
ptr = nullptr;
```

---

<div align="center">  
<h2>🔹 Умные указатели</h2> 
</div>
---
**Современный C++ предпочитает:**

```cpp
std::unique_ptr
```

```cpp
std::shared_ptr
```

📌 Вместо ручного `new/delete`.

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>

int main() {

    int number = 10;

    int* ptr = &number;

    std::cout << *ptr << "\n";

    *ptr = 100;

    std::cout << number << "\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Разыменование `nullptr`*

*❌ Использование памяти после `delete`*

*❌ Двойной `delete`*

*❌ Потеря указателя → memory leak*

*❌ Путаница между `*` и `&`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- указатель хранит адрес
    
- `&` получает адрес объекта
    
- `*` получает значение по адресу
    
- указатели тесно связаны с массивами
    
- современный C++ предпочитает умные указатели

---

**----------------------------------------------------------**