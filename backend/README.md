# Call Transcription System - Backend

## Описание
Backend часть системы обработки звонков с транскрипцией и интеллектуальным анализом.

## Технологии
- Django 5.0
- Django REST Framework
- PostgreSQL
- Redis
- Celery
- Django Channels (WebSocket)
- Whisper (транскрипция)
- spaCy (NLP анализ)

## Установка

### Локальная установка

1. Создайте виртуальное окружение:
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

2. Установите зависимости:
```bash
pip install -r requirements.txt
python -m spacy download ru_core_news_sm
python -m spacy download en_core_web_sm
```

3. Настройте переменные окружения:
```bash
cp .env.example .env
# Отредактируйте .env файл
```

4. Примените миграции:
```bash
python manage.py makemigrations
python manage.py migrate
```

5. Создайте суперпользователя:
```bash
python manage.py createsuperuser
```

6. Запустите сервер:
```bash
python manage.py runserver
```

### Docker установка

```bash
docker-compose up --build
```

## Структура проекта

```
backend/
├── call_system/         # Главный модуль проекта
│   ├── settings.py      # Настройки Django
│   ├── urls.py          # URL маршруты
│   ├── asgi.py          # ASGI конфигурация
│   └── celery.py        # Celery конфигурация
├── users/               # Модуль пользователей
│   ├── models.py        # Модели User
│   └── admin.py         # Админ панель
├── calls/               # Модуль звонков
│   ├── models.py        # Модели Call, Transcription, Analysis
│   └── admin.py         # Админ панель
├── analytics/           # Модуль аналитики
│   ├── models.py        # Модели отчетов и статистики
│   └── admin.py         # Админ панель
├── manage.py            # Django CLI
└── requirements.txt     # Python зависимости
```

## API Документация

После запуска сервера документация доступна по адресу:
- Swagger UI: http://localhost:8000/api/docs/
- OpenAPI Schema: http://localhost:8000/api/schema/

## Команды для разработки

```bash
# Применить миграции
python manage.py migrate

# Создать миграции
python manage.py makemigrations

# Запустить Celery worker
celery -A call_system worker -l info

# Запустить Celery beat (планировщик)
celery -A call_system beat -l info
