Связано с [[🔎 HTML Navigation.canvas|🔎 HTML Navigation]]

<div align="center">  
<h2>📘 HTML Base — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>⚙️ HTML Base</h3> 
</div>
---
**Что такое HTML:**

HTML (**HyperText Markup Language**) — это язык разметки для создания веб-страниц.
Он **описывает структуру страницы**, а не логику.

**Базовая структура документа:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Page Title</title>
</head>
<body>

    <h1>Hello World</h1>
    <p>This is a paragraph</p>

</body>
</html>
```

**Основные теги:**

|  **Тег**  |    **Описание**     |
| :-------: | :-----------------: |
| `<html>`  |  корень документа   |
| `<head>`  |   мета-информация   |
| `<title>` |  заголовок вкладки  |
| `<body>`  | содержимое страницы |
|           |                     |

---

<div align="center">  
<h3>🏷 Теги и структура</h3> 
</div>
---

**Заголовки:**

```html
<h1>H1</h1>
<h2>H2</h2>
<h3>H3</h3>
```

**Текст:**

```html
<p>Paragraph</p>
<br> <!-- перенос строки -->
<hr> <!-- линия -->
```

**Форматирование текста:**

```html
<b>Bold</b>
<i>Italic</i>
<u>Underline</u>
<strong>Important</strong>
<em>Emphasis</em>
```

---

<div align="center">  
<h3>🔗 Ссылки и изображения</h3> 
</div>
---

**Ссылки:**

```html
<a href="https://example.com">Go to site</a>
```

**Изображения:**

```html
<img src="image.jpg" alt="description">
```

**Атрибуты:**

| **Атрибут** |       **Значение**        |
| :---------: | :-----------------------: |
|    `src`    |    путь к изображению     |
|    `alt`    | текст при ошибке загрузки |


---

<div align="center">  
<h3>📋 Списки</h3> 
</div>
---

**Маркированный список:**

```html
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
</ul>
```

**Нумерованный список:**

```html
<ol>
    <li>Item 1</li>
    <li>Item 2</li>
</ol>
```

---

<div align="center">  
<h3>📊 Таблицы</h3> 
</div>
---
```html
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>
    <tr>
        <td>Alex</td>
        <td>20</td>
    </tr>
</table>
```

---

<div align="center">  
<h3>🧾 Формы</h3> 
</div>
---
```html
<form>
    <input type="text" placeholder="Name">
    <input type="password">
    <button type="submit">Send</button>
</form>
```

**Основные input типы:**

|  **Тип**   | **Значение** |
| :--------: | :----------: |
|   `text`   |    текст     |
| `password` |    пароль    |
|  `email`   |    email     |
|  `number`  |    число     |
| `checkbox` |   галочка    |
|  `radio`   |    выбор     |

---

<div align="center">  
<h3>🧩 Семантические теги</h3> 
</div>
---
```html
<header></header>
<nav></nav>
<main></main>
<section></section>
<article></article>
<footer></footer>
```

**Зачем нужны:**

- улучшают SEO
    
- делают код понятнее

---

<div align="center">  
<h3>🎨 Атрибуты</h3> 
</div>
---
**Пример:**

```html
<p class="text" id="main">Hello</p>
```

**Основные атрибуты:**

| **Атрибут** |       **Значение**       |
| :---------: | :----------------------: |
|   `class`   |        CSS класс         |
|    `id`     | уникальный идентификатор |
|   `style`   |       inline стили       |
|   `href`    |          ссылка          |
|    `src`    |           путь           |

---

<div align="center">  
<h3>⚡ Взаимодействие с CSS и JS</h3> 
</div>
---

**CSS:**

```html
<link rel="stylesheet" href="style.css">
```

**JavaScript:**

```html
<script src="script.js"></script>
```

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>
---
**HTML отвечает за:**

```text
Структуру страницы
Контент (текст, картинки, формы)
Связь с CSS и JS
```

**Мини-схема:**

```text
HTML → структура
CSS → стиль
JavaScript → логика
```

---

**--------------------------------------------------------**