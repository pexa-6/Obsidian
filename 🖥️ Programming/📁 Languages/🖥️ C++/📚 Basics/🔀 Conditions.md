Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Conditions</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Conditions</h2> 
</div>
---
**Conditions (условия) позволяют программе:**

- принимать решения
    
- выполнять разный код
    
- проверять значения
    
- управлять логикой программы

**Программа может:**

- выполнить код
    
- пропустить код
    
- выбрать один из вариантов

---

<div align="center">  
<h2>🔹 if</h2> 
</div>
---
```cpp
if (true) {

}
```

📌 Выполняет код если условие истинно.

---

<div align="center">  
<h2>🔹 Простой пример</h2> 
</div>
---
```cpp
int age = 18;

if (age >= 18) {
    std::cout << "Access allowed\n";
}
```

---

<div align="center">  
<h2>🔹 Условие</h2> 
</div>
---
```cpp
age >= 18
```

**📌 Возвращает:**

- `true`
    
- `false`

---

<div align="center">  
<h2>🔹 Операторы сравнения</h2> 
</div>
---

| **Оператор** |   **Значение**   |
| :----------: | :--------------: |
|    `​==`     |      равно       |
|     `!=`     |     не равно     |
|     `>`      |      больше      |
|     `<`      |      меньше      |
|     `>=`     | больше или равно |
|     `<=`     | меньше или равно |

---

<div align="center">  
<h2>🔹 else</h2> 
</div>
---
```cpp
if (age >= 18) {

}
else {

}
```

📌 Выполняется если `if == false`.

---

<div align="center">  
<h2>🔹 Пример if/else</h2> 
</div>
---
```cpp
int age = 15;

if (age >= 18) {
    std::cout << "Adult\n";
}
else {
    std::cout << "Minor\n";
}
```

---

<div align="center">  
<h2>🔹 else if</h2> 
</div>
---
```cpp
if (score >= 90) {

}
else if (score >= 70) {

}
else {

}
```

📌 Проверка нескольких условий.

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
int score = 85;

if (score >= 90) {
    std::cout << "A\n";
}
else if (score >= 70) {
    std::cout << "B\n";
}
else {
    std::cout << "C\n";
}
```

---

<div align="center">  
<h2>🔹 Вложенные условия</h2> 
</div>
---
```cpp
if (age >= 18) {

    if (isAdmin) {
        std::cout << "Admin panel\n";
    }

}
```

📌 Условия внутри условий.

---

<div align="center">  
<h2>🔹 bool в условиях</h2> 
</div>
---
```cpp
bool online = true;

if (online) {
    std::cout << "User online\n";
}
```

---

<div align="center">  
<h2>🔹 Проверка на false</h2> 
</div>
---
```cpp
if (!online) {

}
```

---

<div align="center">  
<h2>🔹 switch</h2> 
</div>
---
```cpp
switch (value) {

}
```

**📌 Удобен для:**

- фиксированных вариантов
    
- меню
    
- команд

---

<div align="center">  
<h2>🔹 Пример switch</h2> 
</div>
---
```cpp
int option = 2;

switch (option) {

    case 1:
        std::cout << "Play\n";
        break;

    case 2:
        std::cout << "Settings\n";
        break;

    default:
        std::cout << "Unknown\n";
}
```

---

<div align="center">  
<h2>🔹 break в switch</h2> 
</div>
---
```cpp
break;
```

📌 Останавливает `switch`.

---

<div align="center">  
<h2>🔹 Fallthrough</h2> 
</div>
---
```cpp
switch (x) {

    case 1:
        std::cout << "One\n";

    case 2:
        std::cout << "Two\n";
}
```

📌 Без `break`  
код продолжит выполнение дальше.

---

<div align="center">  
<h2>🔹 Тернарный оператор</h2> 
</div>
---
```cpp
condition ? value1 : value2;
```

---

<div align="center">  
<h2>🔹 Пример тернарного оператора</h2> 
</div>
---
```cpp
int age = 20;

std::string result =
    age >= 18 ? "Adult" : "Minor";
```

📌 Короткая форма `if/else`.

---

<div align="center">  
<h2>🔹 Логические операторы</h2> 
</div>
---

| **Оператор** | **Значение** |
| :----------: | :----------: |
|     `&&`     |      И       |
|     \|\|     |     ИЛИ      |
|     `!`      |      НЕ      |

---

<div align="center">  
<h2>🔹 Пример AND</h2> 
</div>
---
```cpp
if (age >= 18 && isAdmin) {

}
```

📌 Оба условия должны быть true.

---

<div align="center">  
<h2>🔹 Пример OR</h2> 
</div>
---
```cpp
if (isAdmin || isModerator) {

}
```

📌 Хотя бы одно условие true.

---

<div align="center">  
<h2>🔹 Пример NOT</h2> 
</div>
---
```cpp
if (!isBanned) {

}
```

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>

int main() {

    int age;

    std::cin >> age;

    if (age >= 18) {
        std::cout << "Access allowed\n";
    }
    else {
        std::cout << "Access denied\n";
    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Путаешь `​=` и `​==` 💀*

*❌ Забыл `break` в `switch`*

*❌ Слишком много вложенных `if`*

*❌ Сложные unreadable conditions*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- условия управляют логикой программы
    
- `if` проверяет условие
    
- `switch` удобен для fixed values
    
- тернарный оператор сокращает код

---

**----------------------------------------------------------**