# Домашнее задание к занятию «Система мониторинга Zabbix»

**Студент:** Роман Кузнецов

---

## Задание 1. Установка Zabbix Server с веб-интерфейсом

Установлены PostgreSQL 17 и Zabbix 8.0 LTS (Server, Frontend, Agent) на ОС Debian 13 (Trixie) с веб-сервером Apache.

### Использованные команды (хост `netology2` — Zabbix Server)

```bash
# Установка PostgreSQL
apt update && apt install -y postgresql

# Подключение репозитория Zabbix 8.0 для Debian 13 (с официального конфигуратора [zabbix.com/download](https://zabbix.com/download))
wget [https://repo.zabbix.com/zabbix/8.0/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_8.0+debian13_all.deb](https://repo.zabbix.com/zabbix/8.0/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_8.0+debian13_all.deb)
dpkg -i zabbix-release_latest_8.0+debian13_all.deb
apt update

# Установка Zabbix Server, веб-интерфейса и агента
apt install -y zabbix-server-pgsql zabbix-frontend-php php8.4-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent

# Создание пользователя и базы данных PostgreSQL
su - postgres -c "createuser --pwprompt zabbix"
su - postgres -c "createdb -O zabbix zabbix"

# Импорт начальной схемы БД
zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

# В /etc/zabbix/zabbix_server.conf указан параметр DBPassword=<пароль>

# Запуск и добавление служб в автозагрузку
systemctl restart zabbix-server zabbix-agent apache2
systemctl enable zabbix-server zabbix-agent apache2

---

Задание 2. Установка Zabbix Agent на два хоста
Хост 1 (Zabbix server / netology2, Debian 13): агент установлен вместе с сервером (127.0.0.1:10050).
Хост 2 (roman-mail, Ubuntu 24.04 Noble): агент установлен отдельно, хосты связаны по внутренней сети VirtualBox (enp0s8: сервер 192.168.56.10, агент 192.168.56.20).
Использованные команды
Настройка внутренней сети (enp0s8):
# На Zabbix Server (netology2)
su -c "ip link set enp0s8 up && ip addr add 192.168.56.10/24 dev enp0s8"

# На втором хосте (roman-mail)
sudo ip link set enp0s8 up && sudo ip addr add 192.168.56.20/24 dev enp0s8
ping -c 3 192.168.56.10
Установка и настройка Zabbix Agent на Ubuntu 24.04 (roman-mail):

wget [https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_8.0+ubuntu24.04_all.deb](https://repo.zabbix.com/zabbix/8.0/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_8.0+ubuntu24.04_all.deb)
sudo dpkg -i zabbix-release_latest_8.0+ubuntu24.04_all.deb
sudo apt update
sudo apt install -y zabbix-agent

# Разрешаем подключения от Zabbix Server
sudo sed -i 's/^Server=127.0.0.1/Server=192.168.56.10/' /etc/zabbix/zabbix_agentd.conf
sudo sed -i 's/^ServerActive=127.0.0.1/ServerActive=192.168.56.10/' /etc/zabbix/zabbix_agentd.conf

# Перезапуск и проверка
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent
sudo systemctl status zabbix-agent --no-pager
sudo tail -n 20 /var/log/zabbix/zabbix_agentd.log

Панель управления Zabbix
<img width="1679" height="976" alt="Screenshot_62" src="https://github.com/user-attachments/assets/85adcd8b-4a24-41e3-828a-71a119913543" />
Список хостов Zabbix
<img width="1679" height="932" alt="Screenshot_75" src="https://github.com/user-attachments/assets/04ad6acf-e318-4124-b4c4-dda3a1396fde" />
Лог Zabbix Agent
<img width="1138" height="1010" alt="Screenshot_73" src="https://github.com/user-attachments/assets/a5e18535-426e-456d-a535-0cb10974e959" />
Последние данные Zabbix
<img width="1679" height="972" alt="Screenshot_76" src="https://github.com/user-attachments/assets/7965f360-2b76-4dfa-b619-cdd6c7e4ac61" />
<img width="1651" height="976" alt="Screenshot_81" src="https://github.com/user-attachments/assets/e158d092-af93-40c7-b2c0-70e67affc450" />
