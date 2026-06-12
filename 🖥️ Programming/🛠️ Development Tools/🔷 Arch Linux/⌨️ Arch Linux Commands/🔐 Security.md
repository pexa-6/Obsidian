Связано с [[🗺️ Arch Linux Navigation.canvas|🗺️ Arch Linux Navigation]]

**После `sudo pacman -Syu` надо писать:**

**`sudo aide --update`**

**`sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz`**

<div align="center">  
<h2>🔐 Security & Firewall</h2> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h3>🛡 1. Firewall — контроль входящих соединений</h3> 
</div>
---
**Что это:**
По умолчанию Arch ничего не блокирует.  
Если у тебя открыт порт — к нему можно подключиться.

*Самый простой вариант — `ufw`.*

---

<div align="center">  
<h4>📦 Установка</h4> 
</div>
---
``` bash
sudo pacman -S ufw
```

---

<div align="center">  
<h4>🚀 Включить firewall</h4> 
</div>
---
``` bash
sudo systemctl enable --now ufw
```

---

<div align="center">  
<h4>🔒 Включить правила по умолчанию</h4> 
</div>
---
``` bash
sudo ufw default deny incoming  
sudo ufw default allow outgoing
```

**📌 Что это делает:**

- блокирует все входящие подключения
    
- разрешает исходящие

*Это безопасная базовая конфигурация.*

---

<div align="center">  
<h4>🌐 Открыть конкретный порт</h4> 
</div>
---
``` bash
sudo ufw allow 22
```

**📌 Используется:**

- если нужен SSH
    
- если поднимаешь сервер

---

<div align="center">  
<h4>📋 Проверить статус</h4> 
</div>
---
``` bash
sudo ufw status verbose
```

---

<div align="center">  
<h3>🔑 2. SSH безопасность</h3> 
</div>
---
**Что это:**
Если у тебя установлен `openssh` и включён `sshd` он потенциальная точка входа.

---

<div align="center">  
<h4>📂 Конфиг SSH</h4> 
</div>
---
**Файл:**

``` bash
/etc/ssh/sshd_config
```

---

<div align="center">  
<h4>🛑 Отключить вход под root</h4> 
</div>
---
**Найти строку:**

``` bash
PermitRootLogin yes
```

**Изменить на:**

``` bash
PermitRootLogin no
```

**📌 Почему:**  
root — первая цель перебора паролей.

---

<div align="center">  
<h4>🔐 Отключить вход по паролю (рекомендуется)</h4> 
</div>
---
``` bash
PasswordAuthentication no
```

**📌 Используется:**

- если настроены SSH-ключи
    
- защищает от brute-force

**После изменений:**

``` bash
sudo systemctl restart sshd
```

---

<div align="center">  
<h3>👤 3. sudo безопасность</h3> 
</div>
---
**Проверка файла:**

``` bash
sudo visudo
```

**Найти строку:**

``` bash
%wheel ALL=(ALL:ALL) ALL
```

*Убедиться что она раскомментирована.*

---

<div align="center">  
<h4>🔒 Таймаут sudo</h4> 
</div>
---
**Можно изменить время действия sudo-сессии:**

``` bash
Defaults timestamp_timeout=5
```

*5 минут — нормальный баланс.*

---

<div align="center">  
<h3>📦 4. Обновления системы</h3> 
</div>
---
**В Arch обновления = безопасность.**

``` bash
sudo pacman -Syu
```

**📌 Используется:**

- регулярно
    
- не откладывать на месяцы

*Arch не любит “я обновлю потом”.*

---

<div align="center">  
<h3>🧠 5. Проверка открытых портов</h3> 
</div>
---
``` bash
ss -tuln
```

**📌 Используется:**

- проверить какие порты слушают
    
- убедиться что лишнего ничего не открыто

---

<div align="center">  
<h3>🔎 6. Проверка запущенных служб</h3> 
</div>
---
``` bash
systemctl list-units --type=service
```

**📌 Используется:**

- найти ненужные сервисы
    
- отключить лишнее

---

<div align="center">  
<h3>🧱 7. Fail2Ban (защита от brute-force</h3> 
</div>
---
**Если сервер доступен из интернета — стоит установить.**

---

<div align="center">  
<h4>📦 Установка</h4> 
</div>
---
``` bash
sudo pacman -S fail2ban
```

---

<div align="center">  
<h4>🚀 Включить</h4> 
</div>
---
``` bash
sudo systemctl enable --now fail2ban
```

**📌 Что делает:**  
Блокирует IP после нескольких неудачных попыток входа.

---

<div align="center">  
<h3>🔍 8. Проверка целостности файлов (AIDE — базово)</h3> 
</div>
---
``` bash
sudo pacman -S aide
```

*Используется на серверах для отслеживания изменений системных файлов.*

---

**----------------------------------------------------------**