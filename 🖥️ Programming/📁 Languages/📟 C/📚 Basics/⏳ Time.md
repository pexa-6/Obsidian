Связано с [[🔎 C Navigation.canvas|🔎 C Navigation]]

<div align="center">  
<h1>Code</h1> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🔹 Что используется</h3> 
</div>
---
```c
#include <time.h>
```

📌 Основная библиотека времени в C

---

<div align="center">  
<h3>🔹 time()</h3> 
</div>
---
```c
time_t now = time(NULL);

printf("%ld\n", now);
```

📌 Возвращает количество секунд с `1 Jan 1970`

👉 UNIX timestamp

---

<div align="center">  
<h3>🔹 Получить текущую дату</h3> 
</div>
---
```c
time_t now = time(NULL);

printf("%s", ctime(&now));
```

📌 `ctime()` превращает время в строку

---

<div align="center">  
<h3>🔹 localtime()</h3> 
</div>
---
```c
time_t now = time(NULL);

struct tm *t = localtime(&now);

printf("%d\n", t->tm_hour);
```

**📌 Позволяет получить:**

- часы
    
- минуты
    
- секунды
    
- день
    
- месяц
    
- год

---

<div align="center">  
<h3>🔹 Основные поля tm</h3> 
</div>
---

| **Поле**  | **Значение** |
| :-------: | :----------: |
| `tm_sec`  |   секунды    |
| `tm_min`  |    минуты    |
| `tm_hour` |     часы     |
| `tm_mday` |     день     |
| `tm_mon`  |    месяц     |
| `tm_year` |     год      |

📌 `tm_year` считается от 1900

---

<div align="center">  
<h3>🔹 clock()</h3> 
</div>
---
```c
clock_t start = clock();

/* code */

clock_t end = clock();

double timeSpent = (double)(end - start) / CLOCKS_PER_SEC;
```

📌 Используется для измерения времени выполнения

---

<div align="center">  
<h3>🔹 Простая задержка</h3> 
</div>
---

<div align="center">  
<h4>Windows</h4> 
</div>

```c
#include <windows.h>

Sleep(1000);
```

📌 `1000` = 1 секунда

===========================

<div align="center">  
<h4>Linux</h4> 
</div>

```c
#include <unistd.h>

sleep(1);
```

📌 Пауза в секундах

---

<div align="center">  
<h3>🔹 nanosleep()</h3> 
</div>
---
```c
#include <time.h>

struct timespec ts;

ts.tv_sec = 1;
ts.tv_nsec = 500000000;

nanosleep(&ts, NULL);
```

📌 Более точная задержка

---

<div align="center">  
<h3>🔹 Мини-пример</h3> 
</div>
---
```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t now = time(NULL);

    printf("Current time: %s", ctime(&now));

    return 0;
}
```

---

<div align="center">  
<h3>🔹 Частые ошибки</h3> 
</div>
---
*❌ Забыл `#include <time.h>`*

*❌ Путаешь миллисекунды и секунды*

*❌ Используешь `Sleep()` на Linux 😄*

*❌ Думаешь что `sleep()` супер точный*

---

<div align="center">  
<h3>💡 Важно понять</h3> 
</div>
---
- `time()` = текущее время
    
- `clock()` = измерение выполнения
    
- `sleep()` = пауза
    
- `tm` = структура даты и времени

---

**--------------------------------------------------------**