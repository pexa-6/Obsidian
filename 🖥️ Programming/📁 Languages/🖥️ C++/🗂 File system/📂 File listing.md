Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 File Listing</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое File Listing</h2> 
</div>
---
File Listing — это получение списка файлов и папок из директории.

**Используется для:**

- файловых менеджеров
    
- лаунчеров
    
- резервного копирования
    
- поиска файлов
    
- логгеров
    
- систем обновления

📌 В современном C++ для этого используется библиотека `<filesystem>`.

---

<div align="center">  
<h2>🔹 Что понадобится</h2> 
</div>
---
```cpp
#include <filesystem>
#include <iostream>
```

---

<div align="center">  
<h2>🔹 Пространство имён</h2> 
</div>
---
```cpp
namespace fs = std::filesystem;
```

📌 Позволяет писать `fs::` вместо `std::filesystem::`.

---

<div align="center">  
<h2>🔹 Список содержимого папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 Текущая директория</h3> 
</div>
===========================
```cpp
for (const auto& entry :
     fs::directory_iterator(".")) {

    std::cout
        << entry.path()
        << "\n";

}
```

📌 `"."` означает текущую папку.

===========================

<div align="center">  
<h3>🔹 Пример вывода</h3> 
</div>
===========================
```text
main.cpp
config.json
logs
images
```

===========================

---

<div align="center">  
<h2>🔹 Только файлы</h2> 
</div>
---

<div align="center">  
<h3>🔹 Проверка типа</h3> 
</div>
===========================
```cpp
fs::is_regular_file(entry)
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
for (const auto& entry :
     fs::directory_iterator(".")) {

    if (fs::is_regular_file(entry)) {

        std::cout
            << entry.path()
            << "\n";

    }

}
```

📌 Папки будут пропущены.

===========================

---

<div align="center">  
<h2>🔹 Только папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 Проверка директории</h3> 
</div>
===========================
```cpp
fs::is_directory(entry)
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
for (const auto& entry :
     fs::directory_iterator(".")) {

    if (fs::is_directory(entry)) {

        std::cout
            << entry.path()
            << "\n";

    }

}
```

===========================

---

<div align="center">  
<h2>🔹 Рекурсивный обход</h2> 
</div>
---

<div align="center">  
<h3>🔹 recursive_directory_iterator</h3> 
</div>
===========================
```cpp
fs::recursive_directory_iterator
```

📌 Проходит по всем подпапкам.

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
for (const auto& entry :
     fs::recursive_directory_iterator(".")) {

    std::cout
        << entry.path()
        << "\n";

}
```

===========================

<div align="center">  
<h3>🔹 Пример вывода</h3> 
</div>
===========================
```text
main.cpp
logs/log.txt
images/icon.png
config/settings.json
```

===========================

---

<div align="center">  
<h2>🔹 Имя файла</h2> 
</div>
---

<div align="center">  
<h3>🔹 filename()</h3> 
</div>
===========================
```cpp
entry.path().filename()
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
for (const auto& entry :
     fs::directory_iterator(".")) {

    std::cout
        << entry.path().filename()
        << "\n";

}
```

📌 Выводится только имя объекта.

===========================

---

<div align="center">  
<h2>🔹 Полный путь</h2> 
</div>
---

<div align="center">  
<h3>🔹 path()</h3> 
</div>
===========================
```cpp
entry.path()
```

**Пример:**

```text
C:/Projects/Test/main.cpp
```

===========================

---

<div align="center">  
<h2>🔹 Расширение файла</h2> 
</div>
---

<div align="center">  
<h3>🔹 extension()</h3> 
</div>
===========================
```cpp
entry.path().extension()
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
std::cout
    << entry.path().extension();
```

**Результат:**

```text
.txt
```

===========================

---

<div align="center">  
<h2>🔹 Фильтр по расширению</h2> 
</div>
---

<div align="center">  
<h3>🔹 Только TXT</h3> 
</div>
===========================
```cpp
for (const auto& entry :
     fs::directory_iterator(".")) {

    if (entry.path().extension()
        == ".txt") {

        std::cout
            << entry.path()
            << "\n";

    }

}
```

===========================

<div align="center">  
<h3>🔹 Только изображения</h3> 
</div>
===========================
```cpp
if (entry.path().extension()
    == ".png")
{
}
```

===========================

---

<div align="center">  
<h2>🔹 Размер файла</h2> 
</div>
---

<div align="center">  
<h3>🔹 file_size()</h3> 
</div>
===========================
```cpp
fs::file_size(entry)
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
std::cout
    << fs::file_size(entry)
    << " bytes\n";
```

📌 Размер возвращается в байтах.

===========================

---

<div align="center">  
<h2>🔹 Проверка существования папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 exists()</h3> 
</div>
===========================
```cpp
if (fs::exists("data")) {

}
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
if (!fs::exists("data")) {

    std::cout
        << "Folder not found\n";

}
```

===========================

---

<div align="center">  
<h2>🔹 Подсчёт файлов</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
int count = 0;

for (const auto& entry :
     fs::directory_iterator(".")) {

    if (fs::is_regular_file(entry)) {

        count++;

    }

}
```

===========================

<div align="center">  
<h3>🔹 Вывод результата</h3> 
</div>
===========================
```cpp
std::cout
    << count;
```

===========================

---

<div align="center">  
<h2>🔹 Мини-поиск файлов</h2> 
</div>
---

<div align="center">  
<h3>🔹 Найти все TXT</h3> 
</div>
===========================
```cpp
for (const auto& entry :
     fs::recursive_directory_iterator(".")) {

    if (entry.path().extension()
        == ".txt") {

        std::cout
            << entry.path()
            << "\n";

    }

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
#include <filesystem>

namespace fs = std::filesystem;

int main() {

    for (const auto& entry :
         fs::directory_iterator(".")) {

        if (fs::is_regular_file(entry)) {

            std::cout
                << entry.path().filename()
                << "\n";

        }

    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Забыл подключить `<filesystem>`*

*❌ Используешь стандарт ниже C++17*

*❌ Нет прав доступа к папке*

*❌ Путаешь файл и директорию*

*❌ Используешь `recursive_directory_iterator` на очень больших каталогах*

---

<div align="center">  
<h2>🔹 directory_iterator vs recursive_directory_iterator</h2> 
</div>
---

|          **Итератор**          |        **Что делает**        |
| :----------------------------: | :--------------------------: |
|      `directory_iterator`      |     только текущая папка     |
| `recursive_directory_iterator` | текущая папка и все подпапки |

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `<filesystem>` — современный инструмент работы с файлами
    
- `directory_iterator` перечисляет содержимое папки
    
- `recursive_directory_iterator` проходит всё дерево каталогов
    
- можно фильтровать файлы по расширению, размеру и типу
    
- большинство файловых менеджеров строятся на этих механизмах

---

**----------------------------------------------------------**