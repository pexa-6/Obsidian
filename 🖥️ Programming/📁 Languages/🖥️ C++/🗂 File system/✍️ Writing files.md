Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Writing Files</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Writing Files</h2> 
</div>
---
Writing Files — это запись данных в файл.

**Используется для:**

- сохранения настроек
    
- логов
    
- игровых сохранений
    
- отчётов
    
- конфигурационных файлов
    
- экспорта данных

📌 Практически любая серьёзная программа записывает данные в файлы.

---

<div align="center">  
<h2>🔹 Что понадобится</h2> 
</div>
---
**Для записи файлов используется:**

```cpp
#include <fstream>
```

---

<div align="center">  
<h2>🔹 Основной класс</h2> 
</div>
---
```cpp
std::ofstream
```

📌 `ofstream` = Output File Stream.

Используется для записи данных в файл.

---

<div align="center">  
<h2>🔹 Создание файла</h2> 
</div>
---
```cpp
std::ofstream file("data.txt");
```

📌 Если файла нет — он будет создан.

📌 Если файл существует — содержимое будет очищено.

---

<div align="center">  
<h2>🔹 Проверка открытия</h2> 
</div>
---
```cpp
if (file) {

}
```

---

<div align="center">  
<h2>🔹 Альтернативный вариант</h2> 
</div>
---
```cpp
if (file.is_open()) {

}
```

---

<div align="center">  
<h2>🔹 Запись текста</h2> 
</div>
---

<div align="center">  
<h3>🔹 Простая запись</h3> 
</div>
===========================
```cpp
file << "Hello World";
```

===========================

<div align="center">  
<h3>🔹 Несколько строк</h3> 
</div>
===========================
```cpp
file << "Line 1\n";
file << "Line 2\n";
file << "Line 3\n";
```

===========================

<div align="center">  
<h3>🔹 Результат</h3> 
</div>
===========================
```text
Line 1
Line 2
Line 3
```

===========================

---

<div align="center">  
<h2>🔹 Запись переменных</h2> 
</div>
---

<div align="center">  
<h3>🔹 Числа</h3> 
</div>
===========================
```cpp
int age = 18;

file << age;
```

===========================

<div align="center">  
<h3>🔹 Строки</h3> 
</div>
===========================
```cpp
std::string name = "Alex";

file << name;
```

===========================

<div align="center">  
<h3>🔹 Комбинирование</h3> 
</div>
===========================
```cpp
file
    << "Name: "
    << name
    << "\n";
```

===========================

---

<div align="center">  
<h2>🔹 Добавление данных в файл</h2> 
</div>
---

<div align="center">  
<h3>🔹 По умолчанию</h3> 
</div>
===========================
```cpp
std::ofstream file("log.txt");
```

📌 Старое содержимое удаляется.

===========================

<div align="center">  
<h3>🔹 Режим append</h3> 
</div>
===========================
```cpp
std::ofstream file(
    "log.txt",
    std::ios::app
);
```


📌 Новые данные будут добавляться в конец файла.

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
file << "New log entry\n";
```

===========================

---

<div align="center">  
<h2>🔹 Запись нескольких строк</h2> 
</div>
---

<div align="center">  
<h3>🔹 Через цикл</h3> 
</div>
===========================
```cpp
for (int i = 1; i <= 5; i++) {

    file
        << "Value: "
        << i
        << "\n";

}
```

===========================

<div align="center">  
<h3>🔹 Результат</h3> 
</div>
===========================
```text
Value: 1
Value: 2
Value: 3
Value: 4
Value: 5
```

===========================

---

<div align="center">  
<h2>🔹 Закрытие файла</h2> 
</div>
---

<div align="center">  
<h3>🔹 close()</h3> 
</div>
===========================
```cpp
file.close();
```

📌 Обычно не требуется.

Файл закроется автоматически.

===========================

---

<div align="center">  
<h2>🔹 Flush</h2> 
</div>
---

<div align="center">  
<h3>🔹 Немедленная запись</h3> 
</div>
===========================
```cpp
file.flush();
```

📌 Сбрасывает буфер на диск.

===========================

<div align="center">  
<h3>🔹 Использование</h3> 
</div>
===========================
```cpp
file << "Important data";

file.flush();
```

===========================

---

<div align="center">  
<h2>🔹 Запись бинарных данных</h2> 
</div>
---

<div align="center">  
<h3>🔹 Открытие файла</h3> 
</div>
===========================
```cpp
std::ofstream file(
    "data.bin",
    std::ios::binary
);
```

===========================

<div align="center">  
<h3>🔹 Запись числа</h3> 
</div>
===========================
```cpp
int value = 100;

file.write(
    reinterpret_cast<char*>(&value),
    sizeof(value)
);
```

**📌 Используется для:**

- игровых сохранений
    
- изображений
    
- архивов
    
- собственных форматов файлов

===========================

---

<div align="center">  
<h2>🔹 Перезапись файла</h2> 
</div>
---

<div align="center">  
<h3>🔹 Каждый запуск</h3> 
</div>
===========================
```cpp
std::ofstream file("data.txt");
```

📌 Полностью очищает старый файл.

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
**Файл:**

```text
Old data
```

**После записи:**

```cpp
file << "New data";
```

**Получим:**

```text
New data
```

===========================

---

<div align="center">  
<h2>🔹 Обработка ошибок</h2> 
</div>
---

<div align="center">  
<h3>🔹 Проверка открытия</h3> 
</div>
===========================
```cpp
if (!file) {

    std::cout
        << "Cannot open file";

}
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
std::ofstream file("data.txt");

if (!file) {

    std::cout
        << "Error\n";

    return 1;
}
```

===========================

---

<div align="center">  
<h2>🔹 Полный пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <fstream>

int main() {

    std::ofstream file(
        "data.txt"
    );

    if (!file) {

        std::cout
            << "Cannot open file\n";

        return 1;
    }

    file << "Hello World\n";
    file << "Writing files in C++\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Лог-файл</h2> 
</div>
---
```cpp
#include <fstream>

int main() {

    std::ofstream log(
        "app.log",
        std::ios::app
    );

    log
        << "Application started\n";

    return 0;
}
```

📌 Очень популярный сценарий.

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл проверить открытие файла*

*❌ Используешь обычный режим вместо `std::ios::app`*

*❌ Неверный путь к файлу*

*❌ Путаешь текстовый и бинарный режим*

*❌ Думаешь, что файл сохранится без закрытия программы после аварийного завершения*

---

<div align="center">  
<h2>🔹 Основные режимы открытия</h2> 
</div>
---

| **Режим**          | **Назначение**              |
| ------------------ | --------------------------- |
| `std::ios::out`    | запись                      |
| `std::ios::app`    | добавление в конец          |
| `std::ios::binary` | бинарный режим              |
| `std::ios::trunc`  | очистить файл перед записью |

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `std::ofstream` используется для записи файлов
    
- оператор `<<` работает почти так же, как `std::cout`
    
- режим `app` добавляет данные в конец файла
    
- режим `binary` используется для двоичных данных
    
- всегда проверяй успешность открытия файла

---

**----------------------------------------------------------**