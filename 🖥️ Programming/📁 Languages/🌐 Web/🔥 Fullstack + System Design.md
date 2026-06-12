Связано с [[🔎 Web Navigation.canvas|🔎 Web Navigation]]

<div align="center">  
<h2>🔥 Fullstack + System Design — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>🧠 Что такое Fullstack</h3> 
</div>
---
**Fullstack:**

```text
Frontend + Backend + Database + DevOps
```

**Стек (пример):**

```text
Frontend → Next.js
Backend → FastAPI
Database → PostgreSQL
DevOps → Docker + VPS
```

---

<div align="center">  
<h3>🧩 Архитектура приложения</h3> 
</div> 
---
**Простая схема:**

```text
Client (Browser)
   ↓
Frontend (Next.js)
   ↓
Backend API (FastAPI)
   ↓
Database (PostgreSQL)
```

**Что где происходит:**

| **Уровень** |   **Что делает**   |
| :---------: | :----------------: |
|  Frontend   | UI, взаимодействие |
|   Backend   |    логика, API     |
|     DB      |  хранение данных   |

---

<div align="center">  
<h3>⚙️ Backend Architecture</h3> 
</div>  
---
**Слои:**

```text
routes (API)
services (логика)
repositories (работа с БД)
models (структура данных)
```

**Пример структуры:**

```text
backend/
 ├ routes/
 ├ services/
 ├ models/
 ├ database/
 └ utils/
```

---

<div align="center">  
<h3>🧠 System Design Basics</h3> 
</div>  
---
**Основные понятия:**

```text
Scalability
Availability
Latency
Throughput
```

**Простой пример:**

```text
1 user → OK
1000 users → начинаются проблемы
```

---

<div align="center">  
<h3>⚡ Monolith vs Microservices</h3> 
</div>  
---
**Monolith:**

```text
один проект
всё внутри
```

*✔ проще  
❌ сложно масштабировать*

**Microservices:**

```text
auth service
user service
payment service
```

*✔ масштабируемо  
❌ сложно*

---

<div align="center">  
<h3>📡 API Design</h3> 
</div>  
---
**REST API:**

```text
GET /users
POST /users
PUT /users/1
DELETE /users/1
```

**Правила:**

- использовать HTTP методы
    
- понятные URL
    
- возвращать JSON

---

<div align="center">  
<h3>🔐 Authentication</h3> 
</div>  
---
**Варианты:**

```text
JWT
Sessions
OAuth
```

**JWT схема:**

```text
User → login → token → запросы с token
```

---

<div align="center">  
<h3>🧠 Database Design</h3> 
</div>  
---
**Основы:**

```text
Tables
Relations
Indexes
```

**Типы связей:**

```text
1 → 1
1 → N
N → N
```

---

<div align="center">  
<h3>⚡ Caching</h3> 
</div>  
---
```text
Cache → быстрее ответы
```

**Пример:**

```text
Redis
```

---

<div align="center">  
<h3>🌍 Deployment</h3> 
</div>  
---
**Что нужно:**

```text
Server (VPS)
Docker
Domain
HTTPS
```

**Процесс:**

```text
Code → Build → Deploy → Run
```

---

<div align="center">  
<h3>📦 Docker (очень важно)</h3> 
</div>  
---
**Пример:**

```dockerfile
FROM python:3.11

WORKDIR /app
COPY . .

RUN pip install -r requirements.txt

CMD ["python", "main.py"]
```

---

<div align="center">  
<h3>🔄 CI/CD</h3> 
</div>  
---
```text
GitHub → Tests → Build → Deploy
```

---

<div align="center">  
<h3>🧠 Real Project Structure</h3> 
</div>  
---
```text
project/
 ├ frontend/ (Next.js)
 ├ backend/ (FastAPI)
 ├ database/
 ├ docker/
 └ nginx/
```

---

<div align="center">  
<h3>🔥 Scaling</h3> 
</div>  
---
**Вертикальное:**

```text
больше RAM / CPU
```

**Горизонтальное:**

```text
несколько серверов
```

---

<div align="center">  
<h3>⚡ Load Balancer</h3> 
</div>  
---
```text
User → Load Balancer → Servers
```

*Распределяет нагрузку.*

---

<div align="center">  
<h3>🧠 Итог</h3> 
</div>  
---
**Теперь у тебя есть:**

```text
Frontend
Backend
Database
Deployment
Scaling
```

---

**--------------------------------------------------------**