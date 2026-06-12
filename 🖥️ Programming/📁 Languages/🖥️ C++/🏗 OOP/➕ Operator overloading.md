Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Operator Overloading</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Operator Overloading</h2> 
</div>
---
Перегрузка операторов (Operator Overloading) — это возможность изменить поведение стандартных операторов для собственных классов.

**Например:**

```cpp
+
-
*
/
==
<
>
[]
()
<<
>>
```

**Для встроенных типов:**

```cpp
int a = 10;
int b = 20;

std::cout << a + b;
```

===========================

Компилятор знает как складывать числа.

**Но если создать собственный класс:**

```cpp
class Vector2 {

};
```

**то такое уже не сработает:**

```cpp
Vector2 a;
Vector2 b;

a + b;
```

===========================

**Ошибка:**

```text
No operator "+"
```

📌 Operator Overloading позволяет определить собственную реализацию оператора.

---

<div align="center">  
<h2>🔹 Общий синтаксис</h2> 
</div>
---

```cpp
return_type operatorOP(
    parameters
);
```

**Например:**

```cpp
operator+
operator-
operator==
```

---

<div align="center">  
<h2>🔹 Перегрузка +</h2> 
</div>
---

<div align="center">  
<h3>🔹 Класс</h3> 
</div>
===========================
```cpp
class Vector2 {

public:

    int x;
    int y;

};
```

===========================

<div align="center">  
<h3>🔹 Оператор +</h3> 
</div>
===========================
```cpp
Vector2 operator+(
    const Vector2& other
) {

    return {

        x + other.x,
        y + other.y

    };

}
```

===========================

<div align="center">  
<h3>Полный пример:</h3> 
</div>
===========================
```cpp
class Vector2 {

public:

    int x;
    int y;

    Vector2 operator+(
        const Vector2& other
    ) {

        return {

            x + other.x,
            y + other.y

        };

    }

};
```

===========================

<div align="center">  
<h3>Использование:</h3> 
</div>
===========================
```cpp
Vector2 a{1, 2};
Vector2 b{3, 4};

Vector2 c = a + b;
```

===========================

<div align="center">  
<h3>Результат:</h3> 
</div>
===========================
```text
c.x = 4
c.y = 6
```

===========================

---

<div align="center">  
<h2>🔹 Перегрузка -</h2> 
</div>
---
```cpp
Vector2 operator-(
    const Vector2& other
) {

    return {

        x - other.x,
        y - other.y

    };

}
```

<div align="center">  
<h3>Использование:</h3> 
</div>
===========================
```cpp
Vector2 c = a - b;
```

===========================

---

<div align="center">  
<h2>🔹 Перегрузка *</h2> 
</div>
---
```cpp
Vector2 operator*(
    int value
) {

    return {

        x * value,
        y * value

    };

}
```

<div align="center">  
<h3>Использование:</h3> 
</div>
===========================
```cpp
Vector2 c = a * 5;
```

===========================

---

<div align="center">  
<h2>🔹 Перегрузка ==</h2> 
</div>
---

<div align="center">  
<h3>🔹 Проверка равенства</h3> 
</div>
===========================
```cpp
bool operator==(
    const Vector2& other
) {

    return

        x == other.x &&
        y == other.y;

}
```

===========================

<div align="center">  
<h3>Использование:</h3> 
</div>
===========================
```cpp
if (a == b) {

}
```

===========================

---

<div align="center">  
<h2>🔹 Перегрузка !=</h2> 
</div>
---
```cpp
bool operator!=(
    const Vector2& other
) {

    return !(*this == other);

}
```

📌 Часто строится через `​==`.

---

<div align="center">  
<h2>🔹 Перегрузка ‹</h2> 
</div>
---
```cpp
bool operator<(
    const Vector2& other
) {

    return x < other.x;

}
```

<div align="center">  
<h3>Используется для:</h3> 
</div>
===========================
```cpp
std::set
std::map
std::sort
```

===========================

---

<div align="center">  
<h2>🔹 Перегрузка []</h2> 
</div>
---
Позволяет обращаться к объекту как к массиву.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Array {

private:

    int data[10];

public:

    int& operator[](
        int index
    ) {

        return data[index];

    }

};
```

<div align="center">  
<h3>Использование:</h3> 
</div>
===========================
```cpp
Array arr;

