Связано с [[🔎 HTML Navigation.canvas|🔎 HTML Navigation]]

<div align="center">  
<h2>📕 HTML Advanced — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🧩 Meta, Head & SEO</h3> 
</div>
---

**Meta теги:**

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="My website">
    <meta name="keywords" content="HTML, CSS, tutorial">
    <meta name="author" content="Alex">
</head>
```

**Основные meta:**

|    **Тег**    |  **Что делает**   |
| :-----------: | :---------------: |
|   `charset`   | кодировка (UTF-8) |
|  `viewport`   |   адаптивность    |
| `description` | описание для SEO  |
|  `keywords`   |  ключевые слова   |
|   `author`    |       автор       |

---

<div align="center">  
<h3>📱 Viewport (очень важно)</h3> 
</div>
---
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

*Без него сайт будет выглядеть как мусор на телефоне*

---

<div align="center">  
<h3>🧠 Semantic HTML (глубже)</h3> 
</div>
---
**Зачем нужно:**

- лучше SEO
    
- лучше читаемость
    
- удобно для скринридеров

**Структура страницы:**

```html
<header>
    <h1>Logo</h1>
</header>

<nav>
    <a href="#">Home</a>
</nav>

<main>
    <section>
        <article>
            <h2>Post</h2>
        </article>
    </section>
</main>

<footer>
    <p>Footer</p>
</footer>
```

**Когда использовать:**

|   **Тег**   |     **Когда**     |
| :---------: | :---------------: |
| `<header>`  |    верх сайта     |
|   `<nav>`   |       меню        |
|  `<main>`   | основной контент  |
| `<section>` |  логический блок  |
| `<article>` | отдельный контент |
| `<footer>`  |     низ сайта     |

---

<div align="center">  
<h3>🧱 Block vs Inline</h3> 
</div>
---

**Block элементы:**

```html
<div></div>
<p></p>
<h1></h1>
```

- занимают всю ширину
    
- начинаются с новой строки

**Inline элементы:**

```html
<span></span>
<a></a>
<img>
```

- не переносят строку
    
- занимают только нужное место

---

<div align="center">  
<h3>🎨 Forms Advanced</h3> 
</div>
---

**Полная форма:**

```html
<form action="/submit" method="post">
    <input type="text" name="username" required>
    <input type="email" name="email">
    
    <select>
        <option>Option 1</option>
        <option>Option 2</option>
    </select>

    <textarea></textarea>

    <button type="submit">Send</button>
</form>
```

**Важные атрибуты:**

|  **Атрибут**  |  **Значение**   |
| :-----------: | :-------------: |
|    `name`     |    имя поля     |
|  `required`   |  обязательное   |
| `placeholder` |    подсказка    |
|    `value`    |    значение     |
|   `action`    | куда отправлять |
|   `method`    |   GET / POST    |

---

<div align="center">  
<h3>🧬 Data Attributes</h3> 
</div>
---
```html
<div data-user-id="123"></div>
```

**Используется для:**

- хранения данных
    
- работы с JS

---

<div align="center">  
<h3>📦 HTML Entities</h3> 
</div>
---
```html
&lt;   <!-- < -->
&gt;   <!-- > -->
&amp;  <!-- & -->
&quot; <!-- " -->
```

**Пример:**

```html
<p>&lt;Hello&gt;</p>
```

---

<div align="center">  
<h3>🧠 Accessibility (a11y)</h3> 
</div>
---

**Основы:**

```html
<img src="img.jpg" alt="Description">

<button aria-label="Close"></button>
```

**Важно:**

| **Атрибут** |   **Значение**    |
| :---------: | :---------------: |
|    `alt`    | описание картинки |
|  `aria-*`   |    доступность    |
|   `label`   |      подпись      |

---

<div align="center">  
<h3>⚡ Итог</h3> 
</div>
---
**✔ Делай:**

- используй semantic теги
    
- добавляй `alt`
    
- пиши понятную структуру
    
- используй `label` для форм

**❌ Не делай:**

```html
<div>
    <div>
        <div>
```

*(ад из div'ов)*

---

**--------------------------------------------------------**