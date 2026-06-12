Связано с [[🔎 React Navigation.canvas|🔎 React Navigation]]

<div align="center">  
<h2>📕 React Advanced — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🧠useEffect (глубже)</h3> 
</div>
---
```jsx
useEffect(() => {
    console.log("Mounted");

    return () => {
        console.log("Cleanup");
    };
}, []);
```

- `[]` — выполнится 1 раз
    
- `[dep]` — при изменении зависимости
    
- `return` — cleanup (размонтирование)

---

<div align="center">  
<h3>🌐 React Router</h3> 
</div>
---
*Используется для навигации.*

```bash
npm install react-router-dom
```

**Пример:**

```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";

function App() {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
            </Routes>
        </BrowserRouter>
    );
}
```

---

<div align="center">  
<h3>🧠 useContext</h3> 
</div>
---
*Глобальное состояние без проп-дриллинга.*

```jsx
import { createContext, useContext } from "react";

const MyContext = createContext();

function App() {
    return (
        <MyContext.Provider value="Hello">
            <Child />
        </MyContext.Provider>
    );
}

function Child() {
    const value = useContext(MyContext);
    return <h1>{value}</h1>;
}
```

---

<div align="center">  
<h3>🔄 useReducer</h3> 
</div>
---
*Альтернатива `useState` для сложной логики.*

```jsx
import { useReducer } from "react";

function reducer(state, action) {
    switch(action.type) {
        case "inc":
            return state + 1;
        default:
            return state;
    }
}

const [count, dispatch] = useReducer(reducer, 0);
```

---

<div align="center">  
<h3>🎣 Custom Hooks</h3> 
</div>
---
*Свои хуки.*

```jsx
function useCounter() {
    const [count, setCount] = useState(0);

    const inc = () => setCount(count + 1);

    return { count, inc };
}
```

---

<div align="center">  
<h3>⚡ Performance (Optimization)</h3> 
</div>
---
**useMemo:**

```jsx
const value = useMemo(() => heavyCalc(data), [data]);
```

**useCallback:**

```jsx
const fn = useCallback(() => {
    console.log("Click");
}, []);
```

**React.memo:**

```jsx
export default React.memo(Component);
```

---

<div align="center">  
<h3>📦 State Management</h3> 
</div>
---
**Варианты:**

```text
useState (локальный)
useContext (глобальный)
Redux / Zustand (большие проекты)
```

---

<div align="center">  
<h3>📁 Архитектура проекта</h3> 
</div>
---
```text
src/
 ├ components/
 ├ pages/
 ├ hooks/
 ├ context/
 ├ services/
 └ utils/
```

---

<div align="center">  
<h3>🌍 API Layer</h3> 
</div>
---
```jsx
async function getUsers() {
    const res = await fetch("/api/users");
    return res.json();
}
```

---

<div align="center">  
<h3>🔐 Controlled Components</h3> 
</div>
---
```jsx
const [value, setValue] = useState("");

<input value={value} onChange={e => setValue(e.target.value)} />
```

---

<div align="center">  
<h3>🧠 Uncontrolled Components</h3> 
</div>
---
```jsx
import { useRef } from "react";

const inputRef = useRef();

<input ref={inputRef} />
```

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>
---
**Теперь ты знаешь:**

```text
useEffect (advanced)
useContext
useReducer
Custom Hooks
Routing
Optimization
```

---

**--------------------------------------------------------**