arr[0] = 100;
```

📌 Выглядит как обычный массив.

===========================

---

<div align="center">  
<h2>🔹 Перегрузка ()</h2> 
</div>
---
Позволяет вызывать объект как функцию.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Printer {

public:

    void operator()() {

        std::cout
            << "Hello";

    }

};
```

<div align="center">  
<h3>Использование:</h3> 
</div>
===========================
```cpp
Printer p;

p();
```

===========================

<div align="center">  
<h3>Результат:</h3> 
</div>
===========================
```text
Hello
```

📌 Так работают многие функциональные объекты STL.

===========================

---

<div align="center">  
<h2>🔹 Перегрузка <<</h2> 
</div>
---
Очень популярная перегрузка.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
class Point {

public:

    int x;
    int y;

};
```

===========================

===========================
```cpp
std::ostream&
operator<<(
    std::ostream& out,
    const Point& p
) {

    out
        << "("
        << p.x
        << ", "
        << p.y
        << ")";

    return out;

}
```

===========================

<div align="center">  
<h3>Использование:</h3> 
</div>
===========================
```cpp
Point p{10, 20};

std::cout << p;
```

===========================

<div align="center">  
<h3>Результат:</h3> 
</div>
===========================
```text
(10, 20)
```

📌 Используется очень часто.

===========================

---

<div align="center">  
<h2>🔹 Перегрузка >></h2> 
</div>
---
Позволяет читать объект через поток.

```cpp
std::istream&
operator>>(
    std::istream& in,
    Point& p
) {

    in
        >> p.x
        >> p.y;

    return in;

}
```

<div align="center">  
<h3>Использование:</h3> 
</div>
===========================
```cpp
std::cin >> p;
```

===========================

---

<div align="center">  
<h2>🔹 Оператор присваивания</h2> 
</div>
---

<div align="center">  
<h3>🔹 Перегрузка =</h3> 
</div>
===========================
```cpp
MyClass&
operator=(
    const MyClass& other
);
```

📌 Особенно важен при работе с динамической памятью.

===========================

---

<div align="center">  
<h2>🔹 this внутри операторов</h2> 
</div>
---
```cpp
return *this;
```

📌 Часто используется для цепочек вызовов.

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
obj
    = value1
    = value2;
```

===========================

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
#include <iostream>

class Vector2 {

public:

    int x;
    int y;

    Vector2(
        int x,
        int y
    )
        : x(x),
          y(y)
    {

    }

    Vector2 operator+(
        const Vector2& other
    ) {

        return {

            x + other.x,
            y + other.y

        };

    }

};

int main() {

    Vector2 a(1, 2);
    Vector2 b(3, 4);

    Vector2 c = a + b;

    std::cout
        << c.x
        << " "
        << c.y;

}
```

**Результат:**

```text
4 6
```

---

<div align="center">  
<h2>🔹 Какие операторы можно перегружать</h2> 
</div>
---

<div align="center">  
<h3>🔹 Самые популярные</h3> 
</div>
===========================
```cpp
+
-
*
/
%
==
!=
<
>
<=
>=
[]
()
<<
>>
=
+=
-=
*=
++
--
```

===========================

---

<div align="center">  
<h2>🔹 Какие нельзя перегружать</h2> 
</div>
---

**Нельзя изменить:**

```cpp
.
.*
::
?:
sizeof
typeid
```

📌 Это запрещено стандартом C++.

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Перегружать оператор без логического смысла*

*❌ Возвращать ссылки на временные объекты*

*❌ Забывать `const`*

*❌ Перегружать всё подряд ради красоты*

*❌ Делать неожиданные действия*

**Плохо:**

```cpp
a + b
```

удаляет файл 😄

---

<div align="center">  
<h2>🔹 Когда использовать</h2> 
</div>
---

**Хорошие примеры:**

```cpp
Vector
Matrix
Complex
String
Date
SmartPointer
```

**Плохие примеры:**

```cpp
Database
NetworkClient
Logger
```

📌 Оператор должен вести себя так, как его ожидает программист.

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
----
- Operator Overloading позволяет изменять поведение операторов для собственных классов
    
- Перегрузка делает код более естественным и читаемым
    
- Наиболее популярны `+`, `​==`, `[]`, `()`, `<<`, `>>`
    
- Не стоит перегружать операторы без очевидного смысла
    
- Хорошая перегрузка выглядит так, будто оператор был встроен в язык изначально

---

**----------------------------------------------------------**