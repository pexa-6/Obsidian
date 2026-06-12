Связано с [[🔎 Python Navigation.canvas|🔎 Python Navigation]]

<div align="center">  
<h2>🐘 PostgreSQL — Documentation</h2> 
</div>
**--------------------------------------------------------**

<div align="center">  
<h3>PostgreSQL</h3> 
</div>
---
**Для работы с PostgreSQL в Python используют:**

```text
psycopg2   → классический драйвер
asyncpg    → асинхронный (быстрый)
SQLAlchemy → ORM
```

---

<div align="center">  
<h3>Установка</h3> 
</div>
---
```bash
pip install psycopg2-binary
```

**или async:**

```bash
pip install asyncpg
```

---

<div align="center">  
<h3>Подключение (psycopg2)</h3> 
</div>
---
```python
import psycopg2

conn = psycopg2.connect(
    dbname="mydb",
    user="user",
    password="password",
    host="localhost",
    port="5432"
)

cursor = conn.cursor()
```

---

<div align="center">  
<h3>Выполнение запросов</h3> 
</div>
---
```python
cursor.execute("SELECT * FROM users")
rows = cursor.fetchall()

for row in rows:
    print(row)
```

**Основные методы:**

|   **Метод**    | **Что делает** |
| :------------: | :------------: |
|  `execute()`   | выполнить SQL  |
|  `fetchone()`  |    1 строка    |
|  `fetchall()`  |   все строки   |
| `fetchmany(n)` |    n строк     |

---

<div align="center">  
<h3>INSERT / UPDATE / DELETE</h3> 
</div>
---
**INSERT:**

```python
cursor.execute(
    "INSERT INTO users (name, age) VALUES (%s, %s)",
    ("Alex", 20)
)
```

**UPDATE:**

```python
cursor.execute(
    "UPDATE users SET age = %s WHERE name = %s",
    (21, "Alex")
)
```

**DELETE:**

```python
cursor.execute(
    "DELETE FROM users WHERE name = %s",
    ("Alex",)
)
```

**ВАЖНО:**

```python
conn.commit()
```

*Без этого изменения не сохранятся.*

---

<div align="center">  
<h3>Защита (SQL Injection)</h3> 
</div>
---
**❌ Плохо:**

```python
cursor.execute(f"SELECT * FROM users WHERE name = '{name}'")
```

**✔ Хорошо:**

```python
cursor.execute(
    "SELECT * FROM users WHERE name = %s",
    (name,)
)
```

---

<div align="center">  
<h3>Закрытие соединения</h3> 
</div>
---
```python
cursor.close()
conn.close()
```

---

<div align="center">  
<h3>Async (asyncpg)</h3> 
</div>
---
```python
import asyncpg
import asyncio

async def main():
    conn = await asyncpg.connect(
        user="user",
        password="password",
        database="mydb",
        host="localhost"
    )

    rows = await conn.fetch("SELECT * FROM users")

    print(rows)

    await conn.close()

asyncio.run(main())
```

---

<div align="center">  
<h3>Транзакции</h3> 
</div>
---
```python
try:
    cursor.execute("INSERT ...")
    conn.commit()
except:
    conn.rollback()
```

---

<div align="center">  
<h3>Создание таблиц</h3> 
</div>
---
```python
cursor.execute("""
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name TEXT,
    age INT
)
""")
```

---

<div align="center">  
<h3>SQLAlchemy (кратко)</h3> 
</div>
---
```python
from sqlalchemy import create_engine

engine = create_engine("postgresql://user:pass@localhost/db")
```

---

<div align="center">  
<h3>Типы данных PostgreSQL</h3> 
</div>
---

|   **Тип**   | **Значение** |
| :---------: | :----------: |
|  `SERIAL`   |   авто ID    |
|    `INT`    |    число     |
|   `TEXT`    |    текст     |
|  `BOOLEAN`  |  true/false  |
| `TIMESTAMP` |  дата/время  |
|   `JSON`    |     JSON     |

---

<div align="center">  
<h3>Структура проекта</h3> 
</div>
---
```text
database/
 ├ connection.py
 ├ models.py
 ├ queries.py
```

---

<div align="center">  
<h3>Итог</h3> 
</div>
---
**Основные вещи:**

```text
connect()
cursor()
execute()
fetch()
commit()
```

---

**--------------------------------------------------------**