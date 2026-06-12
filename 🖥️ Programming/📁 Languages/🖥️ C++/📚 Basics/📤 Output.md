Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Output</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Output</h2> 
</div>
---
**Output — это вывод данных из программы:**

- в консоль
    
- в файл
    
- в терминал
    
- пользователю

**В C++ для вывода чаще всего используется:**

- `std::cout`
    
- `std::cerr`
    
- `std::clog`

---

<div align="center">  
<h2>🔹 Что используется</h2> 
</div>
---
```cpp
#include <iostream>
```

**📌 Библиотека `iostream` содержит:**

- вывод (`cout`)
    
- ввод (`cin`)
    
- ошибки (`cerr`)

---

<div align="center">  
<h2>🔹 std::cout</h2> 
</div>
---
```cpp
std::cout << "Hello, world!";
```

📌 `cout` = character output

---

<div align="center">  
<h2>🔹 Оператор <<</h2> 
</div>
---
```cpp
std::cout << "Hello";
```

**📌 `<<` называется:**

- stream insertion operator

Он отправляет данные в поток вывода.

---

<div align="center">  
<h2>🔹 Вывод текста</h2> 
</div>
---
```cpp
std::cout << "Hello\n";
std::cout << "Programming in C++\n";
```

---

<div align="center">  
<h2>🔹 endl</h2> 
</div>
---
```cpp
std::cout << "Hello" << std::endl;
```

**📌 `std::endl`:**

- делает новую строку
    
- очищает буфер вывода

---

<div align="center">  
<h2>🔹 Разница между \n и std::endl</h2> 
</div>
---

|     **`\n`**      |   **`std::endl`**    |
| :---------------: | :------------------: |
|   новая строка    | новая строка + flush |
|      быстрее      |      медленнее       |
| используется чаще |      нужен реже      |

📌 Обычно лучше использовать `\n`

---

<div align="center">  
<h2>🔹 Вывод переменных</h2> 
</div>
---
```cpp
int age = 18;

std::cout << age;
```

---

<div align="center">  
<h2>🔹 Вывод нескольких значений</h2> 
</div>
---
```cpp
std::cout << "Age: " << age << "\n";
```

📌 Можно соединять данные через `<<`

---

<div align="center">  
<h2>🔹 Вывод float</h2> 
</div>
---
```cpp
float pi = 3.14f;

std::cout << pi << "\n";
```

---

<div align="center">  
<h2>🔹 bool</h2> 
</div>
---
```cpp
bool isAdmin = true;

std::cout << isAdmin << "\n";
```

**📌 По умолчанию:**

- `1` = true
    
- `0` = false

---

<div align="center">  
<h2>🔹 boolalpha</h2> 
</div>
---
```cpp
std::cout << std::boolalpha;
std::cout << true;
```

**📌 Вывод:**

```text
true
```

---

<div align="center">  
<h2>🔹 Вывод символов</h2> 
</div>
---
```cpp
char letter = 'A';

std::cout << letter;
```

---

<div align="center">  
<h2>🔹 std::cerr</h2> 
</div>
---
```cpp
std::cerr << "Error!\n";
```

📌 Используется для ошибок

**Особенности:**

- выводится сразу
    
- отдельный поток ошибок

---

<div align="center">  
<h2>🔹 std::clog</h2> 
</div>
---
```cpp
std::clog << "Log message\n";
```

📌 Используется для логов и отладки

---

<div align="center">  
<h2>🔹 using namespace std</h2> 
</div>
---
```cpp
using namespace std;
```

**После этого можно писать:**

```cpp
cout << "Hello";
```

---

<div align="center">  
<h2>🔹 Почему многие не любят using namespace std</h2> 
</div>
---
**Потому что:**

- загрязняет namespace
    
- может вызывать конфликты имён
    
- плохая практика для больших проектов

📌 В маленьких программах допустимо.

---

<div align="center">  
<h2>🔹 Форматирование вывода</h2> 
</div>
---
```cpp
#include <iomanip>

std::cout << std::fixed;
std::cout << std::setprecision(2);

std::cout << 3.14159;
```

**📌 Вывод:**

```text
3.14
```

---

<div align="center">  
<h2>🔹 Escape sequences</h2> 
</div>
---

| **Символ** | **Значение**  |
| :--------: | :-----------: |
|    `\n`    | новая строка  |
|    `\t`    |      таб      |
|    `\"`    |    кавычки    |
|    `\\`    | обратный слэш |

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>

int main() {
    std::string name = "Pexa6";
    int age = 18;

    std::cout << "Name: " << name << "\n";
    std::cout << "Age: " << age << "\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл `#include <iostream>`*

*❌ Забыл `std::`*

*❌ Путаешь `<<` и `>>`*

*❌ Используешь `std::endl` слишком часто*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `cout` работает через потоки
    
- `<<` отправляет данные в поток
    
- `\n` обычно лучше чем `endl`
    
- `cerr` используется для ошибок

---

**----------------------------------------------------------**