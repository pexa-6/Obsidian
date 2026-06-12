Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h2>📘 JavaFX Base — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🧠 Что такое JavaFX</h3> 
</div>
---
JavaFX — это фреймворк для создания **десктопных GUI-приложений** на JVM.

**Используется с:**

- Java
    
- Kotlin

---

<div align="center">  
<h3>⚙️ Установка</h3> 
</div>
---
**Gradle (рекомендуется)**

```kotlin
plugins {
    kotlin("jvm") version "1.9.0"
    id("org.openjfx.javafxplugin") version "0.0.13"
}

javafx {
    version = "21"
    modules("javafx.controls", "javafx.fxml")
}
```

---

<div align="center">  
<h3>🚀 Базовое приложение</h3> 
</div>
---
```kotlin
import javafx.application.Application
import javafx.scene.Scene
import javafx.scene.control.Label
import javafx.stage.Stage

class App : Application() {
    override fun start(stage: Stage) {
        val label = Label("Hello JavaFX")

        val scene = Scene(label, 300.0, 200.0)

        stage.title = "My App"
        stage.scene = scene
        stage.show()
    }
}

fun main() {
    Application.launch(App::class.java)
}
```

---

<div align="center">  
<h3>🧩 Основные компоненты</h3> 
</div>
---
**Stage (окно):**

```kotlin
stage.title = "App"
stage.show()
```

**Scene (сцена):**

```kotlin
val scene = Scene(root, 400.0, 300.0)
```

**Node (элементы UI)**

```kotlin
Label("Text")
Button("Click")
TextField()
```

---

<div align="center">  
<h3>🎨 Layouts (размещение)</h3> 
</div>
---
**VBox (вертикально):**

```kotlin
import javafx.scene.layout.VBox

val layout = VBox()
layout.children.addAll(Label("A"), Button("B"))
```

**HBox (горизонтально)**

```kotlin
HBox(Label("A"), Button("B"))
```

**StackPane:**

```kotlin
StackPane(Label("Center"))
```

---

<div align="center">  
<h3>🎯 Events (события)</h3> 
</div>
---
```kotlin
val button = Button("Click")

button.setOnAction {
    println("Clicked")
}
```

---

<div align="center">  
<h3>🧠 Работа с текстом</h3> 
</div>
---
```kotlin
val input = TextField()

val button = Button("Send")

button.setOnAction {
    println(input.text)
}
```

---

<div align="center">  
<h3>📦 FXML (разделение UI и логики)</h3> 
</div>
---
**layout.fxml:**

```xml
<VBox xmlns:fx="http://javafx.com/fxml">
    <Button text="Click" onAction="#onClick"/>
</VBox>
```

**Controller:**

```kotlin
class Controller {
    fun onClick() {
        println("Clicked")
    }
}
```

---

<div align="center">  
<h3>🔗 Загрузка FXML</h3> 
</div>
---
```kotlin
val loader = FXMLLoader(javaClass.getResource("layout.fxml"))
val root = loader.load<Parent>()
```

---

<div align="center">  
<h3>🎨 CSS стили</h3> 
</div>
---
```css
.button {
    -fx-background-color: red;
}
```

**Подключение:**

```kotlin
scene.stylesheets.add("style.css")
```

---

<div align="center">  
<h3>🧠 Архитектура проекта</h3> 
</div>
---
```text
src/
 ├ ui/
 │   ├ MainView.fxml
 │   └ styles.css
 ├ controllers/
 ├ models/
 └ App.kt
```

---

<div align="center">  
<h3>⚡ Полезные компоненты</h3> 
</div>
---
```text
Button
Label
TextField
TextArea
ListView
TableView
ComboBox
```

---

<div align="center">  
<h3>🧠 Потоки (важно)</h3> 
</div>
---
JavaFX UI работает в **одном потоке**.

```kotlin
Platform.runLater {
    label.text = "Updated"
}
```

---

<div align="center">  
<h3>🔥 Итог</h3> 
</div>
---
**JavaFX:**

```text
Stage → окно
Scene → сцена
Nodes → UI элементы
Layouts → расположение
Events → действия
```

---

**--------------------------------------------------------**