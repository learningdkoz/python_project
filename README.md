# Call Transcription System - Full Stack

Полнофункциональная система обработки звонков с автоматической транскрипцией речи, интеллектуальным анализом и интеграцией с Telegram.

## Технологии

### Backend
- Django 5.0 + Django REST Framework
- PostgreSQL (база данных)
- Redis (кэш и очереди)
- Celery (асинхронная обработка)
- Django Channels (WebSocket)
- Whisper AI (транскрипция)
- spaCy (NLP анализ)
- aiogram (Telegram бот)

### Frontend
- Next.js 15 (React)
- TypeScript
- Tailwind CSS v4
- shadcn/ui (компоненты)
- Recharts (графики)
- WebSocket (real-time обновления)

## Установка и запуск

### Backend

1. Перейдите в директорию backend:
```bash
cd backend
```

2. Создайте виртуальное окружение:
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

3. Установите зависимости:
```bash
pip install -r requirements.txt
python -m spacy download ru_core_news_sm
python -m spacy download en_core_web_sm
```

4. Настройте переменные окружения:
```bash
cp .env.example .env
# Отредактируйте .env файл
```

5. Запустите PostgreSQL и Redis (через Docker):
```bash
docker-compose up -d db redis
```

6. Примените миграции:
```bash
python manage.py makemigrations
python manage.py migrate
```

7. Создайте суперпользователя:
```bash
python manage.py createsuperuser
```

8. Запустите сервер разработки:
```bash
# Terminal 1: Django сервер
python manage.py runserver

# Terminal 2: Celery worker
celery -A call_system worker -l info

# Terminal 3: Telegram бот
python manage_bot.py
```

### Frontend

1. Установите зависимости:
```bash
npm install
```

2. Настройте переменные окружения:
```bash
cp .env.local.example .env.local
```

3. Запустите сервер разработки:
```bash
npm run dev
```

4. Откройте браузер: http://localhost:3000

## Использование

### Веб-интерфейс

1. Зарегистрируйтесь или войдите в систему
2. Загрузите аудио файл через интерфейс
3. Отслеживайте прогресс транскрипции в реальном времени
4. Просматривайте результаты анализа и статистику

### Telegram бот

1. Найдите вашего бота в Telegram
2. Отправьте команду `/start`
3. Отправьте голосовое сообщение
4. Получите уведомление о готовности транскрипции
5. Используйте команды для просмотра звонков и статистики

### API документация

После запуска backend доступна по адресу:
- Swagger UI: http://localhost:8000/api/docs/
- OpenAPI Schema: http://localhost:8000/api/schema/

## Архитектура

```
project/
├── backend/              # Django backend
│   ├── call_system/      # Главный модуль проекта
│   ├── users/            # Модуль пользователей
│   ├── calls/            # Модуль звонков и транскрипции
│   ├── analytics/        # Модуль аналитики
│   └── telegram_bot/     # Telegram бот
├── app/                  # Next.js frontend (страницы)
├── components/           # React компоненты
└── lib/                  # Утилиты и API клиент
```

## Особенности

- ✅ Автоматическая транскрипция через Whisper AI
- ✅ Real-time обновления через WebSocket
- ✅ NLP анализ с выделением ключевых слов
- ✅ Определение категории и тональности
- ✅ Telegram бот с полным функционалом
- ✅ Визуализация статистики и аналитики
- ✅ Поиск по транскрипциям
- ✅ Поддержка русского и английского языков
- ✅ Swagger документация API
- ✅ Адаптивный веб-интерфейс

## Лицензия

MIT
