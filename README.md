# Развёртывание WordPress с помощью собственных ролей Ansible

## Описание проекта

Проект автоматизирует развёртывание WordPress в LAMP-окружении на чистом сервере Debian 12.

Используются четыре собственные роли Ansible:

- `apache` — установка Apache2, запуск службы и включение модуля rewrite.
- `mysql` — установка MariaDB, создание базы данных и пользователя WordPress.
- `php` — установка PHP 8.2 и необходимых расширений.
- `wordpress` — установка WP-CLI, скачивание и настройка WordPress, создание сайта и настройка Apache VirtualHost.

## Тестовое окружение

- Управляющий узел: Ubuntu WSL2, Ansible Core 2.20.1.
- Управляемый узел: Debian 12 в VirtualBox.
- Создание виртуальной машины: Vagrant.
- IP-адрес тестового сервера: `192.168.56.23`.
- Пользователь SSH: `vagrant`.
- Веб-сервер: Apache2.
- СУБД: MariaDB.
- PHP: 8.2.

## Последовательность развёртывания

**1. Подготовить чистую виртуальную машину Debian 12.**

Убедиться, что машина доступна по сети и на ней работают SSH и Python 3.

**2. Подготовить управляющий узел.**

Установить Ansible и получить проект из Git-репозитория.

Перейти в каталог проекта:

```bash
cd ~/ansible-wordpress-roles
```

**3. Настроить SSH-доступ.**

Подготовить приватный SSH-ключ для управляемого Debian-хоста. Установить права на файл:

```bash
chmod 600 ~/.ssh/wordpress-roles-key
```

**4. Указать адрес сервера.**

В `inventory.yml` изменить параметры `ansible_host`, `ansible_user` и `ansible_ssh_private_key_file` в соответствии со своим окружением.

В `roles/wordpress/defaults/main.yml` установить корректные значения `wordpress_site_url` и `wordpress_server_name`.

**5. Установить коллекции Ansible.**

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

**6. Создать пароли базы данных и администратора WordPress.**

```bash
umask 077
openssl rand -hex 20 > .wordpress_db_password
openssl rand -hex 20 > .wordpress_admin_password
```

Пароли хранятся локально и не публикуются в Git.

**7. Проверить SSH-соединение через Ansible.**

```bash
ansible wordpress -m ping
ansible wordpress -b -m command -a "whoami"
```

Ожидаются ответы `pong` и `root`.

**8. Проверить синтаксис сценария.**

```bash
ansible-playbook -i inventory.yml playbook.yml --syntax-check
```

**9. Выполнить развёртывание с сохранением лога.**

```bash
mkdir -p logs
set -o pipefail
ansible-playbook -i inventory.yml playbook.yml 2>&1 | tee logs/deployment.log
```

Примечание: повышение привилегий настроено параметром `become: true` внутри `playbook.yml`.

**10. Проверить сайт.**

Открыть в браузере:

- Сайт: `http://192.168.56.23`
- Панель управления: `http://192.168.56.23/wp-admin`

Учётная запись администратора: `wpadmin`. Пароль хранится в файле `.wordpress_admin_password`.

**11. Проверить идемпотентность.**

Повторно выполнить сценарий:

```bash
ansible-playbook -i inventory.yml playbook.yml 2>&1 | tee logs/idempotency.log
```

Убедиться, что `failed=0` и `changed=0`.

## Результаты тестирования

Первичное развёртывание завершилось успешно:

`ok=21 changed=11 unreachable=0 failed=0`

Повторный запуск после обновления коллекции MariaDB:

`ok=19 changed=0 unreachable=0 failed=0 skipped=1`

WordPress доступен через браузер, вход в административную панель проверен.

## Безопасность

Приватные SSH-ключи, пароли базы данных и администратора WordPress не должны попадать в публичный Git-репозиторий.

Проект предназначен для учебного лабораторного окружения. Для публичного сервера дополнительно необходимы HTTPS, управление секретами и усиление безопасности.
