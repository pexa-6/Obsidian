Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Constructors & Destructors</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Constructor</h2> 
</div>
---
Конструктор (Constructor) — это специальная функция класса, которая автоматически вызывается при создании объекта.

**Используется для:**

- инициализации полей
    
- выделения ресурсов
    
- открытия файлов
    
- подготовки объекта к работе

📌 Конструктор вызывается автоматически, вручную вызывать его не нужно.

---

<div align="center">  
<h2>🔹 Особенности конструктора</h2> 
</div>
---
**Конструктор:**

- имеет имя класса
    
- не имеет типа возврата
    
- вызывается автоматически

---

<div align="center">  
<h2>🔹 Простейший конструктор</h2> 
</div>
---
```cpp
class Person {

public:

    Person() {

        std::cout
            << "Object created\n";

    }

};
```

---

<div align="center">  
<h2>🔹 Использование</h2> 
</div>
---
```cpp
Person user;
```

**Результат:**

```text
Object created
```

---

<div align="center">  
<h2>🔹 Инициализация полей</h2> 
</div>
---

<div align="center">  
<h3>🔹 Через тело конструктора</h3> 
</div>
===========================
```cpp
class Person {

public:

    std::string name;
    int age;

    Person() {

        name = "Unknown";
        age = 0;

    }

};
```

===========================

<div align="center">  
<h3>🔹 Создание объекта</h3> 
</div>
===========================
```cpp
Person user;
```

===========================

**Поля будут содержать:**

```text
Unknown
0
```

---

<div align="center">  
<h2>🔹 Конструктор с параметрами</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Person {

public:

    std::string name;
    int age;

    Person(
        std::string n,
        int a
    ) {

        name = n;
        age = a;

    }

};
```

===========================

<div align="center">  
<h3>🔹 Использование</h3> 
</div>
===========================
```cpp
Person user(
    "Alex",
    18
);
```

===========================

**Результат:**

```text
name = Alex
age  = 18
```

---

<div align="center">  
<h2>🔹 Constructor Overloading</h2> 
</div>
---
В классе может быть несколько конструкторов.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Person {

public:

    Person() {

    }

    Person(
        std::string name
    ) {

    }

    Person(
        std::string name,
        int age
    ) {

    }

};
```

📌 Компилятор выберет подходящий вариант.

===========================

---

<div align="center">  
<h2>🔹 Constructor Initializer List</h2> 
</div>
---
Современный способ инициализации полей.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Person {

public:

    std::string name;
    int age;

    Person(
        std::string n,
        int a
    )
        : name(n),
          age(a)
    {

    }

};
```

📌 Обычно предпочтительнее, чем присваивание внутри конструктора.

===========================

---

<div align="center">  
<h2>🔹 Конструктор копирования</h2> 
</div>
---
Создаёт объект на основе другого объекта.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
Person p1(
    "Alex",
    18
);

Person p2 = p1;
```

📌 По умолчанию компилятор создаёт его автоматически.

===========================

---

<div align="center">  
<h2>🔹 Собственный Copy Constructor</h2> 
</div>
---
```cpp
class Person {

public:

    std::string name;

    Person(
        const Person& other
    ) {

        name = other.name;

    }

};
```

---

<div align="center">  
<h2>🔹 Destructor</h2> 
</div>
---
Деструктор (Destructor) — специальная функция, которая вызывается при уничтожении объекта.

**Используется для:**

- освобождения памяти
    
- закрытия файлов
    
- отключения соединений
    
- очистки ресурсов

<div align="center">  
<h3>🔹 Особенности деструктора</h3> 
</div>
===========================
- имеет имя класса
    
- начинается с `~`
    
- не имеет параметров
    
- не имеет возвращаемого значения

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Person {

public:

    ~Person() {

        std::cout
            << "Object destroyed\n";

    }

};
```

===========================

---

<div align="center">  
<h2>🔹 Когда вызывается Destructor</h2> 
</div>
---

<div align="center">  
<h3>🔹 Локальный объект</h3> 
</div>
===========================
```cpp
void test() {

    Person user;

}
```

**После выхода из функции:**

```text
Object destroyed
```

===========================

---

<div align="center">  
<h2>🔹 Порядок вызова</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Test {

public:

    Test() {

        std::cout
            << "Constructor\n";

    }

    ~Test() {

        std::cout
            << "Destructor\n";

    }

};
```

```cpp
Test obj;
```

===========================

**Результат:**

```text
Constructor
Destructor
```

---

<div align="center">  
<h2>🔹 Работа с динамической памятью</h2> 
</div>
---

<div align="center">  
<h3>🔹 Конструктор</h3> 
</div>
===========================
```cpp
class Data {

public:

    int* value;

    Data() {

        value =
            new int(100);

    }

};
```

===========================

<div align="center">  
<h3>🔹 Проблема</h3> 
</div>
===========================
```cpp
new
```

выделяет память, но её нужно освобождать.

===========================

---

<div align="center">  
<h2>🔹 Освобождение памяти</h2> 
</div>
---

<div align="center">  
<h3>🔹 Через деструктор</h3> 
</div>
===========================
```cpp
class Data {

public:

    int* value;

    Data() {

        value =
            new int(100);

    }

    ~Data() {

        delete value;

    }

};
```

📌 Именно для этого деструкторы особенно важны.

===========================

---

<div align="center">  
<h2>🔹 RAII</h2> 
</div>
---
Одна из главных идей современного C++.

```text
Resource Acquisition
Is Initialization
```

**Суть:**

```text
Конструктор
    получает ресурс

Деструктор
    освобождает ресурс
```

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
std::fstream
std::unique_ptr
std::lock_guard
```

Все эти классы используют RAII.

===========================

---

<div align="center">  
<h2>🔹 Современный подход</h2> 
</div>
---
**Вместо:**

```cpp
new
delete
```

**обычно используют:**

```cpp
std::unique_ptr
std::shared_ptr
std::vector
std::string
```

📌 Они автоматически освобождают память.

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
#include <iostream>

class Player {

public:

    Player() {

        std::cout
            << "Player created\n";

    }

    ~Player() {

        std::cout
            << "Player destroyed\n";

    }

};

int main() {

    Player player;

    return 0;
}
```

**Результат:**

```text
Player created
Player destroyed
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забываешь освобождать память*

```cpp
new
```

*без*

```cpp
delete
```

*❌ Пишешь тип возврата*

```cpp
void Person()
```

📌 Это уже обычная функция.


*❌ Передаёшь параметры в деструктор*

```cpp
~Person(int x)
```

📌 Так нельзя.


*❌ Думаешь, что деструктор вызывается вручную*

Обычно он вызывается автоматически.

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- Конструктор создаёт и настраивает объект
    
- Деструктор очищает ресурсы объекта
    
- Конструкторы могут иметь параметры
    
- Деструктор может быть только один
    
- RAII — фундаментальная идея современного C++
    
- Большинство стандартных контейнеров сами управляют ресурсами

---

**----------------------------------------------------------**