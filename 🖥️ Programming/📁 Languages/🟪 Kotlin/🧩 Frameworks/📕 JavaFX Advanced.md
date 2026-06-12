Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h2>📕 JavaFX Advanced — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🧠 Архитектура (MVC / MVVM)</h3> 
</div> 
---
**MVC:**

```text
Model → данные
View → UI (FXML)
Controller → логика
```

**MVVM (лучше для JavaFX):**

```text
Model
View
ViewModel (binding + логика)
```

*MVVM лучше, потому что есть **binding** (связка данных и UI).*

---

<div align="center">  
<h3>🔗 Property & Binding (ключевая тема)</h3> 
</div>  
---
**JavaFX использует специальные типы:**

```kotlin
import javafx.beans.property.SimpleStringProperty

val name = SimpleStringProperty("Alex")
```

**Binding:**

```kotlin
label.textProperty().bind(name)
```

меняешь `name` → UI обновляется автоматически

**Двусторонний binding:**

```kotlin
textField.textProperty().bindBidirectional(name)
```

---

<div align="center">  
<h3>📊 TableView (очень важно)</h3> 
</div>   
---
**Пример:**

```kotlin
val table = TableView<User>()

val column = TableColumn<User, String>("Name")
column.setCellValueFactory { it.value.nameProperty }

table.columns.add(column)
```

**Модель:**

```kotlin
class User(name: String) {
    val nameProperty = SimpleStringProperty(name)
}
```

---

<div align="center">  
<h3>⚡ ObservableList</h3> 
</div>    
---
```kotlin
import javafx.collections.FXCollections

val list = FXCollections.observableArrayList<User>()
table.items = list
```

*автоматически обновляет UI*

---

<div align="center">  
<h3>🎬 Анимации</h3> 
</div>    
---
```kotlin
import javafx.animation.TranslateTransition
import javafx.util.Duration

val animation = TranslateTransition(Duration.seconds(1.0), button)
animation.toX = 100.0
animation.play()
```

---

<div align="center">  
<h3>🧵 Многопоточность</h3> 
</div>    
---
*UI поток один → нельзя блокировать*

**Пример:**

```kotlin
Thread {
    Thread.sleep(2000)

    Platform.runLater {
        label.text = "Done"
    }
}.start()
```

**Task (лучше):**

```kotlin
val task = object : Task<Void>() {
    override fun call(): Void? {
        // работа
        return null
    }
}

Thread(task).start()
```

---

<div align="center">  
<h3>🧠 Dependency Injection</h3> 
</div>    
---
**Можно использовать:**

```text
Spring
Koin
```

*Для больших приложений*

---

<div align="center">  
<h3>🎯 Работа с формами</h3> 
</div>    
---
```kotlin
button.setOnAction {
    val text = input.text

    if (text.isEmpty()) {
        println("Error")
    }
}
```

---

<div align="center">  
<h3>🔐 Валидация</h3> 
</div>    
---
```kotlin
if (!email.contains("@")) {
    println("Invalid email")
}
```

---

<div align="center">  
<h3>📁 Большая архитектура</h3> 
</div>    
---
```text
src/
 ├ app/
 ├ ui/
 ├ viewmodels/
 ├ models/
 ├ services/
 └ utils/
```

---

<div align="center">  
<h3>⚡ Работа с файлами</h3> 
</div>    
---
```kotlin
import java.io.File

val file = File("data.txt")
file.writeText("Hello")
```

---

<div align="center">  
<h3>🎨 Продвинутый CSS</h3> 
</div>    
---
```css
.button {
    -fx-background-radius: 10;
    -fx-font-size: 16px;
}
```

---

<div align="center">  
<h3>🧠 Навигация между окнами</h3> 
</div>    
---
```kotlin
val newStage = Stage()
newStage.scene = Scene(Label("New Window"), 200.0, 100.0)
newStage.show()
```

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>    
---
**Теперь ты знаешь:**

```text
Binding
TableView
ObservableList
Threads
Animations
Architecture
```

---

**--------------------------------------------------------**