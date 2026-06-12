Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Input</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Input</h2> 
</div>
---
**Input — это получение данных:**

- от пользователя
    
- из консоли
    
- из файла
    
- из устройства

**В C++ для ввода данных чаще всего используется:**

- `std::cin`
    
- `std::getline`

---

<div align="center">  
<h2>🔹 Что используется</h2> 
</div>
---
```cpp
#include <iostream>
```

**📌 Библиотека `iostream` содержит:**

- `cin`
    
- `cout`
    
- `cerr`

---

<div align="center">  
<h2>🔹 std::cin</h2> 
</div>
---
```cpp
int age;

std::cin >> age;
```

📌 `cin` = character input

---

<div align="center">  
<h2>🔹 Оператор >></h2> 
</div>
---
```cpp
std::cin >> value;
```

**📌 `>>`:**

- читает данные
    
- извлекает их из потока ввода

---

<div align="center">  
<h2>🔹 Простой ввод</h2> 
</div>
---
```cpp
#include <iostream>

int main() {
    int age;

    std::cout << "Enter age: ";

    std::cin >> age;

    std::cout << "Age: " << age << "\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Ввод нескольких значений</h2> 
</div>
---
```cpp
int x, y;

std::cin >> x >> y;
```

**📌 Можно вводить:**

```text
10 20
```

---

<div align="center">  
<h2>🔹 Ввод float</h2> 
</div>
---
```cpp
float number;

std::cin >> number;
```

---

<div align="center">  
<h2>🔹 Ввод char</h2> 
</div>
---
```cpp
char letter;

std::cin >> letter;
```

---

<div align="center">  
<h2>🔹 Ввод string</h2> 
</div>
---
```cpp
std::string name;

std::cin >> name;
```

📌 `cin` читает только до пробела

---

<div align="center">  
<h2>🔹 Проблема с пробелами</h2> 
</div>
---
```cpp
std::string fullName;

std::cin >> fullName;
```

**Если ввести:**

```text
John Smith
```

**📌 Будет считано только:**

```text
John
```

---

<div align="center">  
<h2>🔹 std::getline</h2> 
</div>
---
```cpp
std::string fullName;

std::getline(std::cin, fullName);
```

📌 Читает всю строку целиком

---

<div align="center">  
<h2>🔹 getline + cin проблема</h2> 
</div>
---
```cpp
int age;
std::cin >> age;

std::string name;
std::getline(std::cin, name);
```

📌 `getline()` может пропуститься из-за `\n`

---

<div align="center">  
<h2>🔹 Решение через ignore()</h2> 
</div>
---
```cpp
std::cin.ignore();

std::getline(std::cin, name);
```

---

<div align="center">  
<h2>🔹 Проверка ошибок ввода</h2> 
</div>
---
```cpp
int age;

std::cin >> age;

if (std::cin.fail()) {
    std::cout << "Input error\n";
}
```

**📌 Например:**

- ввод текста вместо числа

---

<div align="center">  
<h2>🔹 Очистка ошибок</h2> 
</div>
---
```cpp
std::cin.clear();
std::cin.ignore(1000, '\n');
```

📌 Используется после ошибки ввода

---

<div align="center">  
<h2>🔹 EOF</h2> 
</div>
---
```cpp
while (std::cin >> value) {
    std::cout << value << "\n";
}
```

📌 Цикл работает пока ввод успешен

---

<div align="center">  
<h2>🔹 Буфер ввода</h2> 
</div>
---
`cin` использует буфер.

**Пользователь:**

1. вводит данные
    
2. нажимает Enter
    
3. данные отправляются программе

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <string>

int main() {
    std::string name;
    int age;

    std::cout << "Enter name: ";
    std::getline(std::cin, name);

    std::cout << "Enter age: ";
    std::cin >> age;

    std::cout << "Hello, " << name << "\n";
    std::cout << "Age: " << age << "\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл `#include <string>`*

*❌ Путаешь `<<` и `>>`*

*❌ Используешь `cin` для строк с пробелами*

*❌ Забыл `ignore()` после `cin`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `cin` читает данные из потока ввода
    
- `>>` читает до пробела
    
- `getline()` читает всю строку
    
- ошибки ввода нужно проверять

---

**----------------------------------------------------------**