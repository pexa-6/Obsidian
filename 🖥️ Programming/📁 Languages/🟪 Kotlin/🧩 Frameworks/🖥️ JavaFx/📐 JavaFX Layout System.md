Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h2>📐 JavaFX Layout System — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🧠 Что такое Layout System</h3> 
</div>
---
**Layout** — это контейнер, который управляет расположением элементов.

👉 Ты **НЕ ставишь координаты руками**, а доверяешь это layout’у

**Почему это важно:**

- UI не ломается при изменении размера окна
    
- код становится чище
    
- легче поддерживать

*👉 Layout = авторасстановка элементов*

---

<div align="center">  
<h3>📦 Основные Layout’ы</h3> 
</div>
---

```text
VBox
HBox
BorderPane
StackPane
GridPane
AnchorPane
```

---

<div align="center">  
<h3>📏 VBox (вертикально)</h3> 
</div>
---
Размещает элементы **сверху вниз**

```kotlin
val layout = VBox(10.0)

layout.children.addAll(
    Label("Username"),
    TextField(),
    Button("Login")
)
```

*👉 `10.0` — отступ между элементами*

---

<div align="center">  
<h3>📐 HBox (горизонтально)</h3> 
</div>
---
Размещает элементы **слева направо**

```kotlin
val layout = HBox(10.0)

layout.children.addAll(
    Button("Yes"),
    Button("No")
)
```

---

<div align="center">  
<h3>🧱 StackPane (слои)</h3> 
</div>
---
Элементы накладываются друг на друга

```kotlin
val layout = StackPane(
    Label("Background"),
    Button("Click")
)
```

**👉 Полезно для:**

- оверлеев
    
- центрирования
    
- фон + кнопка

---

<div align="center">  
<h3>🧭 BorderPane (5 зон)</h3> 
</div>
---

```text
Top
Left  Center  Right
Bottom
```

```kotlin
val layout = BorderPane()

layout.top = Label("Header")
layout.center = Button("Main")
layout.bottom = Label("Footer")
```

👉 Часто используется как **основа всего приложения**

---

<div align="center">  
<h3>🔲 GridPane (сетка)</h3> 
</div>
---
Как таблица (строки + колонки)

```kotlin
val grid = GridPane()

grid.add(Label("Name"), 0, 0)
grid.add(TextField(), 1, 0)

grid.add(Label("Password"), 0, 1)
grid.add(PasswordField(), 1, 1)
```

*👉 `(column, row)`*

---

<div align="center">  
<h3>📌 AnchorPane (якоря)</h3> 
</div>
---
Привязывает элементы к краям

```kotlin
val pane = AnchorPane()

val button = Button("Click")

AnchorPane.setTopAnchor(button, 10.0)
AnchorPane.setRightAnchor(button, 10.0)

pane.children.add(button)
```

*👉 Полезно для фиксированных позиций*

---

<div align="center">  
<h3>📏 Отступы (Padding)</h3> 
</div>
---

```kotlin
layout.padding = Insets(10.0)
```

*👉 Внутренний отступ*

---

<div align="center">  
<h3>📐 Выравнивание (Alignment)</h3> 
</div>
---

```kotlin
layout.alignment = Pos.CENTER
```

---

<div align="center">  
<h3>📦 Margin (внешний отступ)</h3> 
</div>
---

```kotlin
VBox.setMargin(button, Insets(10.0))
```

---

<div align="center">  
<h3>🔄 Resize поведение</h3> 
</div>
---
JavaFX автоматически растягивает элементы

```kotlin
button.maxWidth = Double.MAX_VALUE
```

*👉 Кнопка растянется на всю ширину*

---

<div align="center">  
<h3>🧩 Комбинирование Layout’ов</h3> 
</div>
---
👉 Самое важное правило: **Layout внутри Layout**

```kotlin
val root = VBox()

val topBar = HBox(Button("Menu"), Button("Settings"))
val content = StackPane(Label("Content"))

root.children.addAll(topBar, content)
```

---

<div align="center">  
<h3>⚠️ Частые ошибки</h3> 
</div>
---
❌ Использование `layoutX / layoutY`  
✔ Используй Layout’ы

❌ Один Layout на всё  
✔ Комбинируй

❌ Игнорирование отступов  
✔ Используй `padding` и `spacing`

---

<div align="center">  
<h3>🧠 Полезные советы</h3> 
</div>
---

- `VBox` → формы
    
- `HBox` → кнопки
    
- `BorderPane` → основа приложения
    
- `GridPane` → формы/таблицы
    
- `StackPane` → центрирование    

*👉 80% UI делается через VBox + HBox + BorderPane*

---

<div align="center">  
<h3>🔥 Итог</h3> 
</div>
---
**Layout — это:**

```text
Контейнер → управляет расположением элементов
```

**Главная идея:**

```text
НЕ позиционируешь вручную → используешь Layout
```

**Золотое правило:**

```text
Layout внутри Layout → нормальный UI
```

---

**--------------------------------------------------------**