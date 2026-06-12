Связано с [[🔎 C++ Navigation.canvas|🔎 C++ Navigation]]

<div align="center">  
<h1>📘 Copying Files</h1> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h2>🔹 Что такое Copying Files</h2> 
</div>
---
Copying Files — это копирование файла из одного места в другое.

**Используется для:**

- резервных копий
    
- установщиков
    
- файловых менеджеров
    
- лаунчеров
    
- программ обновления
    
- автоматизации

---

<div align="center">  
<h2>🔹 Что понадобится</h2> 
</div>
---
**Для современного C++ используется:**

```cpp
#include <filesystem>
```

---

<div align="center">  
<h2>🔹 Простое копирование</h2> 
</div>
---
```cpp
std::filesystem::copy_file(
    "source.txt",
    "backup.txt"
);
```

📌 Создаст копию файла.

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

    fs::copy_file(
        "source.txt",
        "backup.txt"
    );

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Проверка существования файла</h2> 
</div>
---
```cpp
if (fs::exists("source.txt")) {

}
```

📌 Хорошая практика перед копированием.

---

<div align="center">  
<h2>🔹 Безопасное копирование</h2> 
</div>
---
```cpp
if (fs::exists("source.txt")) {

    fs::copy_file(
        "source.txt",
        "backup.txt"
    );

}
```

---

<div align="center">  
<h2>🔹 Перезапись файла</h2> 
</div>
---
**По умолчанию:**

```cpp
fs::copy_file(
    "source.txt",
    "backup.txt"
);
```

📌 Если файл уже существует —  
может возникнуть ошибка.

---

<div align="center">  
<h2>🔹 copy_options</h2> 
</div>
---
```cpp
fs::copy_options
```

Позволяет управлять копированием.

---

<div align="center">  
<h2>🔹 overwrite_existing</h2> 
</div>
---
```cpp
fs::copy_file(
    "source.txt",
    "backup.txt",
    fs::copy_options::overwrite_existing
);
```

📌 Перезапишет файл.

---

<div align="center">  
<h2>🔹 skip_existing</h2> 
</div>
---
```cpp
fs::copy_file(
    "source.txt",
    "backup.txt",
    fs::copy_options::skip_existing
);
```

📌 Если файл существует —  
копирование пропустится.

---

<div align="center">  
<h2>🔹 update_existing</h2> 
</div>
---
```cpp
fs::copy_file(
    "source.txt",
    "backup.txt",
    fs::copy_options::update_existing
);
```

📌 Копирование только если исходный файл новее.

---

<div align="center">  
<h2>🔹 Копирование в другую папку</h2> 
</div>
---
```cpp
fs::copy_file(
    "source.txt",
    "backup/source.txt"
);
```

---

<div align="center">  
<h2>🔹 Копирование через path</h2> 
</div>
---
```cpp
fs::path source = "source.txt";
fs::path target = "backup.txt";

fs::copy_file(source, target);
```

---

<div align="center">  
<h2>🔹 Обработка ошибок</h2> 
</div>
---
```cpp
try {

}
catch (...) {

}
```

📌 Полезно при работе с файлами.

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
try {

    fs::copy_file(
        "source.txt",
        "backup.txt"
    );

}
catch (const std::exception& e) {

    std::cout << e.what();

}
```

---

<div align="center">  
<h2>🔹 Копирование всей папки</h2> 
</div>
---
```cpp
fs::copy(
    "data",
    "backup"
);
```

📌 Копирует содержимое.

---

<div align="center">  
<h2>🔹 Рекурсивное копирование</h2> 
</div>
---
```cpp
fs::copy(
    "data",
    "backup",
    fs::copy_options::recursive
);
```

📌 Копируются все подпапки.

---

<div align="center">  
<h2>🔹 Старый способ (fstream)</h2> 
</div>
---
**До появления `<filesystem>` использовали:**

```cpp
#include <fstream>
```

---

<div align="center">  
<h2>🔹 Пример</h2> 
</div>
---
```cpp
std::ifstream src("source.txt",
                  std::ios::binary);

std::ofstream dst("backup.txt",
                  std::ios::binary);

dst << src.rdbuf();
```

📌 Работает, но менее удобно.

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

    try {

        fs::copy_file(
            "source.txt",
            "backup.txt",
            fs::copy_options::
                overwrite_existing
        );

        std::cout
            << "File copied\n";

    }
    catch (const std::exception& e) {

        std::cout
            << "Error: "
            << e.what();

    }

    return 0;
}
```

---

<div align="center">  
<h2>🔹 Частые ошибки</h2> 
</div>
---
*❌ Файл не существует*

*❌ Нет прав доступа*

*❌ Забыл C++17*

*❌ Пытаешься копировать папку через `copy_file()`*

*❌ Не обработал исключения*

---

<div align="center">  
<h2>💡 Важно понять</h2> 
</div>
---
- `copy_file()` копирует один файл
    
- `copy()` может копировать папки
    
- `overwrite_existing` позволяет перезаписывать файлы
    
- `<filesystem>` — современный способ работы с файлами
    
- для большинства задач лучше использовать именно его

---

**----------------------------------------------------------**