Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Reading Files</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Reading Files</h2> 
</div>
---
Reading Files — это чтение данных из файла.

**Используется для:**

- конфигов
    
- логов
    
- сохранений игр
    
- баз данных
    
- текстовых документов
    
- обработки данных

---

<div align="center">  
<h2>🔹 Что понадобится</h2> 
</div>
---
**Для чтения файлов используется:**

```cpp
#include <fstream>
```

---

<div align="center">  
<h2>🔹 Основной класс</h2> 
</div>
---
```cpp
std::ifstream
```

📌 `ifstream` = Input File Stream.

Используется для чтения данных из файла.

---

<div align="center">  
<h2>🔹 Открытие файла</h2> 
</div>
---
```cpp
std::ifstream file("data.txt");
```

📌 Файл откроется автоматически.

---

<div align="center">  
<h2>🔹 Проверка открытия</h2> 
</div>
---
```cpp
if (file.is_open()) {

}
```

---

<div align="center">  
<h2>🔹 Более популярный способ</h2> 
</div>
---
```cpp
if (file) {

}
```

📌 Проверяет успешность открытия.

---

<div align="center">  
<h2>🔹 Чтение одного слова</h2> 
</div>
---
```cpp
std::string text;

file >> text;
```


**Если файл содержит:**

```text
Hello World
```

**Результат:**

```text
Hello
```

📌 Оператор `>>` читает до первого пробела.

---

<div align="center">  
<h2>🔹 Чтение строки</h2> 
</div>
---

<div align="center">  
<h3>🔹 getline()</h3> 
</div>
===========================
```cpp
std::string line;

std::getline(file, line);
```

📌 Считывает всю строку.

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
**Файл:**

```text
Hello World
```

**Код:**

```cpp
std::string line;

std::getline(file, line);

std::cout << line;
```

**Результат:**

```text
Hello World
```

===========================

---

<div align="center">  
<h2>🔹 Чтение всех строк</h2> 
</div>
---

<div align="center">  
<h3>🔹 Через while</h3> 
</div>
===========================
```cpp
std::string line;

while (std::getline(file, line)) {

    std::cout << line << "\n";

}
```

📌 Самый популярный способ чтения текста.

===========================

<div align="center">  
<h3>🔹 Пример файла</h3> 
</div>
===========================
```text
Apple
Banana
Orange
```

**Вывод:**

```text
Apple
Banana
Orange
```

===========================

---

<div align="center">  
<h2>🔹 Чтение чисел</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
int number;

file >> number;
```


**Файл:**

```text
42
```

**Результат:**

```text
42
```

===========================

<div align="center">  
<h3>🔹 Несколько чисел</h3> 
</div>
===========================
```cpp
int a;
int b;

file >> a >> b;
```

**Файл:**

```text
10 20
```

**Результат:**

```text
10
20
```

===========================

---

<div align="center">  
<h2>🔹 Чтение до конца файла</h2> 
</div>
---

<div align="center">  
<h3>🔹 EOF</h3> 
</div>
===========================
```cpp
while (file >> value) {

}
```

📌 Цикл завершится автоматически при достижении конца файла.

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
int number;

while (file >> number) {

    std::cout << number << "\n";

}
```

===========================

---

<div align="center">  
<h2>🔹 Чтение символов</h2> 
</div>
---

<div align="center">  
<h3>🔹 get()</h3> 
</div>
===========================
```cpp
char ch;

file.get(ch);
```

📌 Читает один символ.

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
char ch;

while (file.get(ch)) {

    std::cout << ch;

}
```

===========================

---

<div align="center">  
<h2>🔹 Чтение всего файла</h2> 
</div>
---

<div align="center">  
<h3>🔹 Через stringstream</h3> 
</div>
===========================
```cpp
#include <sstream>
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
std::ifstream file("data.txt");

std::stringstream buffer;

buffer << file.rdbuf();

std::string content =
    buffer.str();
```

📌 Весь файл попадёт в строку.

===========================

---

<div align="center">  
<h2>🔹 Работа с бинарными файлами</h2> 
</div>
---

<div align="center">  
<h3>🔹 Открытие</h3> 
</div>
===========================
```cpp
std::ifstream file(
    "data.bin",
    std::ios::binary
);
```

===========================

<div align="center">  
<h3>🔹 Чтение</h3> 
</div>
===========================
```cpp
file.read(
    reinterpret_cast<char*>(&value),
    sizeof(value)
);
```

**📌 Используется для:**

- изображений
    
- архивов
    
- игровых сохранений
    
- сетевых пакетов

===========================

---

<div align="center">  
<h2>🔹 Закрытие файла</h2> 
</div>
---

<div align="center">  
<h3>🔹 close()</h3> 
</div>
===========================
```cpp
file.close();
```

📌 Обычно не обязательно.

`ifstream` закроет файл автоматически.

===========================

---

<div align="center">  
<h2>🔹 Обработка ошибок</h2> 
</div>
---

<div align="center">  
<h3>🔹 Проверка</h3> 
</div>
===========================
```cpp
if (!file) {

    std::cout
        << "File not found\n";

}
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
std::ifstream file("data.txt");

if (!file) {

    std::cout
        << "Cannot open file\n";

    return 1;
}
```

===========================

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <fstream>
#include <string>

int main() {

    std::ifstream file("data.txt");

    if (!file) {

        std::cout
            << "File not found\n";

        return 1;
    }

    std::string line;

    while (std::getline(file, line)) {

        std::cout
            << line
            << "\n";

    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл проверить открытие файла*

*❌ Используешь `>>`, когда нужен `getline()`*

*❌ Неверный путь к файлу*

*❌ Путаешь текстовый и бинарный режим*

*❌ Читаешь данные не того типа*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `std::ifstream` используется для чтения файлов
    
- `>>` читает до пробела
    
- `getline()` читает всю строку
    
- `get()` читает один символ
    
- `read()` используется для бинарных данных
    
- всегда проверяй успешность открытия файла

---

**----------------------------------------------------------**