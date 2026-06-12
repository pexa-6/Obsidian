Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>All file functions</h1> 
</div>
**--------------------------------------------------------**

---

```Kotlin
import java.io.File

fun main() {
    val folder = File("folder")
    val file = File("folder/sample.txt")
    val copyFile = File("folder/sample_copy.txt")

    // Создать папку, если нет
    if (!folder.exists()) folder.mkdir()

    // Записать текст в файл (перезаписать)
    file.writeText("Привет, мир!\nЭто тестовый файл.")

    // Добавить текст в файл
    file.appendText("\nДобавленная строка.")

    // Прочитать весь текст файла
    val text = file.readText()
    println("Содержимое файла:\n$text")

    // Прочитать файл построчно
    val lines = file.readLines()
    println("\nПострочное чтение:")
    lines.forEach { println(it) }

    // Обработать файл построчно через forEachLine
    println("\nВывод через forEachLine:")
    file.forEachLine { println(it) }

    // Проверить существует ли файл
    if (file.exists()) println("\nФайл существует")

    // Скопировать файл (перезаписать, если есть)
    file.copyTo(copyFile, overwrite = true)

    // Список файлов в папке
    println("\nФайлы в папке:")
    folder.listFiles()?.forEach { println(it.name) }

    // Удалить копию файла
    if (copyFile.exists()) copyFile.delete()
    println("\nКопия удалена")
}
```

---

**--------------------------------------------------------**