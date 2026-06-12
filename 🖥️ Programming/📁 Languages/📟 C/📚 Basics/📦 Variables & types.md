Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🔹 Что такое переменная</h3> 
</div>
---
Переменная — это область памяти для хранения данных.

```c
int age = 18;
```

📌 `age` хранит число `18`

---

<div align="center">  
<h3>🔹 Создание переменной</h3> 
</div>
---
```c
int number = 10;
float pi = 3.14f;
char letter = 'A';
```

---

<div align="center">  
<h3>🔹 Основные типы данных</h3> 
</div>
---

| **Тип**  |    **Описание**     |
| :------: | :-----------------: |
|  `int`   |     целые числа     |
| `float`  |    дробные числа    |
| `double` |   большие дробные   |
|  `char`  |       символ        |
|  `void`  | отсутствие значения |

---

<div align="center">  
<h3>🔹 int</h3> 
</div>
---
```c
int number = 25;
```

📌 Обычно 4 байта

---

<div align="center">  
<h3>🔹 float</h3> 
</div>
---
```c
float pi = 3.14f;
```

📌 Для дробных чисел

---

<div align="center">  
<h3>🔹 double</h3> 
</div>
---
```c
double bigPi = 3.1415926535;
```

📌 Точнее чем `float`

---

<div align="center">  
<h3>🔹 char</h3> 
</div>
---
```c
char letter = 'A';
```

📌 Хранит один символ

⚠️ `char` использует `' '` а не `" "`

---

<div align="center">  
<h3>🔹 Изменение значения</h3> 
</div>
---
```c
int score = 10;

score = 20;
```

---

<div align="center">  
<h3>🔹 Константы (const)</h3> 
</div>
---
```c
const int MAX = 100;
```

📌 Значение нельзя изменить

---

<div align="center">  
<h3>🔹 Размеры типов</h3> 
</div>
---
```c
#include <stdio.h>

printf("%zu\n", sizeof(int));
printf("%zu\n", sizeof(float));
```

📌 `sizeof()` показывает размер в байтах

---

<div align="center">  
<h3>🔹 Арифметика</h3> 
</div>
---
```c
int a = 10;
int b = 5;

int sum = a + b;
```

---

<div align="center">  
<h3>🔹 Мини-пример</h3> 
</div>
---
```c
#include <stdio.h>

int main() {
    int age = 18;
    float height = 1.75f;
    char grade = 'A';

    printf("Age: %d\n", age);
    printf("Height: %.2f\n", height);
    printf("Grade: %c\n", grade);

    return 0;
}
```

---

<div align="center">  
<h3>🔹 Частые ошибки</h3> 
</div>
---
*❌ Используешь `"A"` вместо `'A'`*

*❌ Забыл инициализацию переменной*

*❌ Путаешь `float` и `double`*

*❌ Переполнение числа (`int`)*

---

<div align="center">  
<h3>💡 Важно понять</h3> 
</div>
---
- переменная = память + значение
    
- тип определяет размер и поведение
    
- `const` защищает данные
    
- `sizeof()` показывает размер типа

---

**--------------------------------------------------------**