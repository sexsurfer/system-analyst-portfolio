# REST API Visual Map

## Зачем этот артефакт

Swagger хорошо показывает контракт, но на презентации он выглядит как список endpoint'ов. Этот файл показывает REST API визуально: какие домены есть в системе, как клиент, админка и интеграции проходят через API, и как выглядит ключевой checkout/order flow.

## Где визуализировать

- Cursor / VS Code Markdown Preview.
- Mermaid Live Editor: https://mermaid.live
- FigJam / Miro: если нужно вручную красиво разложить блоки.
- Презентация: как слайд "REST API как доменная карта".

## REST API Domain Map

```mermaid
flowchart LR
    Client[Client App] --> API[Next.js REST API]
    Admin[Admin Panel] --> API

    API --> Auth[Auth API]
    API --> Catalog[Catalog API]
    API --> Orders[Orders API]
    API --> AdminAPI[Admin API]
    API --> Payment[Payment API]
    API --> Delivery[Delivery API]
    API --> Loyalty[Loyalty API]

    Auth --> AuthRoutes["/api/auth/register<br/>/api/auth/login<br/>/api/auth/telegram"]
    Catalog --> CatalogRoutes["/api/products<br/>/api/prints<br/>/api/blanks<br/>/api/paint-colors"]
    Orders --> OrderRoutes["/api/orders<br/>/api/orders/:id/status<br/>/api/orders/track/:token"]
    AdminAPI --> AdminRoutes["/api/admin/products<br/>/api/admin/upload-*<br/>/api/admin/loyalty/adjust"]
    Payment --> PaymentRoutes["/api/payment/selfwork/prepare<br/>/api/payment/selfwork/callback"]
    Delivery --> DeliveryRoutes["/api/cdek/countries<br/>/api/cdek/cities<br/>/api/cdek/pickup-points<br/>/api/cdek/delivery-cost"]
    Loyalty --> LoyaltyRoutes["/api/loyalty<br/>/api/loyalty/use<br/>/api/loyalty/subscribe"]

    API --> DB[(PostgreSQL)]
    Payment --> PaymentProvider[Payment Provider]
    Delivery --> CDEK[CDEK]
    Auth --> Telegram[Telegram Auth]
```

## Checkout API Sequence

```mermaid
sequenceDiagram
    actor User as Покупатель
    participant Web as Web App
    participant API as REST API
    participant DB as PostgreSQL
    participant CDEK as CDEK API
    participant Pay as Payment Provider

    User->>Web: Выбирает товар и принт
    Web->>API: GET /api/products/:id/available-values
    API->>DB: Получить варианты, stock, цену
    DB-->>API: Данные товара
    API-->>Web: Доступные значения

    User->>Web: Переходит в checkout
    Web->>API: GET /api/cdek/cities
    API->>CDEK: Запрос городов
    CDEK-->>API: Города
    API-->>Web: Список городов

    Web->>API: POST /api/cdek/delivery-cost
    API->>CDEK: Расчет доставки
    CDEK-->>API: Стоимость доставки
    API-->>Web: Итог доставки

    User->>Web: Подтверждает заказ
    Web->>API: POST /api/orders
    API->>DB: Создать order pending + tracking token
    DB-->>API: orderId, trackingToken
    API-->>Web: Заказ создан

    Web->>API: POST /api/payment/selfwork/prepare
    API->>Pay: Создать платеж
    Pay-->>API: paymentUrl
    API-->>Web: paymentUrl

    Pay->>API: POST /api/payment/selfwork/callback
    API->>DB: Проверить сумму, обновить status=paid
    DB-->>API: Заказ обновлен
```

## Admin API Sequence

```mermaid
sequenceDiagram
    actor Admin as Администратор
    participant Panel as Admin Panel
    participant API as REST API
    participant DB as PostgreSQL

    Admin->>Panel: Открывает список заказов
    Panel->>API: GET /api/orders
    API->>DB: Найти заказы
    DB-->>API: Заказы
    API-->>Panel: Список заказов

    Admin->>Panel: Меняет статус заказа
    Panel->>API: PATCH /api/orders/:id/status
    API->>DB: Проверить заказ и переход state machine
    DB-->>API: Текущий статус
    API->>DB: Сохранить новый статус
    API-->>Panel: Статус обновлен
```

## Как показывать на слайде

Для презентации лучше не показывать все endpoint'ы сразу. Оптимально:

1. Сначала показать `REST API Domain Map` как картину системы.
2. Затем показать `Checkout API Sequence`, чтобы доказать end-to-end мышление.
3. Swagger / `API_CONTRACT.md` держать как дополнительный артефакт на случай вопроса "а какие конкретно request/response?".

