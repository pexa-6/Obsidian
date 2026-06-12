Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Stack vs Heap</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое память</h2> 
</div>
---
Во время работы программы данные где-то хранятся.

**В C++ чаще всего используются две области памяти:**

- 🧱 Stack (стек)
    
- 🏗️ Heap (куча)

**Понимание разницы между ними очень важно для:**

- указателей
    
- ссылок
    
- динамической памяти
    
- производительности
    
- smart pointers

---

<div align="center">  
<h2>🔹 Stack</h2> 
</div>
---
Stack — это область памяти, которая управляется автоматически.

📌 Переменные создаются и уничтожаются сами.

---

<div align="center">  
<h2>🔹 Пример Stack</h2> 
</div>
---
```cpp
int age = 18;
double pi = 3.14;
char letter = 'A';
```

---

<div align="center">  
<h2>🔹 Как работает Stack</h2> 
</div>
---
```cpp
void test() {

    int x = 10;

}
```

**Когда функция завершится:**

```text
x уничтожится автоматически
```

---

<div align="center">  
<h2>🔹 Преимущества Stack</h2> 
</div>
---
*✅ Очень быстрый*

*✅ Автоматическое освобождение памяти*

*✅ Нет Memory Leak*

*✅ Простое использование*

---

<div align="center">  
<h2>🔹 Недостатки Stack</h2> 
</div>
---
*❌ Ограниченный размер*

*❌ Нельзя создавать очень большие объекты*

*❌ Время жизни зависит от области видимости*

---

<div align="center">  
<h2>🔹 Heap</h2> 
</div>
---
Heap — это область памяти, которой программист управляет самостоятельно.

---

<div align="center">  
<h2>🔹 Выделение памяти</h2> 
</div>
---
```cpp
int* ptr = new int(100);
```

📌 Объект создаётся в Heap.

---

<div align="center">  
<h2>🔹 Освобождение памяти</h2> 
</div>
---
```cpp
delete ptr;
```

---

<div align="center">  
<h2>🔹 Как работает Heap</h2> 
</div>
---
```text
Heap
 └─ 100

ptr
 └─ адрес объекта
```

---

<div align="center">  
<h2>🔹 Преимущества Heap</h2> 
</div>
---
*✅ Можно создавать большие объекты*

*✅ Размер определяется во время выполнения*

*✅ Объект может жить дольше функции*

---

<div align="center">  
<h2>🔹 Недостатки Heap</h2> 
</div>
---
*❌ Медленнее Stack*

*❌ Нужно управлять памятью*

*❌ Возможны Memory Leak*

*❌ Возможны Dangling Pointers*

---

<div align="center">  
<h2>🔹 Сравнение</h2> 
</div>
---

|             **Stack**              |         **Heap**          |
| :--------------------------------: | :-----------------------: |
|     автоматическое управление      |     ручное управление     |
|           очень быстрый            |         медленнее         |
|        ограниченный размер         |   обычно намного больше   |
| память освобождается автоматически | нужно освобождать вручную |
|             безопаснее             |       больше ошибок       |

---

<div align="center">  
<h2>🔹 Stack объект</h2> 
</div>
---
```cpp
std::string name = "Pexa6";
```

📌 Переменная находится в Stack.

---

<div align="center">  
<h2>🔹 Heap объект</h2> 
</div>
---
```cpp
std::string* name =
    new std::string("Pexa6");
```

📌 Объект создаётся в Heap.

---

<div align="center">  
<h2>🔹 Время жизни</h2> 
</div>
---

<div align="center">  
<h3>Stack</h3> 
</div>
===========================
```cpp
{
    int x = 10;
}
```

**После блока:**

```text
x уничтожен
```

===========================

<div align="center">  
<h3>Heap</h3> 
</div>
===========================
```cpp
int* ptr = new int(10);
```

**После выхода из блока:**

```text
объект всё ещё существует
```

**Пока не выполнится:**

```cpp
delete ptr;
```

===========================

---

<div align="center">  
<h2>🔹 Memory Leak</h2> 
</div>
---
```cpp
void test() {

    int* ptr = new int(100);

}
```

📌 Память потеряна.

---

<div align="center">  
<h2>🔹 Dangling Pointer</h2> 
</div>
---
```cpp
int* ptr = new int(10);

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
<h2>🔹 Почему современный C++ избегает new/delete</h2> 
</div>
---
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
<h2>🔹 Stack и функции</h2> 
</div>
---
```cpp
void test() {

    int value = 10;

}
```

📌 После выхода из функции память очистится автоматически.

---

<div align="center">  
<h2>🔹 Ошибка возврата ссылки</h2> 
</div>
---
```cpp
int& getValue() {

    int value = 10;

    return value;
}
```

⚠️ Возвращается ссылка на уничтоженный объект.

---

<div align="center">  
<h2>🔹 Stack Overflow</h2> 
</div>
---
**Слишком большой стек:**

```cpp
int hugeArray[100000000];
```

**📌 Может вызвать:**

```text
Stack Overflow
```

---

<div align="center">  
<h2>🔹 Решение</h2> 
</div>
---
**Использовать Heap:**

```cpp
auto data =
    std::make_unique<int[]>(100000000);
```

*или:*

```cpp
std::vector<int> data(100000000);
```

---

<div align="center">  
<h2>🔹 Современный подход</h2> 
</div>
---
**Обычно:**

```cpp
std::vector
std::string
std::array
```

**и:**

```cpp
std::unique_ptr
std::shared_ptr
```

полностью скрывают работу с Heap.

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>

int main() {

    int stackValue = 10;

    int* heapValue =
        new int(20);

    std::cout << stackValue << "\n";
    std::cout << *heapValue << "\n";

    delete heapValue;

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забываешь `delete`*

*❌ Используешь память после `delete`*

*❌ Возвращаешь ссылку на локальную переменную*

*❌ Создаёшь огромные объекты в Stack*

*❌ Злоупотребляешь `new`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- Stack быстрый и автоматический
    
- Heap гибкий, но требует управления
    
- локальные переменные обычно живут в Stack
    
- динамические объекты обычно живут в Heap
    
- современный C++ предпочитает контейнеры и smart pointers вместо ручного управления памятью

---

**----------------------------------------------------------**