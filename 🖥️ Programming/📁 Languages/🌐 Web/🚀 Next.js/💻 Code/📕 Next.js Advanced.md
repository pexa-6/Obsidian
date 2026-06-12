Связано с [[🔎 Next.js Navigation.canvas|🔎 Next.js Navigation]]

<div align="center">  
<h2>📕 Next.js Advanced — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>⚙️ Middleware</h3> 
</div>
---
Middleware выполняется **до запроса страницы**.

```text
auth
redirect
логика доступа
```

**Пример:**

```javascript
import { NextResponse } from "next/server";

export function middleware(request) {
    if (!request.cookies.get("auth")) {
        return NextResponse.redirect(new URL("/login", request.url));
    }
}
```

---

<div align="center">  
<h3>🔐 Authentication (Auth)</h3> 
</div>
---
**Варианты:**

```text
JWT
Cookies
NextAuth.js
```

**Пример проверки:**

```javascript
const token = request.cookies.get("token");
```

**Обычно используют:**

- **cookies + JWT**
    
- или библиотеку (NextAuth)

---

<div align="center">  
<h3>⚡ Caching</h3> 
</div>
---
**Fetch caching:**

```javascript
fetch(url, { cache: "force-cache" })
```

**Без кеша:**

```javascript
fetch(url, { cache: "no-store" })
```

**Revalidate:**

```javascript
fetch(url, { next: { revalidate: 60 } })
```

- обновление каждые 60 сек

---

<div align="center">  
<h3>🧠 Dynamic Routing</h3> 
</div>
---
```text
app/posts/[id]/page.js
```

**Пример:**

```jsx
export default function Page({ params }) {
    return <h1>{params.id}</h1>;
}
```

---

<div align="center">  
<h3>📦 Server Actions</h3> 
</div>
---
*🔥 новая фича Next.js*

```jsx
export default function Page() {
    async function action(formData) {
        "use server";
        console.log(formData.get("name"));
    }

    return <form action={action}></form>;
}
```

---

<div align="center">  
<h3>📡 Advanced API Routes</h3> 
</div>
---
```javascript
export async function POST(req) {
    const body = await req.json();
    return Response.json({ ok: true });
}
```

---

<div align="center">  
<h3>🎯 Error Handling</h3> 
</div>
---
**error.js:**

```jsx
export default function Error() {
    return <h1>Error</h1>;
}
```

**loading.js:**

```jsx
export default function Loading() {
    return <p>Loading...</p>;
}
```

---

<div align="center">  
<h3>⚡ Performance Optimization</h3> 
</div>
---
**Image optimization:**

```jsx
import Image from "next/image";

<Image src="/img.png" width={200} height={200} />
```

**Lazy loading:**

```jsx
const Component = dynamic(() => import("./Comp"));
```

---

<div align="center">  
<h3>🌍 SEO (очень важно)</h3> 
</div>
---
```jsx
export const metadata = {
    title: "My Page",
    description: "Description"
};
```

---

<div align="center">  
<h3>🔄 Deployment</h3> 
</div>
---
*Vercel (лучший вариант)*

**Vercel:**

```bash
npm run build
npm start
```

---

<div align="center">  
<h3>📁 Архитектура (Production)</h3> 
</div>
---
```text
app/
 ├ (auth)/
 ├ (dashboard)/
 ├ api/
 ├ components/
 ├ lib/
 ├ services/
 └ hooks/
```

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>
---
**Теперь ты знаешь:**

```text
Middleware
Auth
Caching
Server Actions
Dynamic Routes
Optimization
Deployment
```

---

**--------------------------------------------------------**