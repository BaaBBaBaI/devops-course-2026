# Документация настройки сервера devops-vm

## 8. Веб-сервер

- **Устанавливаемый пакет**: `nginx` (`sudo apt update && sudo apt install -y nginx`, служба `nginx` активна).
- **Путь к конфигурации ресурса**: `/etc/nginx/sites-available/devops-site` (символическая ссылка в `/etc/nginx/sites-enabled/devops-site`, файл `default` отключён).
- **Каталог ресурса**: `/var/www/devops-site`, владелец `devops:devops`, права каталогов `755`, файлов `644`.
- **Сертификат и закрытый ключ TLS**:
  - Сертификат: `/etc/ssl/certs/devops.crt` (владелец `root:root`, права `644`, срок `365` дней, `SAN=DNS:devops.local`).
  - Закрытый ключ: `/etc/ssl/private/devops.key` (владелец `root:root`, права `600`).
- **Команда формирования сертификата**:
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/devops.key \
  -out /etc/ssl/certs/devops.crt \
  -subj "/CN=devops.local" \
  -addext "subjectAltName=DNS:devops.local"
```

## 9. Контейнеризация

- **Способ установки Docker Engine**: установка официальных пакетов Docker Engine из репозитория download.docker.com (`docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`). Дистрибутивный пакет `docker.io` исключён.
- **Версия Docker**: Docker Engine Community, Docker Compose v2.
- **Пользователи**: учётная запись `devops` добавлена в группу `docker` (доступ без `sudo`).
- **Расположение проекта на сервере**: `/home/devops/app` (приложение на Flask, Gunicorn, Dockerfile, docker-compose.yml).
- **Конфигурация окружения (.env)**: расположен в `/home/devops/app/.env` с правами доступа `600` (чтение/запись только пользователю devops). Исключён из git (`.gitignore`) и rsync (`--exclude=.env`).
- **Сетевая публикация портов**: порт веб-приложения привязан исключительно к петлевому интерфейсу хоста `127.0.0.1:5000:5000`; порт PostgreSQL `5432` не опубликован наружу и доступен только внутри сети `backend`.
- **Именованные тома**: `db_data` смонтирован в каталог `/var/lib/postgresql/data` контейнера базы данных для персистентного хранения данных между перезапусками Compose.
- **Обратный прокси-сервер**: Nginx (`/etc/nginx/sites-available/devops-site`) терминирует HTTPS на порту 443 и проксирует запросы `/app/` на `http://127.0.0.1:5000/`.

## 10. Ansible

- **Расположение проекта**: каталог `ansible/` в репозитории `devops-course-2026` (внутри файловой системы WSL `~/devops-course-2026/ansible`).
- **Управляющий узел**: Windows WSL (Ubuntu) с установленными `ansible`, `sshpass`, `curl` и коллекциями `ansible.posix`, `community.docker`, `community.general`.
- **Управляемый узел**: виртуальная машина `devops-vm` (`10.64.212.5`, Ubuntu Server amd64).
- **Inventory**:
  - `inventory/bootstrap.ini` — первичный запуск (учётная запись `temaven`, подключение по паролю).
  - `inventory/prod.ini` — последующие неинтерактивные запуски (учётная запись `devops`, SSH-ключ `~/.ssh/devops_vm`).
- **Роли и ответственность**:
  - `base` — проверка платформы, установка базовых пакетов и зависимостей (`python3-debian`, `python3-requests`), подключение официального репозитория Docker и установка Docker Engine.
  - `ssh` — создание пользователя `devops`, установка публичного SSH-ключа, настройка `NOPASSWD:ALL` в `/etc/sudoers.d/devops`, hardening SSH (`/etc/ssh/sshd_config.d/00-ansible-hardening.conf`), настройка UFW (`22/tcp`, `80/tcp`, входящая политика `deny`).
  - `nginx` — установка Nginx, шаблон reverse proxy (`devops-ci-app.conf.j2`), отключение `default`, включение сайта и проверка `nginx -t` перед перезагрузкой.
  - `app` — добавление `devops` в группу `docker`, загрузка образа по SHA, запуск контейнера с публикацией на `127.0.0.1:5000:5000`, проверка `/health`.
- **Развёртываемое приложение**:
  - Образ GHCR: `ghcr.io/baabbabai/devops-ci-app`
  - Полный SHA (`app_tag` в `group_vars/all.yml`): `69d9b5c1f7a5f74f8af175aca6af25bcb2a919b3`
  - Порт контейнера: `127.0.0.1:5000` → `5000` (доступ извне через Nginx на порту `80`)
  - Health endpoint: `/health` (`{"status":"ok"}`)
- **Команды управления**:
  - Первичный запуск: `ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass`
  - Повторный запуск (prod): `ansible-playbook site.yml`
  - Read-only аудит: `ansible-playbook verify.yml`
