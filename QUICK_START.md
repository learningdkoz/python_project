# Быстрый старт

Минимальное руководство для запуска системы обработки звонков за 5 минут.

## Предварительные требования

- Python 3.10+
- Node.js 18+
- PostgreSQL 14+
- Redis 6+
- ffmpeg (для обработки аудио)

## Шаг 1: Клонирование и установка

```bash
# Клонируйте репозиторий (если используете git)
git clone <repository-url>
cd call-system

# Или распакуйте ZIP файл
unzip call-system.zip
cd call-system
```

## Шаг 2: Backend

```bash
# Перейдите в директорию backend
cd backend

# Создайте виртуальное окружение
python -m venv venv
source venv/bin/activate  # Linux/Mac
# или
venv\Scripts\activate  # Windows

# Установите зависимости
pip install -r requirements.txt

# Скачайте языковые модели spaCy
python -m spacy download ru_core_news_sm
python -m spacy download en_core_web_sm

# Настройте переменные окружения
cp .env.example .env
# Отредактируйте .env файл (минимально нужен SECRET_KEY)

# Запустите PostgreSQL и Redis
docker-compose up -d db redis

# Примените миграции
python manage.py migrate

# Создайте суперпользователя
python manage.py createsuperuser
```

## Шаг 3: Запуск Backend сервисов

Откройте 3 терминала:

**Терминал 1: Django сервер**
```bash
cd backend
source venv/bin/activate
python manage.py runserver
```

**Терминал 2: Celery worker**
```bash
cd backend
source venv/bin/activate
celery -A call_system worker -l info
```

**Терминал 3: Telegram бот (опционально)**
```bash
cd backend
source venv/bin/activate
# Сначала добавьте TELEGRAM_BOT_TOKEN в .env
python manage_bot.py
```

## Шаг 4: Frontend

Откройте новый терминал:

```bash
# Установите зависимости
npm install

# Настройте переменные окружения
cp .env.local.example .env.local
# По умолчанию настроено на localhost:8000

# Запустите сервер разработки
npm run dev
```

## Шаг 5: Первый звонок

1. Откройте браузер: http://localhost:3000
2. Зарегистрируйтесь или войдите
3. Перейдите в раздел "Загрузить звонок"
4. Выберите аудио файл (MP3, WAV, M4A)
5. Нажмите "Загрузить"
6. Наблюдайте за прогрессом в реальном времени
7. Просмотрите результаты транскрипции и анализа

## Проверка работоспособности

### Backend API
```bash
curl http://localhost:8000/api/health/
```

### Swagger документация
Откройте: http://localhost:8000/api/docs/

### Frontend
Откройте: http://localhost:3000

### Admin панель Django
Откройте: http://localhost:8000/admin/

## Быстрые команды

### Остановка всех сервисов
```bash
# Backend
cd backend
docker-compose down

# Frontend (Ctrl+C в терминале npm run dev)

# Деактивация venv
deactivate
```

### Очистка данных
```bash
cd backend
python manage.py flush
```

### Просмотр логов
```bash
# Django
tail -f backend/logs/django.log

# Celery
tail -f backend/logs/celery.log
```

## Решение проблем

### Ошибка подключения к БД
```bash
# Проверьте, запущен ли PostgreSQL
docker-compose ps

# Перезапустите
docker-compose restart db
```

### Ошибка подключения к Redis
```bash
# Проверьте Redis
docker-compose ps

# Перезапустите
docker-compose restart redis
```

### Ошибка установки пакетов Python
```bash
# Обновите pip
pip install --upgrade pip

# Установите системные зависимости (Ubuntu/Debian)
sudo apt-get install python3-dev libpq-dev ffmpeg

# MacOS
brew install postgresql ffmpeg
```

### Ошибка загрузки Whisper модели
```bash
# Whisper загружается автоматически при первом использовании
# Убедитесь, что есть интернет и достаточно места на диске
# Модель 'base' занимает ~150MB
```

## Следующие шаги

1. Прочитайте [README.md](README.md) для полной документации
2. Изучите [API_DOCS.md](backend/API_DOCS.md) для работы с API
3. Настройте [Telegram бота](backend/TELEGRAM_BOT.md)
4. Ознакомьтесь с [DEPLOYMENT.md](DEPLOYMENT.md) для продакшн развертывания

## Полезные ссылки

- Swagger UI: http://localhost:8000/api/docs/
- Django Admin: http://localhost:8000/admin/
- Frontend: http://localhost:3000
- WebSocket: ws://localhost:8000/ws/

Готово! Система запущена и готова к использованию.
