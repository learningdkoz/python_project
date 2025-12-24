# Руководство по внесению вклада

## Процесс разработки

1. Форкните репозиторий
2. Создайте ветку для вашей функции (`git checkout -b feature/amazing-feature`)
3. Зафиксируйте изменения (`git commit -m 'Add amazing feature'`)
4. Отправьте в ветку (`git push origin feature/amazing-feature`)
5. Откройте Pull Request

## Стандарты кода

### Python (Backend)

- Следуйте PEP 8
- Используйте type hints где возможно
- Пишите docstrings для всех функций и классов
- Комментарии на русском языке
- Максимальная длина строки: 120 символов

```python
def process_audio(file_path: str, language: str = 'ru') -> dict:
    """
    Обрабатывает аудио файл и возвращает транскрипцию.
    
    Args:
        file_path: Путь к аудио файлу
        language: Язык аудио (ru или en)
        
    Returns:
        dict: Словарь с текстом транскрипции и метаданными
    """
    pass
```

### TypeScript (Frontend)

- Используйте строгую типизацию
- Комментарии на русском языке
- Следуйте ESLint правилам
- Используйте функциональные компоненты React

```typescript
/**
 * Компонент для отображения статистики звонков
 */
interface StatsProps {
  stats: Statistics
}

export function StatsCard({ stats }: StatsProps) {
  // Реализация
}
```

## Тестирование

### Backend тесты

```bash
# Запуск тестов
python manage.py test

# С покрытием
coverage run manage.py test
coverage report
```

### Frontend тесты

```bash
# Запуск тестов
npm test

# E2E тесты
npm run test:e2e
```

## Коммиты

Используйте Conventional Commits:

- `feat:` - новая функция
- `fix:` - исправление бага
- `docs:` - изменения в документации
- `style:` - форматирование кода
- `refactor:` - рефакторинг
- `test:` - добавление тестов
- `chore:` - обслуживание кода

Примеры:
```
feat: добавлена поддержка английского языка в транскрипции
fix: исправлена ошибка загрузки больших файлов
docs: обновлено руководство по развертыванию
```

## Документация

- Обновляйте README.md при добавлении новых функций
- Документируйте API endpoints в Swagger
- Обновляйте CHANGELOG.md

## Code Review

Перед отправкой PR убедитесь:

- [ ] Код соответствует стандартам проекта
- [ ] Все тесты проходят
- [ ] Добавлена документация
- [ ] Нет конфликтов с main веткой
- [ ] Проверена работа в локальном окружении

## Вопросы?

Создайте issue или свяжитесь с maintainers проекта.
