Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Math Operations</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Math Operations</h2> 
</div>
---
Math operations — это математические операции в C++.

**Используются для:**

- вычислений
    
- игр
    
- физики
    
- графики
    
- алгоритмов
    
- инженерии
    
- AI
    
- почти всего 😄

---

<div align="center">  
<h2>🔹 Основные операторы</h2> 
</div>
---

| **Оператор** |    **Значение**    |
| :----------: | :----------------: |
|     `+`      |      сложение      |
|     `-`      |     вычитание      |
|     `*`      |     умножение      |
|     `/`      |      деление       |
|     `%`      | остаток от деления |

---

<div align="center">  
<h2>🔹 Сложение</h2> 
</div>
---
```cpp
int result = 10 + 5;
```

---

<div align="center">  
<h2>🔹 Вычитание</h2> 
</div>
---
```cpp
int result = 10 - 5;
```

---

<div align="center">  
<h2>🔹 Умножение</h2> 
</div>
---
```cpp
int result = 10 * 5;
```

---

<div align="center">  
<h2>🔹 Деление</h2> 
</div>
---
```cpp
int result = 10 / 2;
```

---

<div align="center">  
<h2>🔹 Деление int</h2> 
</div>
---
```cpp
std::cout << 5 / 2;
```

**📌 Результат**:

```text
2
```

**⚠️ Потому что:**

- `int / int = int`

---

<div align="center">  
<h2>🔹 Деление float</h2> 
</div>
---
```cpp
std::cout << 5.0 / 2;
```

**📌 Результат:**

```text
2.5
```

---

<div align="center">  
<h2>🔹 Остаток от деления</h2> 
</div>
---
```cpp
int result = 10 % 3;
```

**📌 Результат:**

```text
1
```

---

<div align="center">  
<h2>🔹 Инкремент</h2> 
</div>
---
```cpp
x++;
```

📌 Увеличивает значение на 1.

---

<div align="center">  
<h2>🔹 Декремент</h2> 
</div>
---
```cpp
x--;
```

📌 Уменьшает значение на 1.

---

<div align="center">  
<h2>🔹 Prefix increment</h2> 
</div>
---
```cpp
++x;
```

📌 Сначала увеличивает значение.

---

<div align="center">  
<h2>🔹 Postfix increment</h2> 
</div>
---
```cpp
x++;
```

📌 Сначала использует старое значение.

---

<div align="center">  
<h2>🔹 Compound operators</h2> 
</div>
---

| **Оператор** |     **Значение**      |
| :----------: | :-------------------: |
|     `+=`     |      плюс равно       |
|     `-=`     |      минус равно      |
|     `*=`     | умножить и присвоить  |
|     `/=`     | разделить и присвоить |

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
x += 5;
```

**📌 То же самое что:**

```cpp
x = x + 5;
```

---

<div align="center">  
<h2>🔹 Приоритет операций</h2> 
</div>
---
```cpp
int result = 2 + 3 * 4;
```

**📌 Результат:**

```text
14
```

---

<div align="center">  
<h2>🔹 Скобки</h2> 
</div>
---
```cpp
int result = (2 + 3) * 4;
```

**📌 Результат:**

```text
20
```

---

<div align="center">  
<h2>🔹</h2> 
</div>
---
```cpp
#include <cmath>
```

📌 Библиотека математических функций.

---

<div align="center">  
<h2>🔹 sqrt()</h2> 
</div>
---
```cpp
std::sqrt(25);
```

📌 Квадратный корень.

---

<div align="center">  
<h2>🔹 pow()</h2> 
</div>
---
```cpp
std::pow(2, 3);
```

**📌 Степень:**

```text
2³
```

---

<div align="center">  
<h2>🔹 abs()</h2> 
</div>
---
```cpp
std::abs(-10);
```

📌 Модуль числа.

---

<div align="center">  
<h2>🔹 round()</h2> 
</div>
---
```cpp
std::round(3.6);
```

📌 Округление.

---

<div align="center">  
<h2>🔹 floor()</h2> 
</div>
---
```cpp
std::floor(3.9);
```

📌 Округление вниз.

---

<div align="center">  
<h2>🔹 ceil()</h2> 
</div>
---
```cpp
std::ceil(3.1);
```

📌 Округление вверх.

---

<div align="center">  
<h2>🔹 min / max</h2> 
</div>
---
```cpp
std::max(10, 20);
std::min(10, 20);
```

---

<div align="center">  
<h2>🔹 Random numbers</h2> 
</div>
---
```cpp
rand() % 100
```

**📌 Случайное число:**

- от 0 до 99

⚠️ Старый способ.

---

<div align="center">  
<h2>🔹 Modern random</h2> 
</div>
---
```cpp
#include <random>
```

📌 Современная генерация случайных чисел.

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <cmath>

int main() {

    int a = 10;
    int b = 3;

    std::cout << a + b << "\n";
    std::cout << a - b << "\n";
    std::cout << a * b << "\n";
    std::cout << a / b << "\n";
    std::cout << a % b << "\n";

    std::cout << std::pow(2, 4);

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Деление на 0 💀*

*❌ `int / int` вместо float*

*❌ Забываешь `<cmath>`*

*❌ Путаешь `​=` и `​==`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- тип данных влияет на математику
    
- `int` деление обрезает дробную часть
    
- `<cmath>` даёт мощные math функции
    
- скобки важны для порядка операций

---

**----------------------------------------------------------**