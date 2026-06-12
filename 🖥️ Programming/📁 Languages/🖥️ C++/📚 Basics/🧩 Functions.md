Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Functions</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Function</h2> 
</div>
---
**Function (функция) — это блок кода, который:**

- выполняет задачу
    
- может принимать данные
    
- может возвращать результат

**📌 Функции помогают:**

- разделять код
    
- переиспользовать логику
    
- делать программу чище

---

<div align="center">  
<h2>🔹 Зачем нужны функции</h2> 
</div>
---
**Без функций код быстро превращается в:**

- огромный `main()`
    
- копипасту
    
- хаос 💀

**Функции делают код:**

- понятнее
    
- удобнее
    
- масштабируемее

---

<div align="center">  
<h2>🔹 Структура функции</h2> 
</div>
---
```cpp
return_type name(parameters) {

}
```

---

<div align="center">  
<h2>🔹 Простой пример</h2> 
</div>
---
```cpp
void hello() {

    std::cout << "Hello\n";

}
```

---

<div align="center">  
<h2>🔹 Вызов функции</h2> 
</div>
---
```cpp
hello();
```

📌 Код внутри функции выполнится.

---

<div align="center">  
<h2>🔹 void</h2> 
</div>
---
```cpp
void test() {

}
```

**📌 `void` означает:**

- функция ничего не возвращает

---

<div align="center">  
<h2>🔹 return</h2> 
</div>
---
```cpp
return value;
```

📌 Возвращает значение из функции.

---

<div align="center">  
<h2>🔹 Функция с return</h2> 
</div>
---
```cpp
int sum() {

    return 10 + 5;

}
```

---

<div align="center">  
<h2>🔹 Получение результата</h2> 
</div>
---
```cpp
int result = sum();
```

---

<div align="center">  
<h2>🔹 Параметры</h2> 
</div>
---
```cpp
void hello(std::string name) {

}
```

📌 Параметры — входные данные функции.

---

<div align="center">  
<h2>🔹 Аргументы</h2> 
</div>
---
```cpp
hello("Pexa6");
```

📌 Аргументы — значения при вызове функции.

---

<div align="center">  
<h2>🔹 Пример функции</h2> 
</div>
---
```cpp
#include <iostream>

void greet(std::string name) {

    std::cout
        << "Hello, "
        << name
        << "\n";

}
```

---

<div align="center">  
<h2>🔹 Несколько параметров</h2> 
</div>
---
```cpp
int sum(int a, int b) {

    return a + b;

}
```

---

<div align="center">  
<h2>🔹 Вызов</h2> 
</div>
---
```cpp
std::cout << sum(10, 20);
```

---

<div align="center">  
<h2>🔹 Локальные переменные</h2> 
</div>
---
```cpp
void test() {

    int x = 10;

}
```

📌 Переменная существует только внутри функции.

---

<div align="center">  
<h2>🔹 Scope</h2> 
</div>
---
```cpp
{
}
```

📌 Область видимости переменной.

---

<div align="center">  
<h2>🔹 Глобальные переменные</h2> 
</div>
---
```cpp
int globalValue = 100;
```

📌 Видна почти во всей программе.

⚠️ Часто считается плохой практикой.

---

<div align="center">  
<h2>🔹 Default arguments</h2> 
</div>
---
```cpp
void hello(std::string name = "Guest") {

}
```

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
hello();
hello("Alex");
```

---

<div align="center">  
<h2>🔹 Function overloading</h2> 
</div>
---
```cpp
int sum(int a, int b);
float sum(float a, float b);
```

📌 Одна функция —  
разные параметры.

---

<div align="center">  
<h2>🔹 Inline function</h2> 
</div>
---
```cpp
inline int square(int x) {

    return x * x;

}
```

📌 Компилятор может встроить функцию прямо в код.

---

<div align="center">  
<h2>🔹 Recursion</h2> 
</div>
---
```cpp
void test() {

    test();

}
```

📌 Функция вызывает саму себя.

---

<div align="center">  
<h2>🔹 Пример recursion</h2> 
</div>
---
```cpp
int factorial(int n) {

    if (n <= 1) {
        return 1;
    }

    return n * factorial(n - 1);

}
```

---

<div align="center">  
<h2>🔹 Function prototype</h2> 
</div>
---
```cpp
int sum(int a, int b);
```

📌 Объявление функции.

---

<div align="center">  
<h2>🔹 Почему prototype нужен</h2> 
</div>
---
**Компилятор должен знать о функции:**

- до её использования

---

<div align="center">  
<h2>🔹 Разделение на .h и .cpp</h2> 
</div>
---
```text
math.h
math.cpp
main.cpp
```

📌 Большие проекты разделяют код по файлам.

---

<div align="center">  
<h2>🔹 Передача по значению</h2> 
</div>
---
```cpp
void test(int x) {

}
```

📌 Создаётся копия значения.

---

<div align="center">  
<h2>🔹 Передача по ссылке</h2> 
</div>
---
```cpp
void test(int& x) {

}
```

📌 Работа с оригиналом.

---

<div align="center">  
<h2>🔹 const reference</h2> 
</div>
---
```cpp
void print(const std::string& text) {

}
```

📌 Очень популярный modern C++ стиль.

---

<div align="center">  
<h2>🔹 Почему const& полезен</h2> 
</div>
---
**Позволяет:**

- не копировать объект
    
- защитить данные от изменения

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>

int sum(int a, int b) {

    return a + b;

}

int main() {

    int result = sum(10, 20);

    std::cout << result << "\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл `return`*

*❌ Неправильный тип возврата*

*❌ Путаешь параметры и аргументы*

*❌ Бесконечная рекурсия 💀*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- функции разделяют логику
    
- `return` возвращает значение
    
- параметры принимают данные
    
- `const&` очень важен в modern C++

---

**----------------------------------------------------------**