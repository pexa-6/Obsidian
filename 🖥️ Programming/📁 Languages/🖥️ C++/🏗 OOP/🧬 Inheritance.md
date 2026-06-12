Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Inheritance</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Inheritance</h2> 
</div>
---
Наследование (Inheritance) — это один из основных принципов ООП.

Позволяет создавать новый класс на основе существующего класса.

📌 Новый класс получает поля и методы родительского класса.

<div align="center">  
<h3>🔹 Зачем нужно наследование</h3> 
</div>
===========================
**Без наследования:**

```cpp
class Dog {

public:

    std::string name;

    void eat() {

    }

};
```

```cpp
class Cat {

public:

    std::string name;

    void eat() {

    }

};
```

📌 Код начинает дублироваться.

===========================

**С наследованием:**

```cpp
Animal
 ├── Dog
 └── Cat
```

Общий код находится в одном месте.

---

<div align="center">  
<h2>🔹 Базовый класс</h2> 
</div>
---
Класс, от которого наследуются другие классы.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Animal {

public:

    std::string name;

    void eat() {

        std::cout
            << "Eating\n";

    }

};
```

===========================

---

<div align="center">  
<h2>🔹 Производный класс</h2> 
</div>
---
Создаётся на основе базового класса.

<div align="center">  
<h3>🔹 Синтаксис</h3> 
</div>
===========================
```cpp
class Dog : public Animal {

};
```

📌 `Dog` получает всё публичное содержимое `Animal`.

===========================

---

<div align="center">  
<h2>🔹 Использование</h2> 
</div>
---
```cpp
Dog dog;

dog.name = "Rex";

dog.eat();
```

**Результат:**

```text
Eating
```

---

<div align="center">  
<h2>🔹 Добавление собственных методов</h2> 
</div>
---
```cpp
class Dog
    : public Animal {

public:

    void bark() {

        std::cout
            << "Woof\n";

    }

};
```

**Использование:**

```cpp
Dog dog;

dog.eat();
dog.bark();
```

**Результат:**

```text
Eating
Woof
```

---

<div align="center">  
<h2>🔹 Наследование нескольких классов</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Flyable {

public:

    void fly() {

    }

};
```

```cpp
class Swimmable {

public:

    void swim() {

    }

};
```

```cpp
class Duck
    : public Flyable,
      public Swimmable {

};
```

===========================

**Использование:**

```cpp
Duck duck;

duck.fly();
duck.swim();
```

📌 Это называется множественным наследованием.

---

<div align="center">  
<h2>🔹 Конструкторы и наследование</h2> 
</div>
---

<div align="center">  
<h3>🔹 Базовый класс</h3> 
</div>
===========================
```cpp
class Animal {

public:

    Animal() {

        std::cout
            << "Animal created\n";

    }

};
```

===========================

<div align="center">  
<h3>🔹 Потомок</h3> 
</div>
===========================
```cpp
class Dog
    : public Animal {

};
```

===========================

**Создание:**

```cpp
Dog dog;
```

**Результат:**

```text
Animal created
```

📌 Сначала вызывается конструктор родителя.

---

<div align="center">  
<h2>🔹 Передача параметров родителю</h2> 
</div>
---

<div align="center">  
<h3>🔹 Базовый класс</h3> 
</div>
===========================
```cpp
class Animal {

public:

    std::string name;

    Animal(
        std::string n
    )
        : name(n)
    {

    }

};
```

===========================

<div align="center">  
<h3>🔹 Потомок</h3> 
</div>
===========================
```cpp
class Dog
    : public Animal {

public:

    Dog(
        std::string n
    )
        : Animal(n)
    {

    }

};
```

===========================

**Использование:**

```cpp
Dog dog("Rex");
```

---

<div align="center">  
<h2>🔹 Access Modifiers и наследование</h2> 
</div>
---

<div align="center">  
<h3>🔹 public inheritance</h3> 
</div>
===========================
```cpp
class Dog
    : public Animal
{
};
```

Самый популярный вариант.

===========================

<div align="center">  
<h3>🔹 protected inheritance</h3> 
</div>
===========================
```cpp
class Dog
    : protected Animal
{
};
```

Используется редко.

===========================

<div align="center">  
<h3>🔹 private inheritance</h3> 
</div>
===========================
```cpp
class Dog
    : private Animal
{
};
```

Используется ещё реже.

===========================

---

<div align="center">  
<h2>🔹 protected</h2> 
</div>
---

**Доступно:**

- внутри класса
    
- внутри потомков

**Недоступно:**

- извне

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Animal {

protected:

    int age;

};
```

```cpp
class Dog
    : public Animal {

public:

    void setAge() {

        age = 5;

    }

};
```

===========================

---

<div align="center">  
<h2>🔹 Переопределение методов</h2> 
</div>
---

<div align="center">  
<h3>🔹 Родитель</h3> 
</div>
===========================
```cpp
class Animal {

public:

    void sound() {

        std::cout
            << "Unknown\n";

    }

};
```

===========================

<div align="center">  
<h3>🔹 Потомок</h3> 
</div>
===========================
```cpp
class Dog
    : public Animal {

public:

    void sound() {

        std::cout
            << "Woof\n";

    }

};
```

===========================

**Использование:**

```cpp
Dog dog;

dog.sound();
```

**Результат:**

```text
Woof
```

📌 Для настоящего полиморфизма используются `virtual`, но это отдельная тема.

---

<div align="center">  
<h2>🔹 Иерархия классов</h2> 
</div>
---
```text
Animal
├── Dog
├── Cat
├── Fox
└── Bird
```

📌 Очень популярная структура в ООП.

---

<div align="center">  
<h2>🔹 Пример из игры</h2> 
</div>
---
```cpp
class Entity {

public:

    int health;

};
```

```cpp
class Player
    : public Entity {

};
```

```cpp
class Enemy
    : public Entity {

};
```

**Оба класса получают:**

```cpp
health
```

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <string>

class Animal {

public:

    std::string name;

    void eat() {

        std::cout
            << "Eating\n";

    }

};

class Dog
    : public Animal {

public:

    void bark() {

        std::cout
            << "Woof\n";

    }

};

int main() {

    Dog dog;

    dog.name = "Rex";

    dog.eat();
    dog.bark();

}
```

**Результат:**

```text
Eating
Woof
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Наследуешься от класса без необходимости*

*❌ Используешь множественное наследование везде подряд*

*❌ Забываешь вызвать конструктор родителя*

*❌ Путаешь `private`, `protected` и `public`*

*❌ Думаешь, что наследование автоматически создаёт объект*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- Наследование позволяет переиспользовать код
    
- Потомок получает функциональность родителя
    
- `public inheritance` используется чаще всего
    
- Можно строить целые иерархии классов
    
- Наследование тесно связано с полиморфизмом

---

**----------------------------------------------------------**