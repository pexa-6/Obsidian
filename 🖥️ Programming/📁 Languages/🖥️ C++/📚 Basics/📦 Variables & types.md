Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Variables & Types</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое переменная</h2> 
</div>
---
Переменная — это область памяти, которая хранит данные.

**Например:**

- число
    
- текст
    
- символ
    
- true / false

---

<div align="center">  
<h2>🔹 Создание переменной</h2> 
</div>
---
```cpp
int age = 18;
```

**📌 Здесь:**

- `int` → тип данных
    
- `age` → имя переменной
    
- `18` → значение

---

<div align="center">  
<h2>🔹 Структура</h2> 
</div>
---
```cpp
type name = value;
```

---

<div align="center">  
<h2>🔹 Основные типы данных</h2> 
</div>
---

|    **Тип**    |     **Описание**     |
| :-----------: | :------------------: |
|     `int`     |     целые числа      |
|    `float`    |    дробные числа     |
|   `double`    | точные дробные числа |
|    `char`     |        символ        |
|    `bool`     |     true / false     |
| `std::string` |        строка        |

---

<div align="center">  
<h2>🔹 int</h2> 
</div>
---
```cpp
int score = 100;
```

**📌 Хранит:**

- целые числа

---

<div align="center">  
<h2>🔹 float</h2> 
</div>
---
```cpp
float pi = 3.14f;
```

📌 Дробное число.

⚠️ `f` обязателен для `float`.

---

<div align="center">  
<h2>🔹 double</h2> 
</div>
---
```cpp
double price = 19.99;
```

📌 Более точный `float`.

📌 Используется чаще чем `float`.

---

<div align="center">  
<h2>🔹 char</h2> 
</div>
---
```cpp
char letter = 'A';
```

📌 Один символ.

**⚠️ Используются:**

- `' '` для char
    
- `" "` для string

---

<div align="center">  
<h2>🔹 bool</h2> 
</div>
---
```cpp
bool isAdmin = true;
```

**📌 Может быть:**

- `true`
    
- `false`

---

<div align="center">  
<h2>🔹 std::string</h2> 
</div>
---
```cpp
#include <string>

std::string name = "Pexa6";
```

📌 Строка текста.

---

<div align="center">  
<h2>🔹 auto</h2> 
</div>
---
```cpp
auto number = 10;
```

📌 Компилятор сам определяет тип.

---

<div align="center">  
<h2>🔹 Почему auto полезен</h2> 
</div>
---
```cpp
auto result = 3.14;
```

**📌 Код:**

- короче
    
- чище
    
- удобнее

---

<div align="center">  
<h2>🔹 const</h2> 
</div>
---
```cpp
const int maxPlayers = 32;
```

📌 Значение нельзя изменить.

---

<div align="center">  
<h2>🔹 Изменение переменной</h2> 
</div>
---
```cpp
int health = 100;

health = 75;
```

---

<div align="center">  
<h2>🔹 Объявление без значения</h2> 
</div>
---
```cpp
int number;
```

⚠️ Значение может быть мусором.

---

<div align="center">  
<h2>🔹 Инициализация</h2> 
</div>
---
```cpp
int number = 0;
```

📌 Лучше всегда инициализировать переменные.

---

<div align="center">  
<h2>🔹 Несколько переменных</h2> 
</div>
---
```cpp
int x = 1, y = 2, z = 3;
```

---

<div align="center">  
<h2>🔹 sizeof</h2> 
</div>
---
```cpp
std::cout << sizeof(int);
```

📌 Возвращает размер типа в байтах.

---

<div align="center">  
<h2>🔹 Типичные размеры</h2> 
</div>
---

| **Тип**  | **Обычно** |
| :------: | :--------: |
|  `char`  |   1 байт   |
|  `int`   |  4 байта   |
| `float`  |  4 байта   |
| `double` |   8 байт   |

📌 Зависит от платформы.

---

<div align="center">  
<h2>🔹 Переполнение (overflow)</h2> 
</div>
---
```cpp
char x = 127;

x++;
```

📌 Возможен overflow.

---

<div align="center">  
<h2>🔹 Naming style</h2> 
</div>
---
**Хорошо:**

```cpp
int playerHealth;
```

**Плохо:**

```cpp
int x;
```

📌 Хорошие имена делают код понятнее.

---

<div align="center">  
<h2>🔹 snake_case</h2> 
</div>
---
```cpp
int player_health;
```

---

<div align="center">  
<h2>🔹 camelCase</h2> 
</div>
---
```cpp
int playerHealth;
```

📌 Очень популярен в C++.

---

<div align="center">  
<h2>🔹 PascalCase</h2> 
</div>
---
```cpp
int PlayerHealth;
```

**📌 Часто используется:**

- для классов
    
- структур

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <string>

int main() {

    std::string name = "Pexa6";
    int age = 18;
    bool isDeveloper = true;

    std::cout << name << "\n";
    std::cout << age << "\n";
    std::cout << std::boolalpha
              << isDeveloper << "\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Неинициализированные переменные*

*❌ Путаешь `char` и `string`*

*❌ Используешь плохие имена*

*❌ Переполнение типа 💀*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- переменная хранит данные
    
- тип определяет:
    - размер
        
    - диапазон
        
    - поведение
    
- `auto` упрощает код
    
- `const` защищает данные

---

**----------------------------------------------------------**