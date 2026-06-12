Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>🔹 for</h2> 
</div>
---
```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}
```

📌 Используется когда известно количество повторений

---

<div align="center">  
<h2>🔹 Структура for</h2> 
</div>
---
```c
for (начало; условие; изменение)
```

---

<div align="center">  
<h2>🔹 while</h2> 
</div>
---
```c
int i = 0;

while (i < 5) {
    printf("%d\n", i);

    i++;
}
```

📌 Выполняется пока условие `true`

---

<div align="center">  
<h2>🔹 do while</h2> 
</div>
---
```c
int i = 0;

do {
    printf("%d\n", i);

    i++;
} while (i < 5);
```

📌 Выполнится минимум один раз

---

<div align="center">  
<h2>🔹 Бесконечный цикл</h2> 
</div>
---
```c
while (1) {
    printf("Loop\n");
}
```

**📌 Часто используется:**

- в embedded
    
- серверах
    
- игровых циклах

---

<div align="center">  
<h2>🔹 Вложенные циклы</h2> 
</div>
---
```c
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        printf("%d %d\n", i, j);
    }
}
```

---

<div align="center">  
<h2>🔹 Перебор массива</h2> 
</div>
---
```c
int numbers[3] = {10, 20, 30};

for (int i = 0; i < 3; i++) {
    printf("%d\n", numbers[i]);
}
```

---

<div align="center">  
<h2>🔹 break</h2> 
</div>
---
```c
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;
    }

    printf("%d\n", i);
}
```

📌 Останавливает цикл

---

<div align="center">  
<h2>🔹 continue</h2> 
</div>
---
```c
for (int i = 0; i < 5; i++) {
    if (i == 2) {
        continue;
    }

    printf("%d\n", i);
}
```

📌 Пропускает текущую итерацию

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```c
#include <stdio.h>

int main() {
    for (int i = 1; i <= 5; i++) {
        printf("Number: %d\n", i);
    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл `i++` → бесконечный цикл 💀*

*❌ Выход за границы массива*

*❌ Неправильное условие*

*❌ Путаешь `while` и `do while`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `for` = известно количество повторений
    
- `while` = цикл по условию
    
- `do while` = минимум 1 выполнение
    
- `break` и `continue` управляют циклом

---

**--------------------------------------------------------**