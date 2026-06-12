Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Interface</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Interface</h2> 
</div>
---
Интерфейс в C++ — это **абстрактный класс**, который содержит только описание поведения, без реализации.

📌 В C++ нет отдельного ключевого слова `interface`, как в Java. 

**Вместо этого используют:**

```cpp
class Interface {
    virtual void method() = 0;
};
```

<div align="center">  
<h3>🔹 Простое определение</h3> 
</div>
===========================
Интерфейс = контракт.

```text
"Если ты используешь этот класс —
ты обязан реализовать эти методы"
```

===========================

---

<div align="center">  
<h2>🔹 Зачем нужны интерфейсы</h2> 
</div>
---
- Стандартизируют поведение классов
    
- Упрощают архитектуру
    
- Делают код гибким
    
- Позволяют работать через базовый тип
    
- Основа полиморфизма

---

<div align="center">  
<h2>🔹 Базовый интерфейс</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class IAnimal {

public:

    virtual void sound() = 0;

    virtual ~IAnimal() = default;

};
```

===========================

**📌 Это интерфейс:**

- нет реализации
    
- только сигнатуры методов
    
- есть чисто виртуальные функции (`= 0`)

---

<div align="center">  
<h2>🔹 Реализация интерфейса</h2> 
</div>
---

<div align="center">  
<h3>🔹 Dog</h3> 
</div>
===========================
```cpp
class Dog : public IAnimal {

public:

    void sound() override {

        std::cout
            << "Woof\n";

    }

};
```

===========================

<div align="center">  
<h3>🔹 Cat</h3> 
</div>
===========================
```cpp
class Cat : public IAnimal {

public:

    void sound() override {

        std::cout
            << "Meow\n";

    }

};
```

===========================

---

<div align="center">  
<h2>🔹 Использование через интерфейс</h2> 
</div>
---
```cpp
IAnimal* animal1 = new Dog();
IAnimal* animal2 = new Cat();

animal1->sound();
animal2->sound();
```

**Результат:**

```text
Woof
Meow
```

📌 Один тип → разные реализации.

---

<div align="center">  
<h2>🔹 Почему интерфейсы важны</h2> 
</div>
---

**Без интерфейса:**

```cpp
Dog dog;
Cat cat;

dog.sound();
cat.sound();
```

**С интерфейсом:**

```cpp
IAnimal* animal;
animal->sound();
```

📌 Код становится универсальным.

---

<div align="center">  
<h2>🔹 Несколько интерфейсов</h2> 
</div>
---
В C++ класс может реализовывать несколько интерфейсов.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class IFlyable {

public:

    virtual void fly() = 0;

};
```

```cpp
class ISwimmable {

public:

    virtual void swim() = 0;

};
```

===========================

<div align="center">  
<h3>🔹 Реализация</h3> 
</div>
===========================
```cpp
class Duck :
    public IFlyable,
    public ISwimmable {

public:

    void fly() override {

        std::cout
            << "Flying\n";

    }

    void swim() override {

        std::cout
            << "Swimming\n";

    }

};
```

===========================

---

<div align="center">  
<h2>🔹 Использование</h2> 
</div>
---
```cpp
Duck d;

d.fly();
d.swim();
```

**Результат:**

```text
Flying
Swimming
```

---

<div align="center">  
<h2>🔹 Интерфейс vs Абстрактный класс</h2> 
</div>
---

<div align="center">  
<h3>🔹 Интерфейс</h3> 
</div>
===========================
```cpp
class IShape {

    virtual double area() = 0;

};
```

📌 Только методы без реализации.

===========================

<div align="center">  
<h3>🔹 Абстрактный класс</h3> 
</div>
===========================
```cpp
class Shape {

public:

    virtual double area() = 0;

    void print() {

        std::cout << "Shape";

    }

};
```

📌 Может содержать и реализацию.

===========================

---

<div align="center">  
<h2>🔹 Хорошая практика именования</h2> 
</div>
---

**В C++ принято:**

```text
I + Name
```

**Примеры:**

```cpp
IAnimal
IShape
ILogger
IRepository
```

📌 Это делает код понятнее.

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
#include <iostream>

class IAnimal {

public:

    virtual void sound() = 0;

    virtual ~IAnimal() = default;

};

class Dog : public IAnimal {

public:

    void sound() override {

        std::cout
            << "Woof\n";

    }

};

class Cat : public IAnimal {

public:

    void sound() override {

        std::cout
            << "Meow\n";

    }

};

int main() {

    IAnimal* a1 = new Dog();
    IAnimal* a2 = new Cat();

    a1->sound();
    a2->sound();

    delete a1;
    delete a2;

}
```

**Результат:**

```text
Woof
Meow
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Создавать объект интерфейса*

```cpp
IAnimal a;
```


*❌ Не реализовать все методы*

*❌ Забыть `virtual` деструктор*

*❌ Делать интерфейс с логикой (это уже не интерфейс)*

---

<div align="center">  
<h2>🔹 Когда использовать интерфейсы</h2> 
</div>
---

**Хорошо:**

```text
Система плагинов
Игровые сущности
Логирование
Базы данных
UI системы
```

**Плохо:**

```text
Простые утилитарные классы
```

---

<div align="center">  
<h2>🔹 Важная идея</h2> 
</div>
---

Интерфейс = контракт поведения.

```text
Не "что это делает"
а "что оно обязано уметь"
```

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- Интерфейс = чистый абстрактный класс
    
- Все методы — pure virtual (`= 0`)
    
- Нельзя создать объект интерфейса
    
- Используется для архитектуры и гибкости
    
- Основа полиморфизма в больших системах

---

**----------------------------------------------------------**