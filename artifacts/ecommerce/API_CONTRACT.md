# API Contract

## Где визуализировать

- Swagger Editor: https://editor.swagger.io
- Stoplight Studio.
- Postman Collections.
- Markdown Preview для быстрого интервью-обзора.

## API Domains

| Domain | Endpoint group | Назначение |
|---|---|---|
| Auth | `/api/auth/*` | Регистрация, логин, Telegram Auth, push token |
| Catalog | `/api/products`, `/api/prints`, `/api/blanks` | Витрина, товары, варианты, принты |
| Orders | `/api/orders/*` | Создание, статусы, tracking |
| Admin | `/api/admin/*` | Управление каталогом, заказами, лояльностью |
| Delivery | `/api/cdek/*` | Страны, города, ПВЗ, расчет доставки |
| Payment | `/api/payment/*` | Подготовка платежа и callback |
| Loyalty | `/api/loyalty/*` | Баланс, списание, подписки |

## Critical Contract: Create Order

```http
POST /api/orders
Content-Type: application/json
```

### Request

```json
{
  "customer": {
    "name": "Ivan Petrov",
    "phone": "+79990000000",
    "email": "ivan@example.com"
  },
  "delivery": {
    "country": "RU",
    "city": "Moscow",
    "cdekPickupPoint": "MSK123"
  },
  "items": [
    {
      "variantId": "variant-uuid",
      "printId": "print-uuid",
      "quantity": 1,
      "previewImageUrl": "https://cdn.example.com/preview.png"
    }
  ],
  "loyalty": {
    "useCashback": true,
    "amountCopecks": 50000
  }
}
```

### Response

```json
{
  "orderId": "order-uuid",
  "status": "pending",
  "total": 3990,
  "trackingToken": "public-token",
  "payment": {
    "required": true,
    "paymentUrl": "https://payment.example.com/session"
  }
}
```

### Ошибки

| HTTP | Код | Когда |
|---|---|---|
| 400 | `INVALID_CART` | Пустая корзина или некорректные позиции |
| 400 | `INVALID_DELIVERY` | Не выбран город / ПВЗ / страна |
| 404 | `VARIANT_NOT_FOUND` | Вариант товара не найден |
| 409 | `OUT_OF_STOCK` | Недостаточно остатков |
| 409 | `LOYALTY_BALANCE_NOT_ENOUGH` | Недостаточно бонусов |
| 500 | `ORDER_CREATE_FAILED` | Непредвиденная ошибка создания заказа |

## Critical Contract: Payment Callback

```http
POST /api/payment/selfwork/callback
Content-Type: application/json
```

### Requirements

- Callback должен быть идемпотентным.
- Повторный callback не создает новый заказ.
- Сумма платежа сверяется с суммой заказа.
- Некорректный callback не переводит заказ в `paid`.
- После успешного callback заказ переводится из `pending` в `paid`.

## Critical Contract: Public Tracking

```http
GET /api/orders/track/{token}
```

### Response

```json
{
  "orderId": "order-uuid",
  "status": "in_progress",
  "createdAt": "2026-04-27T10:00:00.000Z",
  "items": [
    {
      "title": "T-shirt Basic",
      "quantity": 1,
      "previewImageUrl": "https://cdn.example.com/preview.png"
    }
  ]
}
```

### Privacy notes

- Tracking endpoint не должен возвращать внутренние админские поля.
- Не нужно раскрывать платежные данные.
- Не нужно возвращать полный профиль пользователя.

