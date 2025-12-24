# API Документация

Полная документация REST API системы обработки звонков с транскрипцией.

## Базовый URL

```
http://localhost:8000/api
```

## Аутентификация

Система использует JWT токены для аутентификации. После успешного входа вы получаете два токена:
- `access` - токен доступа (действителен 1 час)
- `refresh` - токен обновления (действителен 7 дней)

Все защищенные эндпоинты требуют заголовок:
```
Authorization: Bearer <access_token>
```

## Эндпоинты пользователей

### Регистрация

```http
POST /api/users/register/
Content-Type: application/json

{
  "username": "user123",
  "email": "user@example.com",
  "password": "SecurePass123",
  "password_confirm": "SecurePass123"
}
```

**Ответ:**
```json
{
  "user": {
    "id": 1,
    "username": "user123",
    "email": "user@example.com",
    "telegram_id": null
  },
  "tokens": {
    "access": "eyJ0eXAiOiJKV1QiLCJh...",
    "refresh": "eyJ0eXAiOiJKV1QiLCJh..."
  }
}
```

### Вход

```http
POST /api/users/login/
Content-Type: application/json

{
  "username": "user123",
  "password": "SecurePass123"
}
```

### Получение профиля

```http
GET /api/users/me/
Authorization: Bearer <access_token>
```

### Обновление профиля

```http
PATCH /api/users/me/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "email": "newemail@example.com",
  "notification_enabled": true
}
```

## Эндпоинты звонков

### Загрузка аудио файла

```http
POST /api/calls/calls/upload/
Authorization: Bearer <access_token>
Content-Type: multipart/form-data

audio_file: <file>
language: ru
source: web
```

**Ответ:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "user_name": "user123",
  "duration": 0.0,
  "status": "pending",
  "status_display": "В обработке",
  "language": "ru",
  "source": "web",
  "created_at": "2025-12-22T10:30:00Z",
  "has_transcription": false,
  "has_analysis": false
}
```

### Получение списка звонков

```http
GET /api/calls/calls/?page=1&page_size=20
Authorization: Bearer <access_token>
```

**Параметры:**
- `page` - номер страницы (по умолчанию: 1)
- `page_size` - количество на странице (по умолчанию: 20)
- `status` - фильтр по статусу (pending, processing, completed, failed)
- `language` - фильтр по языку (ru, en)
- `ordering` - сортировка (-created_at, duration)

### Детальная информация о звонке

```http
GET /api/calls/calls/{call_id}/
Authorization: Bearer <access_token>
```

**Ответ:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "user_name": "user123",
  "duration": 125.5,
  "status": "completed",
  "status_display": "Завершен",
  "language": "ru",
  "source": "web",
  "created_at": "2025-12-22T10:30:00Z",
  "has_transcription": true,
  "has_analysis": true,
  "transcription": {
    "text": "Полный текст транскрипции...",
    "confidence": 0.95,
    "segments": [
      {
        "start": 0.0,
        "end": 5.5,
        "text": "Добрый день"
      }
    ]
  },
  "analysis": {
    "category": "support",
    "category_display": "Техподдержка",
    "keywords": ["проблема", "помощь", "решение"],
    "sentiment": "neutral",
    "word_frequency": {
      "проблема": 5,
      "решение": 3
    },
    "summary": "Краткое содержание звонка..."
  }
}
```

### Поиск по звонкам

```http
GET /api/calls/calls/search/?q=текст+поиска&category=sales
Authorization: Bearer <access_token>
```

**Параметры:**
- `q` - текст для поиска в транскрипциях
- `category` - фильтр по категории

### Удаление звонка

```http
DELETE /api/calls/calls/{call_id}/
Authorization: Bearer <access_token>
```

## Эндпоинты аналитики

### Общая статистика

```http
GET /api/analytics/stats/overview/
Authorization: Bearer <access_token>
```

**Ответ:**
```json
{
  "total_calls": 150,
  "completed_calls": 140,
  "pending_calls": 5,
  "failed_calls": 5,
  "recent_calls": 12,
  "total_duration": 18750.5,
  "average_duration": 125.0
}
```

### Статистика по категориям

```http
GET /api/analytics/stats/categories/
Authorization: Bearer <access_token>
```

**Ответ:**
```json
[
  {
    "category": "sales",
    "category_display": "Продажи",
    "count": 45,
    "percentage": 30.0
  },
  {
    "category": "support",
    "category_display": "Техподдержка",
    "count": 60,
    "percentage": 40.0
  }
]
```

### Ежедневная статистика

```http
GET /api/analytics/stats/daily_stats/?days=30
Authorization: Bearer <access_token>
```

**Параметры:**
- `days` - количество дней назад (по умолчанию: 30)

**Ответ:**
```json
[
  {
    "date": "2025-12-22",
    "count": 12,
    "total_duration": 1500.0,
    "average_duration": 125.0
  }
]
```

### Топ ключевых слов

```http
GET /api/analytics/stats/top_keywords/?limit=20
Authorization: Bearer <access_token>
```

**Параметры:**
- `limit` - максимальное количество слов (по умолчанию: 20)

### Генерация отчета

```http
POST /api/analytics/reports/generate/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "start_date": "2025-12-01",
  "end_date": "2025-12-31",
  "format": "pdf"
}
```

**Параметры:**
- `format` - формат отчета (pdf, excel)
- `start_date` - начальная дата
- `end_date` - конечная дата

## WebSocket соединения

### Подключение к обновлениям звонка

```javascript
ws://localhost:8000/ws/calls/{call_id}/?token={access_token}
```

**Сообщения:**
```json
{
  "type": "call_update",
  "data": {
    "status": "processing",
    "progress": 50
  }
}
```

### Подключение к списку звонков

```javascript
ws://localhost:8000/ws/calls/list/?token={access_token}
```

## Коды ошибок

- `200` - Успешный запрос
- `201` - Ресурс создан
- `204` - Ресурс удален
- `400` - Неверные данные запроса
- `401` - Не авторизован
- `403` - Доступ запрещен
- `404` - Ресурс не найден
- `500` - Внутренняя ошибка сервера

## Примеры использования

### Python

```python
import requests

# Вход
response = requests.post('http://localhost:8000/api/users/login/', json={
    'username': 'user123',
    'password': 'password'
})
tokens = response.json()['tokens']
access_token = tokens['access']

# Загрузка файла
with open('audio.mp3', 'rb') as f:
    response = requests.post(
        'http://localhost:8000/api/calls/calls/upload/',
        headers={'Authorization': f'Bearer {access_token}'},
        files={'audio_file': f},
        data={'language': 'ru', 'source': 'api'}
    )
    call = response.json()
    print(f"Call ID: {call['id']}")
```

### JavaScript

```javascript
// Вход
const loginResponse = await fetch('http://localhost:8000/api/users/login/', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'user123',
    password: 'password'
  })
});
const { tokens } = await loginResponse.json();

// Получение статистики
const statsResponse = await fetch('http://localhost:8000/api/analytics/stats/overview/', {
  headers: { 'Authorization': `Bearer ${tokens.access}` }
});
const stats = await statsResponse.json();
console.log(stats);
