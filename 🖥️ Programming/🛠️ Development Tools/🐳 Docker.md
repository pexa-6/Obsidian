Связано с: [[🧰 Toolset Map.canvas|🧰 Toolset Map]]

wsl --shutdown

<div align="center">  
<h2>🐳 Docker</h2> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h3>⚙️ Что такое Docker</h3> 
</div>
---

Docker — это платформа для создания и запуска приложений в изолированных средах, которые называются контейнерами.

Контейнер — это как мини-компьютер внутри твоего компьютера: у него есть собственная файловая система, библиотеки и окружение, но он не требует полноценной виртуальной машины.
  
👉 Основная идея:

> “Если оно работает у меня в контейнере — оно будет работать везде.”

---

<div align="center">  
<h3>🧱 Основные понятия</h3> 
</div>
---
Термин Описание

Image (образ) Шаблон для создания контейнеров — как “снимок системы”.

Container (контейнер) Запущенный экземпляр образа — живая программа.

Dockerfile Файл с инструкциями, как собрать образ.

Docker Hub Репозиторий с готовыми образами (аналог GitHub).

Volume Хранилище данных вне контейнера.

Network Сеть для связи между контейнерами.

---

<div align="center">  
<h3>🧰 Работа с образами</h3> 
</div>
---
docker pull nginx
➡ Скачать образ из Docker Hub.


docker images
➡ Показать список локальных образов.

docker rmi имя_образа
➡ Удалить образ.

---

<div align="center">  
<h3>🐳 Работа с контейнерами</h3> 
</div>
---
docker run hello-world
➡ Проверить, работает ли Docker.

docker run -d -p 8080:80 nginx
➡ Запустить контейнер в фоне (-d), прокинув порт 8080 на 80.

docker ps
➡ Показать запущенные контейнеры.

docker ps -a
➡ Показать все контейнеры (включая остановленные).

docker stop имя
➡ Остановить контейнер.

docker rm имя
➡ Удалить контейнер.

---

<div align="center">  
<h3>⚙️ Dockerfile — инструкция для сборки</h3> 
</div>
---
Пример Dockerfile:

FROM python:3.10

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

CMD ["python", "main.py"]

  

🔍Что делает каждая строка:

FROM — базовый образ

WORKDIR — рабочая директория внутри контейнера

COPY — копирует файлы в контейнер

RUN — выполняет команды при сборке

CMD — команда, которая запускается при старте контейнера

---

<div align="center">  
<h3>🧩 Сборка собственного образа</h3> 
</div>
---
docker build -t myapp .
➡ Собирает образ с тегом myapp из текущей директории (.).

docker run -d -p 5000:5000 myapp
➡ Запускает контейнер из твоего образа.

---

<div align="center">  
<h3>🗂️ Volume — сохранение данных</h3> 
</div>
---
Чтобы данные не терялись после остановки контейнера:

docker run -v my_data:/data ubuntu
➡ Создаёт volume my_data, который подключается к /data.

Посмотреть все volume:

docker volume ls

---

<div align="center">  
<h3>🌐 Сети Docker</h3> 
</div>
---
Создать собственную сеть:

docker network create my_network


Запустить контейнеры в одной сети:

docker run -d --name db --network my_network postgres

docker run -d --name app --network my_network myapp

---

<div align="center">  
<h3>🧹Очистка ненужного</h3> 
</div>
---
docker system prune
➡ Удалить всё ненужное: остановленные контейнеры, старые образы и кэш.

docker image prune -a
➡ Удалить все неиспользуемые образы.

docker container prune
➡ Удалить все остановленные контейнеры.

---

<div align="center">  
<h3>📌 Информация и проверка</h3> 
</div>
---
docker --version

docker info


➡ Проверить версию и состояние Docker.

---

<div align="center">  
<h3>✅ Мини-чеклист: загрузка проекта в Docker</h3> 
</div>
---
1. Создай Dockerfile

2. Собери образ:

docker build -t myapp .

3. Запусти контейнер:

docker run -d -p 8080:8080 myapp

4. Проверь в браузере:

[http://localhost:8080](http://localhost:8080)

---

<div align="center">  
<h3>💡 Полезные советы</h3> 
</div>
---
Используй .dockerignore, чтобы не копировать ненужные файлы.

Храни свои образы на Docker Hub или GitHub Container Registry.

Проверяй логи, если что-то пошло не так:

docker logs имя_контейнера

Можно быстро зайти в контейнер:

docker exec -it имя_контейнера bash

---

**----------------------------------------------------------**