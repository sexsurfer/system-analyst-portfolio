# Integration Map

## Где визуализировать

- Mermaid Live Editor: https://mermaid.live
- Miro / FigJam: integration landscape.
- draw.io: системная схема для презентации.

## Integration Landscape

```mermaid
flowchart LR
    App[Next.js App] --> DB[(PostgreSQL)]
    App --> Telegram[Telegram Auth]
    App --> CDEK[CDEK API]
    App --> Payment[Payment Provider]
    App --> Email[Email Provider]
    App --> Storage[S3-compatible Storage]

    Customer[Customer] --> App
    Admin[Admin] --> App

    Payment --> Callback[Payment Callback]
    Callback --> App
```

## Интеграционные сценарии

| Интеграция | Сценарий | Риск | Как контролировать |
|---|---|---|---|
| Telegram Auth | Быстрый вход | Некорректные данные профиля | Валидация payload |
| CDEK | Города, ПВЗ, доставка | Недоступность API | Ошибки и retry/fallback |
| Payment | Оплата заказа | Дубли callback | Идемпотентность |
| Email | Уведомления | Ошибка доставки письма | Логирование и retry |
| Storage | Медиа и preview | Потеря ссылки | Проверка upload result |

## Что показать на слайде

- Внешние сервисы не "прикручены сбоку", а встроены в бизнес-процесс.
- У каждой интеграции есть риск, ошибка и способ контроля.
- Payment callback и CDEK стоит выделить как самые критичные внешние контуры.

