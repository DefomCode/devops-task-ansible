# Автоматизация базовой безопасности и мониторинга сервера (Ansible)

Плейбук для базового харднинга чистой Ubuntu (20.04/22.04), развертывания node_exporter и деплоя защищенных конфигурационных файлов.

---

## Архитектура решения и выполненные требования

### Часть A — Базовая конфигурация (Безопасность)
* **Пользователь ops:** Создается пользователь, добавляется в группу sudo. Настроен беспарольный доступ (NOPASSWD) с валидацией через visudo. Автоматически импортируется публичный SSH-ключ.
* **SSH Hardening:** Запрещен вход по паролям (PasswordAuthentication no), запрещен root-login (PermitRootLogin no), доступ ограничен только для пользователя ops (AllowUsers ops). Изменения валидируются через sshd -t перед перезапуском службы.
* **Firewall (UFW):** Межсетевой экран переведен в режим deny по умолчанию для входящего трафика. Открыт только порт 22/tcp.
* **Базовые пакеты:** Автоматически устанавливаются fail2ban, auditd, curl и jq.
* **Идемпотентность:** Повторные запуски на уже настроенном сервере гарантируют статус changed=0.

### Часть B — Мониторинг (Node Exporter)
* Выполнено скачивание и установка бинарного релиза node_exporter.
* Создан системный юнит systemd (запуск от пользователя nobody).
* **Ограничение доступа:** Порт метрик 9100/tcp ограничен правилом фаервола только для доверенного IP (задается через переменную monitoring_allowed_source_ip, по умолчанию 127.0.0.1).

### Часть C — Управление секретами (Vault)
* Секретный ключ APP_TOKEN вынесен в group_vars/all/vault.yml и зашифрован через ansible-vault.
* Конфигурация приложения деплоится на базе Jinja2-шаблона.
* На файл /etc/example-app/config.env выставляются права: владелец root:root, маска 0600.

### Автоматическая проверка (Health Check)
* В конец сценария интегрирован хелсчек: модуль uri проверяет доступность эндпоинта http://localhost:9100/metrics. Конструкция failed_when остановит выполнение, если агент вернет код ответа, отличный от 200.

---

## Инструкция по запуску

### 1. Подготовка
В файле inventory.ini укажите IP-адрес целевого сервера и имя первичного пользователя:

[servers]
target_host ansible_host=IP_ВАШЕГО_СЕРВЕРА ansible_user=root

### 2. Запуск сценария
Для развертывания конфигурации выполните команду:

ansible-playbook site.yml --ask-vault-pass

### 3. Dry-Run симуляция (Проверка синтаксиса)
ansible-playbook site.yml --syntax-check

---

## Инструкция по валидации результатов

После успешного выполнения подключитесь к серверу (ssh ops@IP_СЕРВЕРА) и выполните следующие проверки:

1. Проверка SSH Hardening:
sudo sshd -T | grep -E "passwordauthentication|permitrootlogin|allowusers"

Ожидаемый результат:
* passwordauthentication no
* permitrootlogin no
* allowusers ops

2. Проверка состояния Firewall (UFW):
sudo ufw status verbose

Ожидается: Status: active, Default: deny (incoming), порт 22 открыт, порт 9100 разрешен только для указанного IP.

3. Проверка работы Node Exporter:
systemctl status node_exporter
curl -I http://localhost:9100/metrics

4. Проверка прав на секреты:
ls -l /etc/example-app/config.env
# Ожидается: -rw------- 1 root root

sudo cat /etc/example-app/config.env
# Ожидается расшифрованное значение токена из Vault.
