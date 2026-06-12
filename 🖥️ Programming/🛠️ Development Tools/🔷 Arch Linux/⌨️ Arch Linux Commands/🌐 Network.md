Связано с [[🗺️ Arch Linux Navigation.canvas|🗺️ Arch Linux Navigation]]

<div align="center">  
<h2>🌐 Arch Network Management</h2> 
</div>
**----------------------------------------------------------**

<div align="center">  
<h3>🌐 1. Просмотр сетевых интерфейсов</h3> 
</div>
---
``` bash
ip addr show  
ip link
```

| **Команда** |    **Значение**     |
| :---------: | :-----------------: |
|   ip addr   | Показать IP адреса  |
|   ip link   | Показать интерфейсы |
|             |                     |

---

<div align="center">  
<h3>🔌 2. Ethernet (проводная сеть)</h3> 
</div>
---
**Проверка статуса:**

``` bash
ip link
```

**Включить интерфейс:**

``` bash
sudo ip link set enp3s0 up
```

*💡 Обычно NetworkManager делает это автоматически.*

---

<div align="center">  
<h3>📡 3. Wi-Fi через iwctl (iwd)</h3> 
</div>
---
**Запуск:**

``` bash
iwctl
```

**Внутри iwctl:**

``` bash
device list  
station wlan0 scan  
station wlan0 get-networks  
station wlan0 connect WIFI_NAME
```

---

<div align="center">  
<h3>🖥 4. NetworkManager (рекомендуется для Desktop)</h3> 
</div>
---
**правление**:

``` bash
sudo systemctl enable NetworkManager  
sudo systemctl start NetworkManager
```

**CLI управление:**

``` bash
nmcli device status  
nmcli device wifi list  
nmcli device wifi connect "SSID" password "PASSWORD"
```

---

<div align="center">  
<h3>📶 5. Проверка подключения</h3> 
</div>
---
``` bash
ping archlinux.org
```

---

<div align="center">  
<h3>🔐 6. SSH</h3> 
</div>
---
``` bash
ssh user@host
```

**Установить сервер:**

``` bash
sudo pacman -S openssh  
sudo systemctl enable sshd  
sudo systemctl start sshd
```

---

<div align="center">  
<h3>🔥 7. Firewall</h3> 
</div>
---
**UFW (простой вариант):**

``` bash
sudo pacman -S ufw  
sudo ufw enable  
sudo ufw status
```

---

**----------------------------------------------------------**