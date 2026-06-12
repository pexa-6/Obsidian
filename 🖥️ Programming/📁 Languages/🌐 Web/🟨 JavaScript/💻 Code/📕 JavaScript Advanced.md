Связано с [[🔎 JavaScript Navigation.canvas|🔎 JavaScript Navigation]]

<div align="center">  
<h2>📕 JavaScript Advanced — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🔄 Scope (Область видимости)</h3> 
</div>
---
**Типы scope:**

```text
Global scope
Function scope
Block scope
```

**Пример:**

```javascript
let x = 10;

function test() {
    let y = 20;
}
```

- `x` — глобальная
    
- `y` — только внутри функции

**Block scope:**

```javascript
if (true) {
    let a = 5;
}
```

`let` и `const` имеют **block scope**, `var` — нет.

---

<div align="center">  
<h3>🔁 Closures</h3> 
</div>
---
*Функция запоминает внешние переменные.*

```javascript
function outer() {
    let count = 0;

    return function() {
        count++;
        console.log(count);
    };
}

const fn = outer();
fn(); // 1
fn(); // 2
```

---

<div align="center">  
<h3>⏳ Promises</h3> 
</div>
---
```javascript
let promise = new Promise((resolve, reject) => {
    resolve("Done");
});
```

**Использование:**

```javascript
promise.then(result => {
    console.log(result);
}).catch(err => {
    console.log(err);
});
```

---

<div align="center">  
<h3>⚡ async / await</h3> 
</div>
---
```javascript
async function load() {
    let res = await fetch("https://api.com");
    let data = await res.json();
    console.log(data);
}
```

- `await` работает только внутри `async`

---

<div align="center">  
<h3>🧠 this</h3> 
</div>
---
```javascript
let user = {
    name: "Alex",
    say() {
        console.log(this.name);
    }
};
```

- `this` — текущий объект

---

<div align="center">  
<h3>🏗 Classes (OOP)</h3> 
</div>
---
```javascript
class User {
    constructor(name) {
        this.name = name;
    }

    greet() {
        console.log("Hello " + this.name);
    }
}
```

**Наследование:**

```javascript
class Admin extends User {
    deleteUser() {
        console.log("Deleted");
    }
}
```

---

<div align="center">  
<h3>📦 Modules</h3> 
</div>
---
**export:**

```javascript
export const name = "Alex";
```

**import:**

```javascript
import { name } from "./file.js";
```

---

<div align="center">  
<h3>🔄 Destructuring</h3> 
</div>
---
```javascript
let user = {name: "Alex", age: 20};

let {name, age} = user;
```

**Массив:**

```javascript
let [a, b] = [1, 2];
```

---

<div align="center">  
<h3>🧩 Spread / Rest</h3> 
</div>
---
**Spread:**

```javascript
let arr = [1,2,3];

let newArr = [...arr, 4];
```

**Rest:**

```javascript
function sum(...nums) {
    return nums.reduce((a,b) => a+b);
}
```

---

<div align="center">  
<h3>🧠 Map / Filter / Reduce</h3> 
</div>
---
```javascript
let arr = [1,2,3,4];

let doubled = arr.map(x => x * 2);
let even = arr.filter(x => x % 2 === 0);
let sum = arr.reduce((a,b) => a + b);
```

---

<div align="center">  
<h3>🎯 Event Loop (очень важно)</h3> 
</div>
---
```text
Call Stack
Web APIs
Callback Queue
```

JS работает **асинхронно через Event Loop**.

**⏱ Пример:**

```javascript
console.log("1");

setTimeout(() => console.log("2"), 0);

console.log("3");
```

**Результат:**

```text
1
3
2
```

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>
---
**Теперь ты знаешь:**

```text
Closures
Promises
async/await
Classes
Modules
Event Loop
```

---

**--------------------------------------------------------**