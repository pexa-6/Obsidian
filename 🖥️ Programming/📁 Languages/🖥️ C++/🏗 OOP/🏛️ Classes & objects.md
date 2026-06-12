Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Classes & Objects</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Class</h2> 
</div>
---
**Класс (Class) — это пользовательский тип данных, который объединяет:**

- данные (переменные)
    
- поведение (функции)

📌 Класс можно представить как чертёж объекта.

**Например:**

```text
Class  → Car

Object → BMW
Object → Audi
Object → Tesla
```

---

<div align="center">  
<h2>🔹 Что такое Object</h2> 
</div>
---
Объект (Object) — это экземпляр класса.

📌 Класс описывает структуру, а объект содержит реальные данные.

---

<div align="center">  
<h2>🔹 Первый класс</h2> 
</div>
---
```cpp
class Person {

public:

    std::string name;
    int age;

};
```

---

<div align="center">  
<h2>🔹 Создание объекта</h2> 
</div>
---
```cpp
Person user;
```

---

<div align="center">  
<h2>🔹 Работа с полями</h2> 
</div>
---
```cpp
user.name = "Alex";
user.age = 18;
```

---

<div align="center">  
<h2>🔹 Получение данных</h2> 
</div>
---
```cpp
std::cout << user.name;
std::cout << user.age;
```

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <string>

class Person {

public:

    std::string name;
    int age;

};

int main() {

    Person user;

    user.name = "Alex";
    user.age = 18;

    std::cout
        << user.name
        << "\n";

    std::cout
        << user.age
        << "\n";

}
```

---

<div align="center">  
<h2>🔹 Методы класса</h2> 
</div>
---
Метод — это функция внутри класса.

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
class Person {

public:

    void sayHello() {

        std::cout
            << "Hello";

    }

};
```

<div align="center">  
<h3>🔹 Вызов метода</h3> 
</div>
===========================
```cpp
Person user;

user.sayHello();
```

===========================

---

<div align="center">  
<h2>🔹 Поля и методы вместе</h2> 
</div>
---
```cpp
class Person {

public:

    std::string name;

    void printName() {

        std::cout
            << name;

    }

};
```

<div align="center">  
<h3>🔹 Использование</h3> 
</div>
===========================
```cpp
Person user;

user.name = "Alex";

user.printName();
```

===========================

---

<div align="center">  
<h2>🔹 Конструктор</h2> 
</div>
---
Конструктор вызывается автоматически при создании объекта.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Person {

public:

    Person() {

        std::cout
            << "Created\n";

    }

};
```

===========================

<div align="center">  
<h3>🔹 Использование</h3> 
</div>
===========================
```cpp
Person user;
```

===========================

**Результат:**

```text
Created
```

---

<div align="center">  
<h2>🔹 Конструктор с параметрами</h2> 
</div>
---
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

<div align="center">  
<h3>🔹 Создание объекта</h3> 
</div>
===========================
```cpp
Person user(
    "Alex",
    18
);
```

===========================

---

<div align="center">  
<h2>🔹 this</h2> 
</div>
---
`this` — указатель на текущий объект.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Person {

public:

    std::string name;

    void setName(
        std::string name
    ) {

        this->name = name;

    }

};
```

📌 Используется для обращения к полям текущего объекта.

===========================

---

<div align="center">  
<h2>🔹 Разделение объявления и реализации</h2> 
</div>
---

<div align="center">  
<h3>🔹 Заголовочный файл</h3> 
</div>
===========================
```cpp
class Person {

public:

    void sayHello();

};
```

===========================

<div align="center">  
<h3>🔹 Реализация</h3> 
</div>
===========================
```cpp
void Person::sayHello() {

    std::cout
        << "Hello";

}
```

📌 Такой подход используется почти во всех крупных проектах.

===========================

---

<div align="center">  
<h2>🔹 Несколько объектов</h2> 
</div>
---
```cpp
Person p1;
Person p2;
Person p3;
```

Каждый объект хранит свои данные.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
p1.name = "Alex";
p2.name = "John";
```

===========================

**Результат:**

```text
Alex
John
```

---

<div align="center">  
<h2>🔹 Объект в памяти</h2> 
</div>
---
```cpp
Person user;
```

**Условно:**

```text
user
├── name
└── age
```

Каждый объект содержит собственные значения полей.

---

<div align="center">  
<h2>🔹 Размер объекта</h2> 
</div>
---

<div align="center">  
<h3>🔹 sizeof</h3> 
</div>
===========================
```cpp
std::cout
    << sizeof(Person);
```

📌 Размер зависит от количества и типов полей.

===========================

---

<div align="center">  
<h2>🔹 Класс как тип данных</h2> 
</div>
---
```cpp
Person admin;
Person guest;
Person owner;
```

**📌 Класс становится новым типом данных, как:**

```cpp
int
double
std::string
Person
```

---

<div align="center">  
<h2>🔹 Мини-проект</h2> 
</div>
---
```cpp
#include <iostream>
#include <string>

class Player {

public:

    std::string name;
    int level;

    void print() {

        std::cout
            << "Name: "
            << name
            << "\n";

        std::cout
            << "Level: "
            << level
            << "\n";

    }

};

int main() {

    Player player;

    player.name = "Pexa6";
    player.level = 10;

    player.print();

}
```

**Результат:**

```text
Name: Pexa6
Level: 10
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл поставить `;` после класса*

```cpp
class Test {

}
```

**Правильно:**

```cpp
class Test {

};
```


*❌ Пытаешься обратиться к полю без объекта*

```cpp
name = "Alex";
```


*❌ Забыл создать объект*

```cpp
Person user;
```


*❌ Думаешь, что класс автоматически создаёт объект*

```cpp
class Person {

};
```

📌 Нет, это только описание типа.

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- Класс — это чертёж объекта
    
- Объект — экземпляр класса
    
- Поля хранят данные
    
- Методы описывают поведение
    
- Конструкторы вызываются автоматически при создании объекта
    
- Каждый объект хранит собственные значения полей
    
- Класс создаёт новый тип данных

---

**----------------------------------------------------------**