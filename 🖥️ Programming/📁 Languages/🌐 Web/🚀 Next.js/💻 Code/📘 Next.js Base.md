Связано с [[🔎 Next.js Navigation.canvas|🔎 Next.js Navigation]]

<div align="center">  
<h2>📘 Next.js Base — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🚀 Что такое Next.js</h3> 
</div>
---
*Next.js — это фреймворк на базе React.*

**Он даёт:**

```text
SSR (Server Side Rendering)
SSG (Static Site Generation)
Routing из коробки
API backend внутри проекта
SEO
```

---

<div align="center">  
<h3>📦 Установка</h3> 
</div>
---
```bash
npx create-next-app@latest my-app
cd my-app
npm run dev
```

---

<div align="center">  
<h3>📁 Структура проекта</h3> 
</div>
---
```text
app/
 ├ page.js
 ├ layout.js
 ├ globals.css

public/
```

---

<div align="center">  
<h3>🧩 Routing (главная фишка)</h3> 
</div>
---
В Next.js **файлы = маршруты**.

```text
app/
 ├ page.js        → /
 ├ about/page.js  → /about
```

**Пример страницы:**

```jsx
export default function Home() {
    return <h1>Home</h1>;
}
```

---

<div align="center">  
<h3>🧠 Server vs Client Components</h3> 
</div>
---

**Server Component (по умолчанию):**

```jsx
export default function Page() {
    return <h1>Server</h1>;
}
```

**Client Component:**

```jsx
"use client";

import { useState } from "react";
```

**Разница:**

|    **Server**     | **Client** |
| :---------------: | :--------: |
|      быстрее      | интерактив |
| нет JS на клиенте |  есть JS   |
|     лучше SEO     |   для UI   |

---

<div align="center">  
<h3>🌐 Fetch в Next.js</h3> 
</div>
---
```jsx
async function getData() {
    const res = await fetch("https://api.com");
    return res.json();
}

export default async function Page() {
    const data = await getData();

    return <div>{data.name}</div>;
}
```

---

<div align="center">  
<h3>⚡ SSR / SSG</h3> 
</div>
---
**SSR (Server Side Rendering):**

```text
страница генерируется на сервере при каждом запросе
```

**SSG (Static):**

```text
страница генерируется заранее
```

**ISR (Incremental Static Regeneration):**

```text
обновляется через время
```

---

<div align="center">  
<h3>📡 API Routes (backend внутри)</h3> 
</div>
---
```text
app/api/hello/route.js
```

**Пример:**

```javascript
export async function GET() {
    return Response.json({ message: "Hello" });
}
```

---

<div align="center">  
<h3>🎨 Styling</h3> 
</div>
---
**CSS:**

```css
import "./globals.css";
```

**CSS Modules:**

```css
import styles from "./style.module.css";
```

---

<div align="center">  
<h3>🧠 Layout</h3> 
</div>
---
```jsx
export default function RootLayout({ children }) {
    return (
        <html>
            <body>{children}</body>
        </html>
    );
}
```

---

<div align="center">  
<h3>🔐 Environment Variables</h3> 
</div>
---
```env
NEXT_PUBLIC_API_URL=...
```

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div> 
---
**Next.js:**

```text
React +
Routing +
SSR +
Backend +
SEO
```

**Мини-схема:**

```text
React → UI
Next.js → Fullstack framework
```

---

**--------------------------------------------------------**