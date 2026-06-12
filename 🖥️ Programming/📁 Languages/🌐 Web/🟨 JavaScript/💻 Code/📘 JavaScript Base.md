Связано с [[🔎 JavaScript Navigation.canvas|🔎 JavaScript Navigation]]

<div align="center">  
<h2>📘 JavaScript Base — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>⚙️ JavaScript Base</h3> 
</div>
---
**JavaScript — это язык, который отвечает за:**

```text
логика
события
анимации
работа с сервером
```

---

<div align="center">  
<h3>🔗 Подключение JS</h3> 
</div>
---
**Внешний файл:**

```html
<script src="script.js"></script>
```

**Внутри HTML:**

```html
<script>
    console.log("Hello");
</script>
```

---

<div align="center">  
<h3>📦 Переменные</h3> 
</div>
---
```javascript
let name = "Alex";
const age = 20;
var old = 10;
```

**Разница:**

| **Тип** | **Особенность** |
| :-----: | :-------------: |
|  `let`  |  можно менять   |
| `const` |  нельзя менять  |
|  `var`  |  старый способ  |

---

<div align="center">  
<h3>🔢 Типы данных</h3> 
</div>
---
```javascript
let num = 10;          // number
let text = "Hello";    // string
let isTrue = true;     // boolean
let arr = [1,2,3];     // array
let obj = {name: "A"}; // object
let x = null;
let y = undefined;
```

---

<div align="center">  
<h3>➕ Операторы</h3> 
</div>
---
```javascript
+  -  *  /  %
== === != !==
> < >= <=
&& || !
```

---

<div align="center">  
<h3>🔀 Условия</h3> 
</div>
---
**if; else; else if**

```javascript
if (x > 10) {
    console.log("Big");
} else if (x == 0) {
    console.log("Zero");
} else {
    console.log("Small");
}
```

**switch:**

```javascript
switch(x) {
    case 1:
        console.log("One");
        break;
    default:
        console.log("Other");
}
```

---

<div align="center">  
<h3>🔁 Циклы</h3> 
</div>
---
**for:**

```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);
}
```

**while:**

```javascript
while (x < 10) {
    x++;
}
```

---

<div align="center">  
<h3>🔧 Функции</h3> 
</div>
---
```javascript
function sayHello(name) {
    return "Hello " + name;
}
```

**Стрелочные функции:**

```javascript
const sum = (a, b) => a + b;
```

---

<div align="center">  
<h3>🧠 Объекты</h3> 
</div>
---
```javascript
let user = {
    name: "Alex",
    age: 20,
    greet: function() {
        console.log("Hi");
    }
};
```

---

<div align="center">  
<h3>🌐 DOM (очень важно)</h3> 
</div>
---
*DOM = работа с HTML.*

**Получение элементов:**

```javascript
document.getElementById("id");
document.querySelector(".class");
```

**Изменение:**

```javascript
document.querySelector("p").textContent = "New text";
```

**События:**

```javascript
button.addEventListener("click", () => {
    alert("Clicked!");
});
```

---

<div align="center">  
<h3>⏳ Таймеры</h3> 
</div>
---
```javascript
setTimeout(() => {
    console.log("Hello");
}, 1000);
```

```javascript
setInterval(() => {
    console.log("Repeat");
}, 1000);
```

---

<div align="center">  
<h3>🌍 Fetch (API)</h3> 
</div>
---
```javascript
fetch("https://api.com")
    .then(res => res.json())
    .then(data => console.log(data));
```

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>
---
**JavaScript отвечает за:**

```text
логика
события
работа с сервером
изменение HTML
```

**Мини-схема:**

```text
HTML → структура
CSS → стиль
JS → логика
```

---

**--------------------------------------------------------**