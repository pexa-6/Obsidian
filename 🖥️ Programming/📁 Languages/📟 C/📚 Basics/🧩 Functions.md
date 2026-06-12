Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое функция</h2> 
</div>
---
Функция — это блок кода, который выполняет определённую задачу.

```c
void hello() {
    printf("Hello\n");
}
```

---

<div align="center">  
<h2>🔹 Вызов функции</h2> 
</div>
---
```c
hello();
```

📌 Код внутри функции выполнится

---

<div align="center">  
<h2>🔹 Структура функции</h2> 
</div>
---
```c
return_type function_name(parameters) {

}
```

---

<div align="center">  
<h2>🔹 void</h2> 
</div>
---
```c
void printText() {
    printf("Text\n");
}
```

📌 `void` = функция ничего не возвращает

---

<div align="center">  
<h2>🔹 Возврат значения</h2> 
</div>
---
```c
int sum(int a, int b) {
    return a + b;
}
```

---

<div align="center">  
<h2>🔹 Использование return</h2> 
</div>
---
```c
int result = sum(5, 3);

printf("%d\n", result);
```

---

<div align="center">  
<h2>🔹 Параметры</h2> 
</div>
---
```c
void printNumber(int number) {
    printf("%d\n", number);
}
```

📌 Параметры передают данные в функцию

---

<div align="center">  
<h2>🔹 Несколько параметров</h2> 
</div>
---
```c
int multiply(int a, int b) {
    return a * b;
}
```

---

<div align="center">  
<h2>🔹 Прототип функции</h2> 
</div>
---
```c
int sum(int a, int b);
```

📌 Объявление функции до `main()`

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```c
#include <stdio.h>

int sum(int a, int b);

int main() {
    int result = sum(2, 3);

    printf("%d\n", result);

    return 0;
}

int sum(int a, int b) {
    return a + b;
}
```

---

<div align="center">  
<h2>🔹 Локальные переменные</h2> 
</div>
---
```c
void test() {
    int x = 10;
}
```

📌 Переменная существует только внутри функции

---

<div align="center">  
<h2>🔹 Рекурсия</h2> 
</div>
---
```c
void loop(int x) {
    if (x == 0) {
        return;
    }

    printf("%d\n", x);

    loop(x - 1);
}
```

📌 Функция вызывает саму себя

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```c
#include <stdio.h>

void hello() {
    printf("Hello\n");
}

int main() {
    hello();

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл прототип функции*

*❌ Неправильный тип `return`*

*❌ Забыл `return`*

*❌ Бесконечная рекурсия 💀*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- функция = переиспользуемый код
    
- `return` возвращает значение
    
- `void` = ничего не возвращает
    
- параметры передают данные

---

**--------------------------------------------------------**