Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🔹 Однострочный комментарий</h3> 
</div>
---
```c
// This is comment
```

📌 Всё после `//` игнорируется компилятором

---

<div align="center">  
<h3>🔹 Многострочный комментарий</h3> 
</div>
---
```c
/*
    Multi-line
    comment
*/
```

📌 Используется для больших описаний

---

<div align="center">  
<h3>🔹 Комментарий рядом с кодом</h3> 
</div>
---
```c
int age = 18; // user age
```

---

<div align="center">  
<h3>🔹 Закомментировать код</h3> 
</div>
---
```c
/*
printf("Hello");
printf("World");
*/
```

📌 Полезно для временного отключения кода

---

<div align="center">  
<h3>🔹 TODO комментарии</h3> 
</div>
---
```c
// TODO: add validation
```

📌 Напоминание на будущее

---

<div align="center">  
<h3>🔹 FIXME комментарии</h3> 
</div>
---
```c
// FIXME: crash when input is empty
```

📌 Пометка проблемы или бага

---

<div align="center">  
<h3>🔹 Документирование функций</h3> 
</div>
---
```c
/*
    Prints user data
*/
void printUser() {
    printf("User\n");
}
```

---

<div align="center">  
<h3>🔹 Мини-пример</h3> 
</div>
---
```c
#include <stdio.h>

int main() {
    // User age
    int age = 18;

    /*
        Print result
    */
    printf("%d\n", age);

    return 0;
}
```

---

<div align="center">  
<h3>🔹 Частые ошибки</h3> 
</div>
---
*❌ Слишком много комментариев*

*❌ Комментарии не соответствуют коду*

*❌ Комментируешь очевидные вещи*

*❌ Забываешь закрыть `*/`*

---

<div align="center">  
<h3>💡 Важно понять</h3> 
</div>
---
- комментарии не влияют на программу
    
- они нужны для читаемости кода
    
- хороший код + хорошие комментарии = нормальная поддержка проекта

---

**--------------------------------------------------------**