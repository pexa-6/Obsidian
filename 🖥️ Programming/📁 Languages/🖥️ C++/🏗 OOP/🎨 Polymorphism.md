Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Polymorphism</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Polymorphism</h2> 
</div>
---
Полиморфизм (Polymorphism) — это один из четырёх основных принципов ООП.

**Название происходит от греческих слов:**

```text
Poly = много
Morph = форма
```

**То есть:**

```text
Один интерфейс
Много реализаций
```

📌 Полиморфизм позволяет работать с разными объектами через общий тип.

---

<div align="center">  
<h2>🔹 Зачем нужен полиморфизм</h2> 
</div>
---
**Представим:**

```text
Animal
├── Dog
├── Cat
└── Bird
```

**Без полиморфизма пришлось бы писать:**

```cpp
dog.sound();
cat.sound();
bird.sound();
```

Для каждого типа отдельно.


**С полиморфизмом:**

```cpp
Animal* animal;
```

и программа сама вызовет нужную реализацию.

---

<div align="center">  
<h2>🔹 Виртуальные функции</h2> 
</div>
---
**Основа полиморфизма в C++:**

```cpp
virtual
```

---

<div align="center">  
<h2>🔹 Базовый класс</h2> 
</div>
---
```cpp
class Animal {

public:

    virtual void sound() {

        std::cout
            << "Unknown\n";

    }

};
```

📌 `virtual` говорит компилятору:

> Эта функция может быть переопределена в потомках.

---

<div align="center">  
<h2>🔹 Переопределение функции</h2> 
</div>
---

<div align="center">  
<h3>🔹 Dog</h3> 
</div>
===========================
```cpp
class Dog
    : public Animal {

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
class Cat
    : public Animal {

public:

    void sound() override {

        std::cout
            << "Meow\n";

    }

};
```

**📌 `override` сообщает компилятору:**

```text
Я переопределяю
виртуальную функцию
```

===========================

---

<div align="center">  
<h2>🔹 Без полиморфизма</h2> 
</div>
---
```cpp
Dog dog;

dog.sound();
```

**Результат:**

```text
Woof
```

Ничего особенного.

---

<div align="center">  
<h2>🔹 Настоящий полиморфизм</h2> 
</div>
---

<div align="center">  
<h3>🔹 Через указатель</h3> 
</div>
===========================
```cpp
Animal* animal =
    new Dog();
```

===========================

<div align="center">  
<h3>🔹 Вызов</h3> 
</div>
===========================
```cpp
animal->sound();
```

===========================

<div align="center">  
<h3>Результат:</h3> 
</div>
===========================
```text
Woof
```

===========================

<div align="center">  
<h3>📌 Несмотря на тип:</h3> 
</div>
===========================
```cpp
Animal*
```

===========================

<div align="center">  
<h3>вызвалась функция:</h3> 
</div>
===========================
```cpp
Dog::sound()
```

===========================

---

<div align="center">  
<h2>🔹 Через ссылку</h2> 
</div>
---
```cpp
Dog dog;

Animal& animal =
    dog;
```

```cpp
animal.sound();
```


**Результат:**

```text
Woof
```

📌 Полиморфизм работает и со ссылками.

---

<div align="center">  
<h2>🔹 Массив объектов</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
Animal* animals[] = {

    new Dog(),
    new Cat()

};
```

===========================

<div align="center">  
<h3>🔹 Обход</h3> 
</div>
===========================
```cpp
for (Animal* animal : animals) {

    animal->sound();

}
```

===========================

**Результат:**

```text
Woof
Meow
```

📌 Один код работает с разными объектами.

---

<div align="center">  
<h2>🔹 Чисто виртуальная функция</h2> 
</div>
---

<div align="center">  
<h3>🔹 Синтаксис</h3> 
</div>
===========================
```cpp
virtual void sound() = 0;
```

📌 Такая функция не имеет реализации.

===========================

<div align="center">  
<h3>🔹 Абстрактный класс</h3> 
</div>
===========================
```cpp
class Animal {

public:

