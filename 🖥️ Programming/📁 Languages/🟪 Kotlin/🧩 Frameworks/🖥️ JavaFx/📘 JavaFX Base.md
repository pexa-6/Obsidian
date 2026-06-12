Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h2>📘 JavaFX Base — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🧠 Что такое JavaFX</h3> 
</div>
---
**JavaFX** — это фреймворк для создания **десктопных GUI-приложений** на JVM.

**Он заменяет старый Swing и даёт:**

- современный UI
    
- CSS стили
    
- анимации
    
- работу с FXML
    
- биндинги (очень важно дальше)

**Поддержка языков:**

- Java
    
- Kotlin (🔥 идеально)

---

<div align="center">  
<h3>⚙️ Установка</h3> 
</div>
---
**📦 Gradle (рекомендуется):**

```kotlin
plugins {
    kotlin("jvm") version "1.9.0"
    id("org.openjfx.javafxplugin") version "0.0.13"
}

repositories {
    mavenCentral()
}

javafx {
    version = "21"
    modules("javafx.controls", "javafx.fxml")
}
```

**⚠️ Важно:**

JavaFX **не входит в JDK после 11 версии**, поэтому:

*👉 всегда подключай его отдельно*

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
        val label = Label("Hello JavaFX 👋")

        val scene = Scene(label, 300.0, 200.0)

        stage.title = "My First App"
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
<h3>🧩 Основная архитектура JavaFX</h3> 
</div>
---

```text
Stage → окно
Scene → сцена
Node → элементы UI
```

===========================

**🪟 Stage (окно):**

*Главное окно приложения*

```kotlin
stage.title = "App"
stage.show()
```

===========================

**🎭 Scene (сцена):**

**Контейнер для UI**

```kotlin
val scene = Scene(root, 400.0, 300.0)
```

===========================

**🧱 Node (элементы):**

*ВСЁ в JavaFX — это Node*

```kotlin
Label("Text")
Button("Click")
TextField()
```

---

<div align="center">  
<h3>🌳 Дерево компонентов</h3> 
</div>
---
JavaFX использует **иерархию (Scene Graph)**

```text
Stage
 └ Scene
    └ Root (Layout)
       ├ Button
       ├ Label
       └ TextField
```

*👉 Это важно понимать — всё строится как дерево*

---

<div align="center">  
<h3>📏 Размеры и координаты</h3> 
</div>
---

```kotlin
val scene = Scene(root, 800.0, 600.0)
```

**Можно задавать:**

```kotlin
node.layoutX = 50.0
node.layoutY = 100.0
```

Но ❗ **лучше использовать Layout (VBox, HBox)** — об этом позже

---

<div align="center">  
<h3>⚠️ Жизненный цикл приложения</h3> 
</div>
---

```text
main() → launch()
        → init()
        → start() ← ОСНОВА
        → stop()
```

**🔥 Главное место — start():**

```kotlin
override fun start(stage: Stage) {
    // тут создается UI
}
```

---

<div align="center">  
<h3>🧠 Важные правила</h3> 
</div>
---

- UI создаётся в `start()`
    
- всё строится через **Scene Graph**
    
- всё является `Node`
    
- JavaFX = **однопоточный UI** (разберём позже)

---

<div align="center">  
<h3>🔥 Минимальный шаблон</h3> 
</div>
---

```kotlin
class App : Application() {
    override fun start(stage: Stage) {
        stage.scene = Scene(Label("Hello"), 300.0, 200.0)
        stage.show()
    }
}

fun main() = Application.launch(App::class.java)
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
Node → UI элементы
Scene Graph → дерево интерфейса
```

---

**--------------------------------------------------------**