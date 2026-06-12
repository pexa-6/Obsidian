Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Deleting Files</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Deleting Files</h2> 
</div>
---
Deleting Files — это удаление файлов из файловой системы.

**Используется для:**

- очистки временных файлов
    
- удаления логов
    
- файловых менеджеров
    
- деинсталляторов
    
- систем резервного копирования
    
- автоматизации

⚠️ После удаления файл обычно нельзя восстановить стандартными средствами программы.

---

<div align="center">  
<h2>🔹 Что понадобится</h2> 
</div>
---
**Для удаления файлов используется:**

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
<h2>🔹 Удаление файла</h2> 
</div>
---
```cpp
fs::remove("file.txt");
```

📌 Пытается удалить файл.

---

<div align="center">  
<h2>🔹 Возвращаемое значение</h2> 
</div>
---
```cpp
bool result =
    fs::remove("file.txt");
```

**Если файл удалён:**

```text
true
```

**Если файл не найден:**

```text
false
```

---

<div align="center">  
<h2>🔹 Проверка результата</h2> 
</div>
---
```cpp
if (fs::remove("file.txt")) {

    std::cout
        << "File deleted";

}
```

---

<div align="center">  
<h2>🔹 Проверка существования</h2> 
</div>
---
```cpp
if (fs::exists("file.txt")) {

}
```

---

<div align="center">  
<h2>🔹 Безопасное удаление</h2> 
</div>
---
```cpp
if (fs::exists("file.txt")) {

    fs::remove("file.txt");

}
```

---

<div align="center">  
<h2>🔹 Удаление через path</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
fs::path file =
    "file.txt";

fs::remove(file);
```

===========================

---

<div align="center">  
<h2>🔹 Удаление папки</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пустая папка</h3> 
</div>
===========================
```cpp
fs::remove("logs");
```

📌 Работает только для пустых директорий.

===========================

<div align="center">  
<h3>🔹 Если папка не пустая</h3> 
</div>
===========================
```text
Operation failed
```

===========================

---

<div align="center">  
<h2>🔹 Удаление папки со всем содержимым</h2> 
</div>
---

<div align="center">  
<h3>🔹 remove_all()</h3> 
</div>
===========================
```cpp
fs::remove_all("logs");
```

**📌 Удаляет:**

- файлы
    
- подпапки
    
- всю директорию

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
fs::remove_all("backup");
```

⚠️ Очень опасная операция.

===========================

---

<div align="center">  
<h2>🔹 Количество удалённых объектов</h2> 
</div>
---

<div align="center">  
<h3>🔹 remove_all возвращает число</h3> 
</div>
===========================
```cpp
auto count =
    fs::remove_all("backup");
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
std::cout << count;
```

**Результат:**

```text
15
```

📌 Удалено 15 объектов.

===========================

---

<div align="center">  
<h2>🔹 Обработка ошибок</h2> 
</div>
---

<div align="center">  
<h3>🔹 Через try/catch</h3> 
</div>
===========================
```cpp
try {

}
catch (...) {

}
```

===========================

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
try {

    fs::remove("file.txt");

}
catch (const std::exception& e) {

    std::cout
        << e.what();

}
```

===========================

---

<div align="center">  
<h2>🔹 Проверка перед удалением</h2> 
</div>
---

<div align="center">  
<h3>🔹 Хорошая практика</h3> 
</div>
===========================
```cpp
if (fs::exists("file.txt")) {

    fs::remove("file.txt");

}
```

===========================

<div align="center">  
<h3>🔹 Проверка типа объекта</h3> 
</div>
===========================
```cpp
if (fs::is_regular_file("file.txt")) {

}
```

===========================

<div align="center">  
<h3>🔹 Проверка папки</h3> 
</div>
===========================
```cpp
if (fs::is_directory("backup")) {

}
```

===========================

---

<div align="center">  
<h2>🔹 Удаление списка файлов</h2> 
</div>
---

<div align="center">  
<h3>🔹 Пример</h3> 
</div>
===========================
```cpp
for (const auto& entry :
     fs::directory_iterator(".")) {

    if (entry.path().extension()
        == ".log") {

        fs::remove(entry.path());

    }

}
```

📌 Удалит все `.log` файлы.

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

    if (fs::exists("data.txt")) {

        if (fs::remove("data.txt")) {

            std::cout
                << "File deleted\n";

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
*❌ Пытаешься удалить несуществующий файл*

*❌ Нет прав доступа*

*❌ Используешь `remove()` для непустой папки*

*❌ Случайно вызываешь `remove_all()`*

*❌ Не проверяешь путь перед удалением*

---

<div align="center">  
<h2>🔹 remove vs remove_all</h2> 
</div>
---

|  **Функция**   |           **Назначение**           |
| :------------: | :--------------------------------: |
|   `remove()`   | удалить один файл или пустую папку |
| `remove_all()` | удалить всё содержимое рекурсивно  |

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `remove()` удаляет файл или пустую папку
    
- `remove_all()` удаляет всё дерево директорий
    
- `exists()` помогает избежать ошибок
    
- операции удаления желательно защищать проверками
    
- при работе с пользовательскими файлами нужно быть особенно осторожным

---

**----------------------------------------------------------**