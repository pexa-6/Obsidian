Связано с [[🔎 CSS Navigation.canvas|🔎 CSS Navigation]]

<div align="center">  
<h2>📕 CSS Advanced — Documentation</h2> 
</div>
**--------------------------------------------------------**


<div align="center">  
<h3>🧩 CSS Grid</h3> 
</div>
---
Grid — это **двумерная система (строки + колонки)**.

**Базовый пример:**

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 10px;
}
```

**Основные свойства:**

|      **Свойство**       |    **Значение**     |
| :---------------------: | :-----------------: |
| `grid-template-columns` |       колонки       |
|  `grid-template-rows`   |       строки        |
|          `gap`          |     расстояние      |
|      `grid-column`      | позиция по колонкам |
|       `grid-row`        | позиция по строкам  |

**Пример элемента:**

```css
.item {
    grid-column: 1 / 3;
}
```

---

<div align="center">  
<h3>🎬 Animations</h3> 
</div>
---
**@keyframes:**

```css
@keyframes move {
    from { transform: translateX(0); }
    to { transform: translateX(100px); }
}
```

**Использование:**

```css
.box {
    animation: move 2s infinite;
}
```

**Свойства animation:**

|        **Свойство**         | **Значение** |
| :-------------------------: | :----------: |
|      `animation-name`       |     имя      |
|    `animation-duration`     | длительность |
| `animation-iteration-count` |    повтор    |
|      `animation-delay`      |   задержка   |

---

<div align="center">  
<h3>⚡ Transitions</h3> 
</div>
---
**Плавные изменения.**

```css
button {
    transition: 0.3s;
}

button:hover {
    background: red;
}
```

---

<div align="center">  
<h3>🎯 Pseudo-classes</h3> 
</div>
---
```css
a:hover {}
a:active {}
input:focus {}
```

**Часто используемые:**

|   **Псевдо**    |  **Значение**  |
| :-------------: | :------------: |
|    `:hover`     | при наведении  |
|    `:active`    |   при клике    |
|    `:focus`     |   при фокусе   |
| `:nth-child(n)` | выбор элемента |

**Пример:**

```css
li:nth-child(2) {
    color: red;
}
```

---

<div align="center">  
<h3>🧬 Pseudo-elements</h3> 
</div>
---
```css
p::before {}
p::after {}
```

**Пример:**

```css
p::before {
    content: "🔥 ";
}
```

---

<div align="center">  
<h3>📱 Responsive Design</h3> 
</div>
---
*Адаптация под устройства.*

**Media queries:**

```css
@media (max-width: 768px) {
    body {
        background: red;
    }
}
```

**Частые брейкпоинты:**

```text
320px — phone
768px — tablet
1024px — laptop
```

---

<div align="center">  
<h3>📦 Overflow</h3> 
</div>
---
```css
overflow: hidden;
overflow: scroll;
overflow: auto;
```

---

<div align="center">  
<h3>🧱 Z-index</h3> 
</div>
---
```css
position: absolute;
z-index: 10;
```

- управляет слоем элемента

---

<div align="center">  
<h3>🎨 Variables (CSS Custom Properties)</h3> 
</div>
---
```css
:root {
    --main-color: blue;
}

p {
    color: var(--main-color);
}
```

---

<div align="center">  
<h3>🔥 Flexbox vs Grid</h3> 
</div>
---

|    **Flexbox**     |     **Grid**     |
| :----------------: | :--------------: |
|         1D         |        2D        |
| строки или колонки | строки + колонки |
|   простой layout   |  сложные layout  |

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>
---
**Теперь ты знаешь:**

```text
Grid
Animations
Transitions
Pseudo-classes
Responsive design
Variables
```

---

**--------------------------------------------------------**