    virtual void sound() = 0;

};
```

**Теперь:**

```cpp
Animal animal;
```

невозможно создать.

===========================

<div align="center">  
<h3>Ошибка:</h3> 
</div>
===========================
```text
Abstract class
```

===========================

---

<div align="center">  
<h2>🔹 Реализация</h2> 
</div>
---
```cpp
class Dog
    : public Animal {

public:

    void sound() override {

        std::cout
            << "Woof\n";

    }

};
```

📌 Все потомки обязаны реализовать функцию.

---

<div align="center">  
<h2>🔹 Виртуальный деструктор</h2> 
</div>
---
Очень важное правило.

## 🔹 Правильно
===========================
```cpp
class Animal {

public:

    virtual ~Animal() {

    }

};
```

📌 Если класс используется полиморфно, деструктор должен быть виртуальным.

===========================

---

<div align="center">  
<h2>🔹 Проблема без virtual</h2> 
</div>
---
```cpp
Animal* animal =
    new Dog();

delete animal;
```

**Без виртуального деструктора:**

```text
Undefined Behavior
```

Может вызвать утечки памяти.

---

<div align="center">  
<h2>🔹 Runtime Polymorphism</h2> 
</div>
---
**Полиморфизм через:**

```cpp
virtual
```

**называется:**

```text
Runtime Polymorphism
```

Решение принимается во время выполнения программы.

---

<div align="center">  
<h2>🔹 Compile-Time Polymorphism</h2> 
</div>
---
**Существует ещё:**

```text
Compile-Time Polymorphism
```

**Например:**

```cpp
Function Overloading
Templates
```

---

<div align="center">  
<h2>🔹 Перегрузка функций</h2> 
</div>
---
```cpp
void print(int x);
void print(double x);
```

Компилятор сам выберет нужную функцию.

---

<div align="center">  
<h2>🔹 Практический пример</h2> 
</div>
---
```cpp
class Shape {

public:

    virtual double area() = 0;

};
```

---

<div align="center">  
<h2>🔹 Circle</h2> 
</div>
---
```cpp
class Circle
    : public Shape {

private:

    double radius;

public:

    Circle(double r)
        : radius(r)
    {

    }

    double area() override {

        return 3.14 *
               radius *
               radius;

    }

};
```

---

<div align="center">  
<h2>🔹 Rectangle</h2> 
</div>
---
```cpp
class Rectangle
    : public Shape {

private:

    double width;
    double height;

public:

    Rectangle(
        double w,
        double h
    )
        : width(w),
          height(h)
    {

    }

    double area() override {

        return width * height;

    }

};
```

**Использование:**

```cpp
Shape* shapes[] = {

    new Circle(5),
    new Rectangle(10, 20)

};
```

```cpp
for (Shape* shape : shapes) {

    std::cout
        << shape->area()
        << "\n";

}
```

📌 Один интерфейс работает с разными фигурами.

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
#include <iostream>

class Animal {

public:

    virtual void sound() {

        std::cout
            << "Unknown\n";

    }

    virtual ~Animal() = default;

};

class Dog
    : public Animal {

public:

    void sound() override {

        std::cout
            << "Woof\n";

    }

};

class Cat
    : public Animal {

public:

    void sound() override {

        std::cout
            << "Meow\n";

    }

};

int main() {

    Animal* animals[] = {

        new Dog(),
        new Cat()

    };

    for (Animal* animal : animals) {

        animal->sound();

        delete animal;

    }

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
*❌ Забыл `virtual`*

*❌ Забыл `override`*

*❌ Нет виртуального деструктора*

*❌ Используешь наследование там, где оно не нужно*

*❌ Создаёшь объект абстрактного класса*

```cpp
Animal animal;
```

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- Полиморфизм позволяет работать с разными объектами через общий интерфейс
    
- Основа полиморфизма — виртуальные функции
    
- `override` помогает избежать ошибок
    
- Абстрактные классы задают общий контракт
    
- Для базовых классов почти всегда нужен виртуальный деструктор
    
- Полиморфизм делает код гибким и расширяемым

---

**----------------------------------------------------------**