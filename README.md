# Kittygram

Приложение для публикации фотографий и описаний котов. React обслуживается
через Nginx, API работает на Django REST Framework, данные хранятся в PostgreSQL.

## Запуск

1. Скопируйте `.env.example` в `.env` и задайте свои пароль базы и ключ Django.
2. Выполните `docker compose up --build -d`.
3. Откройте http://localhost:9000/. Админка доступна по пути `/admin/`.
4. Для создания администратора выполните
   `docker compose exec backend python manage.py createsuperuser`.

## Публикация и сервер

GitHub Actions проверяет Django и React. После успешных тестов в ветке
`main` workflow публикует три образа в Docker Hub под именем `cactusssd`.
Для публикации нужен секрет репозитория `DOCKER_PASSWORD` с правом записи
в Docker Hub.

На сервере настройте файл `~/kittygram/.env`. Включите доверие к заголовку
протокола через `DJANGO_TRUST_PROXY=true`, когда доступ к контейнеру
ограничен доверенным Nginx с TLS. Укажите домен в `DJANGO_ALLOWED_HOSTS`.
Внешний Nginx должен передавать `Host`, `X-Forwarded-For` и
`X-Forwarded-Proto` и проксировать Kittygram на `127.0.0.1:9000`.
Оставьте отдельный виртуальный хост для Taski.

Для деплоя через Actions задайте переменные `DEPLOY_ENABLED=true`,
`DEPLOY_HOST` и `DEPLOY_USER`, а также секреты `DEPLOY_SSH_KEY` и
`DEPLOY_KNOWN_HOSTS`. Ключ сервера нужно сверить отдельно до настройки
автоматического подключения. Для уведомлений задайте
`TELEGRAM_ENABLED=true`, `TELEGRAM_TOKEN` и `TELEGRAM_CHAT_ID`.

Для ручного запуска опубликованных образов выполните
`docker compose -f docker-compose.production.yml up -d`.
