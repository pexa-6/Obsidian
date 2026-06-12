Связано с [[🔎 CSS Navigation.canvas|🔎 CSS Navigation]]

<div align="center">  
<h2>📘 CSS Base — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>⚙️ CSS Base</h3> 
</div>
---
CSS (**Cascading Style Sheets**) — отвечает за:

```text
цвет
размер
позиционирование
анимации
адаптивность
```

---

<div align="center">  
<h3>🔗 Подключение CSS</h3> 
</div>
---

**1️⃣ Внешний файл (лучший способ):**

```html
<link rel="stylesheet" href="style.css">
```

**2️⃣ Внутри HTML:**

```html
<style>
    p {
        color: red;
    }
</style>
```

**3️⃣ Inline (плохо):**

```html
<p style="color: red;">Hello</p>
```

---

<div align="center">  
<h3>🧩 Синтаксис CSS</h3> 
</div>
---
```css
selector {
    property: value;
}
```

**Пример:**

```css
p {
    color: red;
    font-size: 20px;
}
```

---

<div align="center">  
<h3>🎯 Селекторы</h3> 
</div>
---
**Основные:**

```css
p {}          /* по тегу */
.class {}     /* по классу */
#id {}        /* по id */
```

**Пример:**

```css
.text {
    color: blue;
}

#main {
    font-size: 24px;
}
```

**Комбинированные:**

```css
div p {}        /* все p внутри div */
div > p {}      /* только прямые потомки */
.class1.class2 {} /* оба класса */
```

---

<div align="center">  
<h3>🎨 Цвета и текст</h3> 
</div>
---
```css
p {
    color: red;
    font-size: 18px;
    font-weight: bold;
    text-align: center;
}
```

**Цвета:**

```css
color: red;
color: #ff0000;
color: rgb(255, 0, 0);
```

---

<div align="center">  
<h3>📦 Box Model</h3> 
</div>
---
**Каждый элемент — это коробка:**

```text
margin → border → padding → content
```

**Пример:**

```css
div {
    margin: 10px;
    padding: 20px;
    border: 2px solid black;
}
```

---

<div align="center">  
<h3>📐 Размеры</h3> 
</div>
---
```css
width: 100px;
height: 50px;
```

**Единицы:**

| **Единица** | **Значение** |
| :---------: | :----------: |
|    `px`     |   пиксели    |
|     `%`     |   проценты   |
|    `em`     | от родителя  |
|    `rem`    |   от root    |
|  `vw / vh`  |  от экрана   |

---

<div align="center">  
<h3>📍 Position</h3> 
</div>
---
```css
position: static;
position: relative;
position: absolute;
position: fixed;
```

**Пример:**

```css
.box {
    position: absolute;
    top: 10px;
    left: 20px;
}
```

---

<div align="center">  
<h3>📏 Display</h3> 
</div>
---
```css
display: block;
display: inline;
display: inline-block;
display: none;
```

---

<div align="center">  
<h3>🔥 Flexbox (база)</h3> 
</div>
---
```css
.container {
    display: flex;
}
```

**Основные свойства:**

```css
justify-content: center;
align-items: center;
flex-direction: row;
```

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>
---
**CSS управляет:**

```text
цветом
размером
расположением
адаптивностью
```

**Мини-схема:**

```text
HTML → структура
CSS → внешний вид
JS → логика
```

---

**--------------------------------------------------------**