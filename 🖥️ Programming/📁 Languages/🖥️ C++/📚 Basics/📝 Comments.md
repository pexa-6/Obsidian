Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Comments</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое комментарии</h2> 
</div>
---
**Комментарии — это текст внутри кода, который:**

- не выполняется программой
    
- нужен для объяснений
    
- помогает читать код
    
- используется для заметок и документации

Компилятор игнорирует комментарии.

---

<div align="center">  
<h2>🔹 Однострочный комментарий</h2> 
</div>
---
```cpp
// This is comment
```

📌 Всё после `//` считается комментарием.

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
int age = 18; // user age
```

---

<div align="center">  
<h2>🔹 Многострочный комментарий</h2> 
</div>
---
```cpp
/*
    Multi-line
    comment
*/
```

**📌 Подходит для:**

- больших описаний
    
- временного отключения кода

---

<div align="center">  
<h2>🔹 Пример большого комментария</h2> 
</div>
---
```cpp
/*
    Login system
    TODO:
    - add database
    - add hashing
*/
```

---

	<div align="center">  
	<h2>🔹 Комментарии для отключения кода</h2> 
	</div>
---
```cpp
/*
std::cout << "Disabled";
*/
```

📌 Иногда используется для тестов.

⚠️ Но лучше использовать Git, а не “кладбище старого кода” 😄

---

<div align="center">  
<h2>🔹 TODO комментарии</h2> 
</div>
---
```cpp
// TODO: optimize algorithm
```

📌 Используются как заметки разработчика.

**Многие IDE умеют:**

- автоматически находить TODO

---

<div align="center">  
<h2>🔹 FIXME</h2> 
</div>
---
```cpp
// FIXME: memory leak
```

📌 Пометка проблемы или бага.

---

<div align="center">  
<h2>🔹 NOTE</h2> 
</div>
---
```cpp
// NOTE: this function is slow
```

📌 Важная информация.

---

<div align="center">  
<h2>🔹 Documentation comments</h2> 
</div>
---
**Некоторые инструменты:**

- Doxygen
    
- IDE
    
- генераторы документации

используют специальные комментарии.

---

<div align="center">  
<h2>🔹 Пример Doxygen</h2> 
</div>
---
```cpp
/**
 * Sum two numbers
 */
int sum(int a, int b);
```

---

<div align="center">  
<h2>🔹 Хорошие комментарии</h2> 
</div>
---
```cpp
// Convert milliseconds to seconds
int seconds = ms / 1000;
```

**📌 Объясняют:**

- ЗАЧЕМ код
    
- ЛОГИКУ
    
- причину решения

---

<div align="center">  
<h2>🔹 Плохие комментарии</h2> 
</div>
---
```cpp
// increment i
i++;
```

📌 Комментарий ничего полезного не объясняет.

---

<div align="center">  
<h2>🔹 Когда комментарии не нужны</h2> 
</div>
---
**Если код уже понятен:**

```cpp
playerHealth--;
```

📌 Иногда хороший нейминг лучше комментариев.

---

<div align="center">  
<h2>🔹 Комментарии и clean code</h2> 
</div>
---
**Плохой код:**

```cpp
// calculate score
```

```cpp
x = a * b / c;
```

**Хороший код:**

```cpp
int finalScore =
    damage * comboMultiplier / armor;
```

📌 Хорошие имена уменьшают необходимость комментариев.

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Слишком много комментариев*

*❌ Комментарии очевидных вещей*

*❌ Старые комментарии не совпадают с кодом*

*❌ Огромные “стены текста” 💀*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- комментарии нужны людям, а не компилятору
    
- хороший код уменьшает количество комментариев
    
- комментарии должны объяснять “почему”, а не “что”

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>

int main() {

    // User age
    int age = 18;

    /*
        Output age
    */
    std::cout << age << "\n";

    return 0;
}
```

---

**----------------------------------------------------------**