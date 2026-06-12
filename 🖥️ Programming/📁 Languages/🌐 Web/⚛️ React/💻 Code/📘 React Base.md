Связано с [[🔎 React Navigation.canvas|🔎 React Navigation]]

<div align="center">  
<h2>📘 React Base — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>⚙️ React Base</h3> 
</div>
---
React — это библиотека для создания **интерфейсов (UI)**.

**Главная идея:**

```text
UI = function(state)
```

---

<div align="center">  
<h3>🧩 Компоненты</h3> 
</div>
---
React состоит из **компонентов**.

```jsx
function App() {
    return <h1>Hello React</h1>;
}
```

**Использование:**

```jsx
function App() {
    return (
        <div>
            <Header />
            <Content />
        </div>
    );
}
```

---

<div align="center">  
<h3>📦 JSX</h3> 
</div>
---
*JSX — это HTML внутри JavaScript.*

```jsx
const element = <h1>Hello</h1>;
```

**Вставка переменных:**

```jsx
const name = "Alex";

return <h1>Hello {name}</h1>;
```

---

<div align="center">  
<h3>🎯 Props</h3> 
</div>
---
Props — это **параметры компонента**.

```jsx
function User(props) {
    return <h1>{props.name}</h1>;
}
```

**Использование:**

```jsx
<User name="Alex" />
```

---

<div align="center">  
<h3>🧠 State</h3> 
</div>
---
State — это **данные внутри компонента**.

```jsx
import { useState } from "react";

function Counter() {
    const [count, setCount] = useState(0);

    return (
        <button onClick={() => setCount(count + 1)}>
            {count}
        </button>
    );
}
```

---

<div align="center">  
<h3>🔄 Events</h3> 
</div>
---
```jsx
<button onClick={() => console.log("Click")}>
    Click me
</button>
```

---

<div align="center">  
<h3>🔁Rendering Lists</h3> 
</div>
---
```jsx
const items = [1,2,3];

return (
    <ul>
        {items.map(item => <li key={item}>{item}</li>)}
    </ul>
);
```

---

<div align="center">  
<h3>🎨 Conditional Rendering</h3> 
</div>
---
```jsx
{isLogged ? <h1>Welcome</h1> : <h1>Login</h1>}
```

---

<div align="center">  
<h3>🎣 Hooks</h3> 
</div>
---
**useState:**

```jsx
const [state, setState] = useState(0);
```

**useEffect:**

```jsx
import { useEffect } from "react";

useEffect(() => {
    console.log("Mounted");
}, []);
```

---

<div align="center">  
<h3>📁 Project Structure</h3> 
</div>
---
```text
src/
 ├ components/
 ├ pages/
 ├ App.js
 └ index.js
```

---

<div align="center">  
<h3>🌐 Fetch API</h3> 
</div>
---
```jsx
useEffect(() => {
    fetch("https://api.com")
        .then(res => res.json())
        .then(data => console.log(data));
}, []);
```

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>
---
**React:**

```text
Components
Props
State
Hooks
```

**Мини-схема:**

```text
HTML → JSX
CSS → styles
JS → логика
React → компоненты + состояние
```

---

**--------------------------------------------------------**