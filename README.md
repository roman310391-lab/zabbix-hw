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
