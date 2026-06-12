Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Loop Control</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Loop Control</h2> 
</div>
---
Loop control — это операторы, которые управляют циклами.

**Они позволяют:**

- остановить цикл
    
- пропустить итерацию
    
- выйти из функции
    
- перейти к метке

---

<div align="center">  
<h2>🔹 Основные операторы</h2> 
</div>
---

| **Оператор** |  **Что делает**  |
| :----------: | :--------------: |
|   `break`    |  выход из цикла  |
|  `continue`  | пропуск итерации |
|   `return`   | выход из функции |
|    `goto`    | переход к метке  |

---

<div align="center">  
<h2>🔹 break</h2> 
</div>
---

<div align="center">  
<h3>🔹 Что делает break</h3> 
</div>
===========================
```cpp
break;
```

**📌 Немедленно завершает:**

- `for`
    
- `while`
    
- `do while`
    
- `switch`

===========================

<div align="center">  
<h3>🔹 Пример break</h3> 
</div>
===========================
```cpp
for (int i = 0; i < 10; i++) {

    if (i == 5) {
        break;
    }

    std::cout << i << "\n";
}
```

**📌 Цикл остановится на:**

```text
5
```

===========================

<div align="center">  
<h3>🔹 break в while</h3> 
</div>
===========================
```cpp
while (true) {

    break;

}
```

**📌 Часто используется:**

- в игровых циклах
    
- меню
    
- обработчиках событий

===========================

<div align="center">  
<h3>🔹 break в switch</h3> 
</div>
===========================
```cpp
switch (option) {

    case 1:
        std::cout << "Play";
        break;

}
```

📌 Без `break`  
выполнение продолжится дальше.

===========================

---

<div align="center">  
<h2>🔹 continue</h2> 
</div>
---

<div align="center">  
<h3>🔹 Что делает continue</h3> 
</div>
===========================
```cpp
continue;
```

📌 Пропускает текущую итерацию цикла.

===========================

<div align="center">  
<h3>🔹 Пример continue</h3> 
</div>
===========================
```cpp
for (int i = 0; i < 5; i++) {

    if (i == 2) {
        continue;
    }

    std::cout << i << "\n";
}
```

📌 Число `2` будет пропущено.

===========================

<div align="center">  
<h3>🔹 continue в while</h3> 
</div>
===========================
```cpp
while (true) {

    continue;

}
```

⚠️ Может создать бесконечный цикл 💀

===========================

---

<div align="center">  
<h2>🔹 return</h2> 
</div>
---

<div align="center">  
<h3>🔹 Что делает return</h3> 
</div>
===========================
```cpp
return;
```

📌 Завершает функцию.

===========================

<div align="center">  
<h3>🔹 return со значением</h3> 
</div>
===========================
```cpp
return 0;
```

📌 Возвращает значение из функции.

===========================

<div align="center">  
<h3>🔹 Пример return</h3> 
</div>
===========================
```cpp
int sum(int a, int b) {

    return a + b;

}
```

===========================

<div align="center">  
<h3>🔹 return внутри цикла</h3> 
</div>
===========================
```cpp
for (int i = 0; i < 10; i++) {

    if (i == 3) {
        return 0;
    }

}
```

📌 Завершится вся функция,  
а не только цикл.

===========================

---

<div align="center">  
<h2>🔹 goto</h2> 
</div>
---

<div align="center">  
<h3>🔹 Что такое goto</h3> 
</div>
===========================
```cpp
goto label;
```

📌 Переходит к указанной метке.

===========================

<div align="center">  
<h3>🔹 Метка</h3> 
</div>
===========================
```cpp
label:
```

===========================

<div align="center">  
<h3>🔹 Пример goto</h3> 
</div>
===========================
```cpp
#include <iostream>

int main() {

    goto skip;

    std::cout << "Hello\n";

skip:

    std::cout << "World\n";

    return 0;
}
```

===========================

<div align="center">  
<h3>🔹 Почему goto не любят</h3> 
</div>
===========================
**Потому что:**

- ломает структуру программы
    
- создаёт spaghetti code 🍝
    
- усложняет отладку

===========================

<div align="center">  
<h3>🔹 Когда goto иногда используют</h3> 
</div>
===========================
**Иногда:**

- low-level code
    
- embedded
    
- cleanup sections
    
- старый legacy code

===========================

---

<div align="center">  
<h2>🔹 Infinite loops</h2> 
</div>
---
```cpp
while (true) {

}
```

📌 Бесконечный цикл.

---

<div align="center">  
<h2>🔹 break + infinite loop</h2> 
</div>
---
```cpp
while (true) {

    if (exitGame) {
        break;
    }

}
```

📌 Очень популярный паттерн.

---

<div align="center">  
<h2>🔹 Флаги остановки</h2> 
</div>
---
```cpp
bool running = true;

while (running) {

    running = false;

}
```

---

<div align="center">  
<h2>🔹 Разница операторов</h2> 
</div>
---

| **Оператор** | **Что останавливает** |
| :----------: | :-------------------: |
|   `break`    |         цикл          |
|  `continue`  |   текущую итерацию    |
|   `return`   |      всю функцию      |
|    `goto`    |    прыжок к метке     |

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>

int main() {

    for (int i = 0; i < 10; i++) {

        if (i == 2) {
            continue;
        }

        if (i == 5) {
            break;
        }

        std::cout << i << "\n";
    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Путаешь `break` и `return`*

*❌ Забыл `break` в `switch` 💀*

*❌ Бесконечный `while(true)`*

*❌ Злоупотребление `goto`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `break` завершает цикл
    
- `continue` пропускает шаг
    
- `return` завершает функцию
    
- `goto` почти всегда можно заменить нормальной логикой

---

**----------------------------------------------------------**