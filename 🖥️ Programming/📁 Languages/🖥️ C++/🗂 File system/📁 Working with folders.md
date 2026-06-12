Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Working with Folders</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Working with Folders</h2> 
</div>
---
Working with Folders — это работа с директориями (папками) в файловой системе.

**Используется для:**

- создания папок
    
- удаления папок
    
- проверки существования директорий
    
- организации данных
    
- файловых менеджеров
    
- систем резервного копирования

📌 В современном C++ для этого используется библиотека `<filesystem>`.

---

<div align="center">  
<h2>🔹 Что понадобится</h2> 
</div>
---
```cpp
#include <filesystem>
```

---

<div align="center">  
<h2>🔹 Пространство имён</h2> 
</div>
---
```cpp
namespace fs = std::filesystem;
```

---

<div align="center">  
<h2>🔹 Создание папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 create_directory()</h3> 
</div>
===========================
```cpp
fs::create_directory("logs");
```

**📌 Создаст папку:**

```text
logs/
```

===========================

<div align="center">  
<h3>🔹 Проверка результата</h3> 
</div>
===========================
```cpp
if (fs::create_directory("logs")) {

    std::cout
        << "Folder created";

}
```

===========================

<div align="center">  
<h3>🔹 Если папка уже существует</h3> 
</div>
===========================
```text
false
```

📌 Ошибки не будет.

===========================

---

<div align="center">  
<h2>🔹 Создание нескольких папок</h2> 
</div>
---

<div align="center">  
<h3>🔹 create_directories()</h3> 
</div>
===========================
```cpp
fs::create_directories(
    "data/config/logs"
);
```

**📌 Создаст сразу всё дерево:**

```text
data/
└── config/
    └── logs/
```

===========================

---

<div align="center">  
<h2>🔹 Проверка существования</h2> 
</div>
---

<div align="center">  
<h3>🔹 exists()</h3> 
</div>
===========================
```cpp
fs::exists("logs");
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
if (fs::exists("logs")) {

    std::cout
        << "Folder exists";

}
```

===========================

---

<div align="center">  
<h2>🔹 Проверка типа объекта</h2> 
</div>
---

<div align="center">  
<h3>🔹 Это папка?</h3> 
</div>
===========================
```cpp
fs::is_directory("logs");
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
if (fs::is_directory("logs")) {

}
```

===========================

<div align="center">  
<h3>🔹 Это файл?</h3> 
</div>
===========================
```cpp
fs::is_regular_file("logs");
```

📌 Вернёт `false`.

===========================

---

<div align="center">  
<h2>🔹 Получение текущей папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 current_path()</h3> 
</div>
===========================
```cpp
fs::current_path()
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
std::cout
    << fs::current_path();
```

**Результат:**

```text
C:/Projects/MyApp
```

===========================

---

<div align="center">  
<h2>🔹 Изменение текущей папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 current_path(path)</h3> 
</div>
===========================
```cpp
fs::current_path("logs");
```

📌 После этого рабочая директория изменится.

===========================

---

<div align="center">  
<h2>🔹 Удаление папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 remove()</h3> 
</div>
===========================
```cpp
fs::remove("logs");
```

📌 Работает только для пустых папок.

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
if (fs::remove("logs")) {

    std::cout
        << "Folder removed";

}
```

===========================

---

<div align="center">  
<h2>🔹 Удаление дерева директорий</h2> 
</div>
---

<div align="center">  
<h3>🔹 remove_all()</h3> 
</div>
===========================
```cpp
fs::remove_all("logs");
```

**📌 Удалит:**

- папку
    
- файлы
    
- подпапки

⚠️ Очень мощная и опасная операция.

===========================

<div align="center">  
<h3>🔹 Количество удалённых объектов</h3> 
</div>
===========================
```cpp
auto count =
    fs::remove_all("logs");
```

===========================

<div align="center">  
<h3>🔹 Вывод</h3> 
</div>
===========================
```cpp
std::cout << count;
```

**Результат:**

```text
12
```

📌 Удалено 12 объектов.

===========================

---

<div align="center">  
<h2>🔹 Переименование папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 rename()</h3> 
</div>
===========================
```cpp
fs::rename(
    "logs",
    "backup_logs"
);
```

📌 Папка получит новое имя.

===========================

---

<div align="center">  
<h2>🔹 Перемещение папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
fs::rename(
    "logs",
    "backup/logs"
);
```

📌 Папка будет перемещена.

===========================

---

<div align="center">  
<h2>🔹 Копирование папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 copy()</h3> 
</div>
===========================
```cpp
fs::copy(
    "logs",
    "backup"
);
```

===========================

<div align="center">  
<h3>🔹 Рекурсивное копирование</h3> 
</div>
===========================
```cpp
fs::copy(
    "logs",
    "backup",
    fs::copy_options::recursive
);
```

📌 Копируются все подпапки и файлы.

===========================

---

<div align="center">  
<h2>🔹 Подсчёт объектов</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
int count = 0;

for (const auto& entry :
     fs::directory_iterator("logs")) {

    count++;

}
```

===========================

<div align="center">  
<h3>🔹 Вывод</h3> 
</div>
===========================
```cpp
std::cout << count;
```

===========================

---

<div align="center">  
<h2>🔹 Получение имени папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 filename()</h3> 
</div>
===========================
```cpp
fs::path path =
    "data/logs";

std::cout
    << path.filename();
```

**Результат:**

```text
logs
```

===========================

---

<div align="center">  
<h2>🔹 Получение родительской папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 parent_path()</h3> 
</div>
===========================
```cpp
path.parent_path();
```

**Результат:**

```text
data
```

===========================

---

<div align="center">  
<h2>🔹 Мини-пример</h2> 
</div>
---
```cpp
#include <iostream>
#include <filesystem>

namespace fs = std::filesystem;

int main() {

    if (!fs::exists("logs")) {

        fs::create_directory("logs");

    }

    std::cout
        << "Folder ready\n";

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл C++17*

*❌ Используешь `remove()` для непустой папки*

*❌ Путаешь файл и директорию*

*❌ Нет прав доступа*

*❌ Случайно вызываешь `remove_all()`*

*❌ Работаешь с несуществующим путём*

---

<div align="center">  
<h2>🔹 Самые полезные функции</h2> 
</div>
---

|      **Функция**       |       **Назначение**        |
| :--------------------: | :-------------------------: |
|  `create_directory()`  |        создать папку        |
| `create_directories()` |    создать дерево папок     |
|       `exists()`       |   проверить существование   |
|    `is_directory()`    |       проверить папку       |
|    `current_path()`    |        получить путь        |
|       `rename()`       | переименовать / переместить |
|        `copy()`        |      копировать папку       |
|       `remove()`       |    удалить пустую папку     |
|     `remove_all()`     |     удалить всё дерево      |

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- папки в C++ управляются через `<filesystem>`
    
- `create_directory()` создаёт одну папку
    
- `create_directories()` создаёт целое дерево
    
- `remove_all()` удаляет всё содержимое рекурсивно
    
- `fs::path` помогает удобно работать с путями

---

**----------------------------------------------------------**