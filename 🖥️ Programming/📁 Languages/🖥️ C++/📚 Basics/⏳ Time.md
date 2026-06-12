Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Time</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое работа со временем</h2> 
</div>
---
**Работа со временем в C++ используется для:**

- пауз
    
- таймеров
    
- измерения времени
    
- FPS
    
- задержек
    
- часов
    
- многопоточности

---

<div align="center">  
<h2>🔹 Что используется</h2> 
</div>
---
**Современный C++ использует:**

```cpp
#include <chrono>
#include <thread>
```

**📌 Основные библиотеки:**

- `chrono` → время
    
- `thread` → паузы и потоки

---

<div align="center">  
<h2>🔹 std::chrono</h2> 
</div>
---
```cpp
std::chrono
```

📌 Пространство имён для работы со временем.

---

<div align="center">  
<h2>🔹 sleep_for()</h2> 
</div>
---
```cpp
std::this_thread::sleep_for(
    std::chrono::seconds(1)
);
```

**📌 Останавливает программу на:**

- 1 секунду

---

<div align="center">  
<h2>🔹 Пауза в миллисекундах</h2> 
</div>
---
```cpp
std::this_thread::sleep_for(
    std::chrono::milliseconds(500)
);
```

**📌 Пауза:**

- 500 ms

---

<div align="center">  
<h2>🔹 Пауза в микросекундах</h2> 
</div>
---
```cpp
std::this_thread::sleep_for(
    std::chrono::microseconds(100)
);
```

---

<div align="center">  
<h2>🔹 Пауза в наносекундах</h2> 
</div>
---
```cpp
std::this_thread::sleep_for(
    std::chrono::nanoseconds(1)
);
```

📌 Обычно слишком маленькое значение для обычных программ 😄

---

<div align="center">  
<h2>🔹 using namespace literals</h2> 
</div>
---
```cpp
using namespace std::chrono_literals;
```

**После этого можно писать:**

```cpp
std::this_thread::sleep_for(1s);
std::this_thread::sleep_for(500ms);
```

📌 Намного красивее.

---

<div align="center">  
<h2>🔹 Измерение времени</h2> 
</div>
---
```cpp
auto start = std::chrono::high_resolution_clock::now();
```

📌 Получаем текущее время.

---

<div align="center">  
<h2>🔹 Конец измерения</h2> 
</div>
---
```cpp
auto end = std::chrono::high_resolution_clock::now();
```

---

<div align="center">  
<h2>🔹 Разница времени</h2> 
</div>
---
```cpp
auto duration = end - start;
```

---

<div align="center">  
<h2>🔹 duration_cast</h2> 
</div>
---
```cpp
auto ms = std::chrono::duration_cast<
    std::chrono::milliseconds
>(duration);
```

**📌 Переводит время в:**

- миллисекунды

---

<div align="center">  
<h2>🔹 Вывод времени</h2> 
</div>
---
```cpp
std::cout << ms.count() << " ms\n";
```

📌 `count()` возвращает число.

---

<div align="center">  
<h2>🔹 Полный пример таймера</h2> 
</div>
---
```cpp
#include <iostream>
#include <chrono>
#include <thread>

int main() {
    auto start =
        std::chrono::high_resolution_clock::now();

    std::this_thread::sleep_for(
        std::chrono::seconds(2)
    );

    auto end =
        std::chrono::high_resolution_clock::now();

    auto duration = end - start;

    auto ms =
        std::chrono::duration_cast<
            std::chrono::milliseconds
        >(duration);

    std::cout << ms.count() << " ms\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 steady_clock</h2> 
</div>
---
```cpp
std::chrono::steady_clock
```

**📌 Стабильные часы:**

- не зависят от изменения системного времени

**📌 Хорошо подходят для:**

- игр
    
- FPS
    
- таймеров

---

<div align="center">  
<h2>🔹 system_clock</h2> 
</div>
---
```cpp
std::chrono::system_clock
```

📌 Реальное системное время компьютера.

---

<div align="center">  
<h2>🔹 Получить текущее время</h2> 
</div>
---
```cpp
auto now =
    std::chrono::system_clock::now();
```

---

<div align="center">  
<h2>🔹 time_t</h2> 
</div>
---
```cpp
std::time_t current =
    std::chrono::system_clock::to_time_t(now);
```

📌 Старый C-style формат времени.

---

<div align="center">  
<h2>🔹 Вывод текущего времени</h2> 
</div>
---
```cpp
std::cout << std::ctime(&current);
```

---

<div align="center">  
<h2>🔹 FPS таймер (идея)</h2> 
</div>
---
```cpp
while (running) {

}
```

📌 В играх время используется:

- для FPS
    
- delta time
    
- анимаций

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <chrono>
#include <thread>

using namespace std::chrono_literals;

int main() {

    std::cout << "Start\n";

    std::this_thread::sleep_for(2s);

    std::cout << "End\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл `#include <chrono>`*

*❌ Забыл `#include <thread>`*

*❌ Используешь `sleep()` вместо modern C++*

*❌ Путаешь milliseconds и seconds 💀*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `chrono` = современная работа со временем
    
- `sleep_for()` делает паузу
    
- `high_resolution_clock` измеряет время
    
- `steady_clock` лучше для таймеров

---


**----------------------------------------------------------**