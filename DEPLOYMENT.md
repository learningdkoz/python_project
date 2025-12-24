# Руководство по развертыванию

## Производственное развертывание

### Требования

- Python 3.11+
- Node.js 18+
- PostgreSQL 14+
- Redis 7+
- Nginx (опционально)

### Backend развертывание

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd call-system
```

2. Настройте виртуальное окружение:
```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

3. Настройте переменные окружения:
```bash
cp .env.example .env
# Отредактируйте .env файл с продакшн настройками
```

4. Примените миграции:
```bash
python manage.py migrate
python manage.py collectstatic --noinput
```

5. Создайте суперпользователя:
```bash
python manage.py createsuperuser
```

6. Настройте systemd сервисы:

```ini
# /etc/systemd/system/call-system.service
[Unit]
Description=Call System Django
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/path/to/backend
Environment="PATH=/path/to/venv/bin"
ExecStart=/path/to/venv/bin/daphne -b 0.0.0.0 -p 8000 call_system.asgi:application
Restart=always

[Install]
WantedBy=multi-user.target
```

```ini
# /etc/systemd/system/call-system-celery.service
[Unit]
Description=Call System Celery Worker
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/path/to/backend
Environment="PATH=/path/to/venv/bin"
ExecStart=/path/to/venv/bin/celery -A call_system worker -l info
Restart=always

[Install]
WantedBy=multi-user.target
```

7. Запустите сервисы:
```bash
sudo systemctl enable call-system call-system-celery
sudo systemctl start call-system call-system-celery
```

### Frontend развертывание

1. Установите зависимости:
```bash
cd frontend
npm install
```

2. Настройте переменные окружения:
```bash
cp .env.local.example .env.local
# Отредактируйте с продакшн URL
```

3. Соберите проект:
```bash
npm run build
```

4. Запустите в продакшн режиме:
```bash
npm start
```

### Nginx конфигурация

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location /api/ {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /ws/ {
        proxy_pass http://localhost:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
    }
}
```

### Docker развертывание

```bash
# Запуск всей системы через Docker Compose
docker-compose -f docker-compose.prod.yml up -d
```

## Мониторинг

- Django Admin: http://yourdomain.com/admin/
- API Docs: http://yourdomain.com/api/docs/
- Логи: `/var/log/call-system/`

## Бэкапы

```bash
# Бэкап базы данных
pg_dump call_system_db > backup_$(date +%Y%m%d).sql

# Бэкап медиа файлов
tar -czf media_backup_$(date +%Y%m%d).tar.gz backend/media/
