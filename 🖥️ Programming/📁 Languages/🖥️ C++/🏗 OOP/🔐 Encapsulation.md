Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Encapsulation</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Encapsulation</h2> 
</div>
---
Инкапсуляция (Encapsulation) — один из четырёх основных принципов ООП.

**Суть инкапсуляции:**

> Объединять данные и методы в одном объекте и ограничивать прямой доступ к внутренним данным.


**Простыми словами:**

```text
Пользователь видит
только то,
что ему разрешено видеть
```


**Например:**

```text
🏦 Банковский счёт

Можно:
✔ посмотреть баланс
✔ пополнить счёт
✔ снять деньги

Нельзя:
❌ напрямую изменить баланс
```

Инкапсуляция защищает объект от неправильного использования.

---

<div align="center">  
<h2>🔹 Зачем нужна инкапсуляция</h2> 
</div>
---

**Без инкапсуляции:**

```cpp
class BankAccount {

public:

    double balance;

};
```

**Использование:**

```cpp
BankAccount account;

account.balance = -1000000;
```

📌 Объект находится в некорректном состоянии.


**С инкапсуляцией:**

```cpp
class BankAccount {

private:

    double balance;

};
```

Теперь напрямую изменить баланс нельзя.

---

<div align="center">  
<h2>🔹 Access Modifiers</h2> 
</div>
---

**В C++ для инкапсуляции используются:**

```cpp
public
private
protected
```

---

<div align="center">  
<h2>🔹 public</h2> 
</div>
---
Доступно всем.

```cpp
public:
```

**Использование:**

```cpp
object.method();
```

---

<div align="center">  
<h2>🔹 private</h2> 
</div>
---
Доступно только внутри класса.

```cpp
private:
```

**Использование извне:**

```cpp
object.value = 10;
```

Ошибка компиляции.

---

<div align="center">  
<h2>🔹 protected</h2> 
</div>
---
**Доступно:**

- внутри класса
    
- внутри потомков

Недоступно извне.

```cpp
protected:
```

---

<div align="center">  
<h2>🔹 Простейший пример</h2> 
</div>
---
```cpp
class Person {

private:

    int age;

public:

    void setAge(
        int value
    ) {

        age = value;

    }

    int getAge() {

        return age;

    }

};
```

**Использование:**

```cpp
Person user;

user.setAge(18);

std::cout
    << user.getAge();
```

**Результат:**

```text
18
```

---

<div align="center">  
<h2>🔹 Getter</h2> 
</div>
---
Getter — метод для получения значения.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
int getAge() {

    return age;

}
```

===========================

**Использование:**

```cpp
user.getAge();
```

📌 Getter только читает данные.

---

<div align="center">  
<h2>🔹 Setter</h2> 
</div>
---
Setter — метод для изменения значения.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
void setAge(
    int value
) {

    age = value;

}
```

===========================

**Использование:**

```cpp
user.setAge(20);
```

📌 Setter контролирует изменение данных.

---

<div align="center">  
<h2>🔹 Проверка данных</h2> 
</div>
---
Главная причина использования Setter.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
void setAge(
    int value
) {

    if (value >= 0) {

        age = value;

    }

}
```

===========================

**Теперь:**

```cpp
user.setAge(-50);
```

не изменит значение.

📌 Объект остаётся корректным.

---

<div align="center">  
<h2>🔹 Реальный пример</h2> 
</div>
---
```cpp
class BankAccount {

private:

    double balance = 0;

public:

    void deposit(
        double amount
    ) {

        if (amount > 0) {

            balance += amount;

        }

    }

    double getBalance() {

        return balance;

    }

};
```

**Использование:**

```cpp
BankAccount account;

account.deposit(100);

std::cout
    << account.getBalance();
```

**Результат:**

```text
100
```

📌 Баланс нельзя изменить напрямую.

---

<div align="center">  
<h2>🔹 Инкапсуляция и методы</h2> 
</div>
---
Класс может скрывать не только данные.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Car {

public:

    void start() {

        startEngine();

    }

private:

    void startEngine() {

        std::cout
            << "Engine started\n";

    }

};
```

===========================

**Использование:**

```cpp
Car car;

car.start();
```

**Нельзя:**

```cpp
car.startEngine();
```

📌 Внутренний механизм скрыт.

---

<div align="center">  
<h2>🔹 Полная инкапсуляция</h2> 
</div>
---
**Распространённая структура класса:**

```cpp
class User {

private:

    std::string name;
    int age;

public:

    void setName(
        const std::string& value
    ) {

        name = value;

    }

    std::string getName() {

        return name;

    }

};
```

📌 Поля скрыты полностью.

---

<div align="center">  
<h2>🔹 Почему private лучше public</h2> 
</div>
---
**Плохо:**

```cpp
public:

    int health;
```

**Любой код может сделать:**

```cpp
player.health = -99999;
```

**Лучше:**

```cpp
private:

    int health;
```

**И методы:**

```cpp
setHealth()
getHealth()
```

📌 Класс сам контролирует свои данные.

---

<div align="center">  
<h2>🔹 Инкапсуляция в STL</h2> 
</div>
---
Практически все классы стандартной библиотеки используют инкапсуляцию.

**Например:**

```cpp
std::vector
```

**Ты не видишь:**

```text
size
capacity
memory allocation
```

**Но можешь использовать:**

```cpp
push_back()
pop_back()
size()
```

📌 Это и есть инкапсуляция.

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
#include <iostream>

class Player {

private:

    int health = 100;

public:

    void damage(
        int value
    ) {

        if (value > 0) {

            health -= value;

        }

    }

    int getHealth() {

        return health;

    }

};

int main() {

    Player player;

    player.damage(25);

    std::cout
        << player.getHealth();

}
```

**Результат:**

```text
75
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Делать все поля `public`*

*❌ Не проверять данные в Setter*

*❌ Возвращать изменяемые ссылки на приватные данные без необходимости*

*❌ Путать инкапсуляцию и абстракцию*

---

<div align="center">  
<h2>🔹 Инкапсуляция vs Абстракция</h2> 
</div>
---

|      **Инкапсуляция**      |     **Абстракция**     |
| :------------------------: | :--------------------: |
|      Скрывает данные       |   Скрывает сложность   |
|    Использует `private`    | Использует интерфейсы  |
| Защищает состояние объекта | Упрощает использование |

**Пример:**

```cpp
car.start();
```

**Пользователь знает:**

```text
Что делать
```

Это абстракция.


```cpp
private:
    engine;
```

**Пользователь не видит:**
```text
Как устроено внутри
```

Это инкапсуляция.

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- Инкапсуляция защищает данные объекта
    
- `private` — основной инструмент инкапсуляции
    
- Getter получает данные
    
- Setter изменяет данные
    
- Класс должен сам контролировать своё состояние
    
- Хорошая инкапсуляция делает код безопаснее и проще в поддержке

---

**----------------------------------------------------------**