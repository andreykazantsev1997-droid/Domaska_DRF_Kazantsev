# DRF + Celery + Docker

Бэкенд-приложение на Django и Django REST Framework

## Быстрый старт (Docker Compose)

### 1. Клонирование репозитория

    git clone <URL_вашего_репозитория>

### 2. Настройка переменных окружения

Создайте файл .env в корне проекта на основе шаблона .env.sample:

    cp .env.sample .env

Заполните переменные в файле .env:

    SECRET_KEY=your_secret_key
    DEBUG=True

    POSTGRES_DB=lms_db
    POSTGRES_USER=postgres
    POSTGRES_PASSWORD=postgres
    DB_HOST=db
    DB_PORT=5432

    CELERY_BROKER_URL=redis://redis:6379/0
    CELERY_RESULT_BACKEND=redis://redis:6379/0

    STRIPE_API_KEY=your_stripe_api_key

### 3. Сборка и запуск контейнеров

    docker compose up -d --build

При запуске автоматически поднимутся 5 сервисов:
- db — база данных PostgreSQL 16
- redis — брокер сообщений для Celery
- web — Django-приложение (применяет миграции и запускает сервер на порту 8000)
- celery — воркер для выполнения фоновых задач
- celery_beat — планировщик периодических задач

## Проверка работы и основные эндпоинты

После запуска приложение доступно по адресу http://localhost:8000:

## Полезные команды для управления

- Проверить статус контейнеров:
  docker compose ps

- Посмотреть логи сервисов:
  docker compose logs -f web celery celery_beat

- Создать суперпользователя Django:
  docker compose exec web python manage.py createsuperuser

- Остановить и удалить контейнеры:
  docker compose down
