Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h2>🧩 JavaFX UI Components — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🧠 Что такое UI Components</h3> 
</div>
---
**UI Components (Controls)** — это готовые элементы интерфейса:

- кнопки
    
- поля ввода
    
- списки
    
- таблицы
    
- чекбоксы

*👉 Всё это уже есть в JavaFX, тебе не нужно изобретать велосипед*

---

<div align="center">  
<h3>📦 Основные компоненты</h3> 
</div>
---

```text
Label
Button
TextField
PasswordField
TextArea
CheckBox
RadioButton
ComboBox
ListView
TableView
```

---

<div align="center">  
<h3>🏷️ Label (текст)</h3> 
</div>
---

```kotlin
val label = Label("Hello World")
```

**Изменение текста:**

```kotlin
label.text = "New Text"
```

---

<div align="center">  
<h3>🔘 Button (кнопка)</h3> 
</div>
---

```kotlin
val button = Button("Click me")
```

**Обработка нажатия:**

```kotlin
button.setOnAction {
    println("Clicked!")
}
```

---

<div align="center">  
<h3>⌨️ TextField (ввод текста)</h3> 
</div>
---

```kotlin
val input = TextField()
input.promptText = "Введите текст..."
```

**Получение значения:**

```kotlin
val text = input.text
```

---

<div align="center">  
<h3>🔒 PasswordField</h3> 
</div>
---

```kotlin
val password = PasswordField()
```

*👉 То же самое что TextField, но скрывает ввод*

---

<div align="center">  
<h3>📝 TextArea (многострочный текст)</h3> 
</div>
---

```kotlin
val area = TextArea()
area.text = "Много текста..."
```

---

<div align="center">  
<h3>☑️ CheckBox</h3> 
</div>
---

```kotlin
val checkBox = CheckBox("Согласен")
```

**Проверка:**

```kotlin
if (checkBox.isSelected) {
    println("Checked")
}
```

---

<div align="center">  
<h3>🔘 RadioButton</h3> 
</div>
---

```kotlin
val group = ToggleGroup()

val r1 = RadioButton("Option 1")
val r2 = RadioButton("Option 2")

r1.toggleGroup = group
r2.toggleGroup = group
```

*👉 Только один вариант может быть выбран*

---

<div align="center">  
<h3>📂 ComboBox (выпадающий список)</h3> 
</div>
---

```kotlin
val comboBox = ComboBox<String>()

comboBox.items.addAll("One", "Two", "Three")
```

**Получение значения:**

```kotlin
val selected = comboBox.value
```

---

<div align="center">  
<h3>📜 ListView (список)</h3> 
</div>
---

```kotlin
val listView = ListView<String>()

listView.items.addAll("A", "B", "C")
```

**Выбор элемента:**

```kotlin
val selected = listView.selectionModel.selectedItem
```

---

<div align="center">  
<h3>📊 TableView (таблица)</h3> 
</div>
---
*👉 Уже более серьёзная штука*

```kotlin
data class User(val name: String, val age: Int)
```

```kotlin
val table = TableView<User>()

val nameCol = TableColumn<User, String>("Name")
val ageCol = TableColumn<User, Int>("Age")

table.columns.addAll(nameCol, ageCol)
```

⚠️ Полная настройка будет в разделе **Complex Components**

---

<div align="center">  
<h3>🧩 Компоновка компонентов</h3> 
</div>
---
Компоненты нужно **куда-то класть**

```kotlin
val layout = VBox(10.0)

layout.children.addAll(
    Label("Name"),
    TextField(),
    Button("Send")
)
```

---

<div align="center">  
<h3>⚡ Работа вместе</h3> 
</div>
---

```kotlin
val input = TextField()
val button = Button("Send")

button.setOnAction {
    println(input.text)
}
```

*👉 Классика: ввёл → нажал → получил*

---

<div align="center">  
<h3>🎨 Свойства компонентов</h3> 
</div>
---

```kotlin
button.isDisable = true
button.isVisible = true

label.style = "-fx-text-fill: red;"
```

---

<div align="center">  
<h3>🧠 Полезные советы</h3> 
</div>
---

- почти у всех компонентов есть `.text`
    
- почти у всех есть события (`setOnAction`)
    
- всё можно стилизовать через CSS
    
- компоненты можно комбинировать как хочешь

**👉 JavaFX = LEGO, но для UI**

---

<div align="center">  
<h3>🔥 Итог</h3> 
</div>
---
**Основные компоненты JavaFX:**

```text
Label → текст
Button → кнопка
TextField → ввод
CheckBox → выбор
ComboBox → список
ListView → список
TableView → таблица
```

**Главная идея:**

```text
Берёшь компоненты → кладёшь в Layout → добавляешь логику
```

---

**--------------------------------------------------------**