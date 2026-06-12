Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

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

📌 Полностью останавливает цикл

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
<h2>🔹 return</h2> 
</div>
---
```c
int main() {
    for (int i = 0; i < 10; i++) {
        if (i == 3) {
            return 0;
        }

        printf("%d\n", i);
    }
}
```

📌 Завершает всю функцию

---

<div align="center">  
<h2>🔹 goto</h2> 
</div>
---
```c
int i = 0;

start:

printf("%d\n", i);

i++;

if (i < 5) {
    goto start;
}
```

📌 Переход к метке

---

<div align="center">  
<h2>🔹 Метка (label)</h2> 
</div>
---
```c
label:
```

📌 Точка перехода для `goto`

---

<div align="center">  
<h2>🔹 Выход из вложенных циклов</h2> 
</div>
---
```c
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {

        if (i == 1 && j == 1) {
            goto end;
        }

        printf("%d %d\n", i, j);
    }
}

end:

printf("Exit\n");
```

📌 Иногда `goto` используют для быстрого выхода

---

<div align="center">  
<h2>🔹 Бесконечный цикл + break</h2> 
</div>
---
```c
while (1) {
    int x;

    scanf("%d", &x);

    if (x == 0) {
        break;
    }
}
```

---

<div align="center">  
<h2>🔹 continue в while</h2> 
</div>
---
```c
int i = 0;

while (i < 5) {
    i++;

    if (i == 3) {
        continue;
    }

    printf("%d\n", i);
}
```

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```c
#include <stdio.h>

int main() {
    for (int i = 0; i < 10; i++) {

        if (i == 2) {
            continue;
        }

        if (i == 5) {
            break;
        }

        printf("%d\n", i);
    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл условие выхода*

*❌ Бесконечный цикл 💀*

*❌ Слишком много `goto`*

*❌ Путаешь `break` и `return`*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `break` = остановка цикла
    
- `continue` = пропуск шага
    
- `return` = выход из функции
    
- `goto` = прыжок к метке

---

**--------------------------------------------------------**