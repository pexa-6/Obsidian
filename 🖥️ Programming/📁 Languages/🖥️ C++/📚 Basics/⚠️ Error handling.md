Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Error Handling</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Error Handling</h2> 
</div>
---
Error Handling — это обработка ошибок во время выполнения программы.

**Ошибки могут появляться из-за:**

- неправильного ввода
    
- файлов
    
- памяти
    
- сети
    
- логики программы
    
- исключений (`exceptions`)

---

<div align="center">  
<h2>🔹 Виды ошибок</h2> 
</div>
---

|   **Тип**    |       **Пример**       |
| :----------: | :--------------------: |
| Compile-time |   ошибка компиляции    |
|   Runtime    | ошибка во время работы |
| Logic error  |  неправильная логика   |

---

<div align="center">  
<h2>🔹 Compile-time error</h2> 
</div>
---
```cpp
std::cout << "Hello"
```

📌 Нет `;`

Компилятор остановит сборку.

---

<div align="center">  
<h2>🔹 Runtime error</h2> 
</div>
---
```cpp
int x = 10 / 0;
```

📌 Ошибка во время выполнения.

---

<div align="center">  
<h2>🔹 Logic error</h2> 
</div>
---
```cpp
int result = 2 * 2 + 10;
```

📌 Программа работает…  
но логика может быть неправильной 😄

---

<div align="center">  
<h2>🔹 Exceptions</h2> 
</div>
---
**C++ использует:**

- `try`
    
- `throw`
    
- `catch`

для обработки исключений.

---

<div align="center">  
<h2>🔹 try</h2> 
</div>
---
```cpp
try {

}
```

📌 Блок кода, где может появиться ошибка.

---

<div align="center">  
<h2>🔹 throw</h2> 
</div>
---
```cpp
throw "Error";
```

📌 Генерирует исключение.

---

<div align="center">  
<h2>🔹 catch</h2> 
</div>
---
```cpp
catch (...) {

}
```

📌 Ловит исключение.

---

<div align="center">  
<h2>🔹 Простой пример</h2> 
</div>
---
```cpp
#include <iostream>

int main() {

    try {

        throw "Something went wrong";

    }
    catch (const char* error) {

        std::cout << error << "\n";

    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Исключение через std::exception</h2> 
</div>
---
```cpp
#include <exception>
```

---

<div align="center">  
<h2>🔹 what()</h2> 
</div>
---
```cpp
e.what()
```

📌 Возвращает текст ошибки.

---

<div align="center">  
<h2>🔹 Пример std::exception</h2> 
</div>
---
```cpp
#include <iostream>
#include <exception>

int main() {

    try {

        throw std::runtime_error("Runtime error");

    }
    catch (const std::exception& e) {

        std::cout << e.what() << "\n";

    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 std::runtime_error</h2> 
</div>
---
```cpp
throw std::runtime_error("Error");
```

📌 Стандартная ошибка выполнения.

---

<div align="center">  
<h2>🔹 Проверка деления</h2> 
</div>
---
```cpp
int divide(int a, int b) {

    if (b == 0) {
        throw std::runtime_error(
            "Division by zero"
        );
    }

    return a / b;
}
```

---

<div align="center">  
<h2>🔹 Использование</h2> 
</div>
---
```cpp
try {

    std::cout << divide(10, 0);

}
catch (const std::exception& e) {

    std::cout << e.what();

}
```

---

<div align="center">  
<h2>🔹 Несколько catch</h2> 
</div>
---
```cpp
catch (const std::runtime_error& e) {

}
catch (const std::exception& e) {

}
```

📌 Можно ловить разные типы ошибок.

---

<div align="center">  
<h2>🔹 catch (...)</h2> 
</div>
---
```cpp
catch (...) {

}
```

📌 Ловит любые исключения.

⚠️ Используется редко.

---

<div align="center">  
<h2>🔹 std::terminate</h2> 
</div>
---
Если исключение никто не поймал:

```cpp
std::terminate();
```

📌 Программа завершится.

---

<div align="center">  
<h2>🔹 noexcept</h2> 
</div>
---
```cpp
void test() noexcept {

}
```

📌 Функция не должна бросать исключения.

---

<div align="center">  
<h2>🔹 Assertions</h2> 
</div>
---
```cpp
#include <cassert>

assert(x > 0);
```

📌 Используется для отладки.

**Если условие false:**

- программа остановится

---

<div align="center">  
<h2>🔹 Проверка cin</h2> 
</div>
---
```cpp
int age;

std::cin >> age;

if (std::cin.fail()) {
    std::cout << "Input error\n";
}
```

📌 Ошибка ввода.

---

<div align="center">  
<h2>🔹 Очистка ошибок cin</h2> 
</div>
---
```cpp
std::cin.clear();
std::cin.ignore(1000, '\n');
```

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <stdexcept>

int divide(int a, int b) {

    if (b == 0) {
        throw std::runtime_error(
            "Division by zero"
        );
    }

    return a / b;
}

int main() {

    try {

        std::cout << divide(10, 0);

    }
    catch (const std::exception& e) {

        std::cout << e.what();

    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Пустой `catch (...)`*

*❌ Игнорирование ошибок*

*❌ throw без catch 💀*

*❌ Использование exceptions для обычной логики*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- exceptions отделяют ошибки от основной логики
    
- `throw` создаёт исключение
    
- `catch` обрабатывает его
    
- `std::exception` — базовый класс ошибок

---

**----------------------------------------------------------**