# API Contract — краткая спецификация (e-commerce)

**Проект:** интернет-магазин (витрина + админка + интеграции)  
**Автор артефакта:** Рустам Гилимшин  
**Формат:** REST + JSON · ~70 endpoints · OpenAPI-совместимое описание

---

## Домены API

| Domain | Endpoint group | Назначение |
|---|---|---|
| Auth | `/api/auth/*` | Регистрация, логин, Telegram Auth, push token |
| Catalog | `/api/products`, `/api/prints`, `/api/blanks` | Витрина, товары, варианты, принты |
| Orders | `/api/orders/*` | Создание, статусы, tracking |
| Admin | `/api/admin/*` | Управление каталогом, заказами, лояльностью |
| Delivery | `/api/cdek/*` | Страны, города, ПВЗ, расчёт доставки |
| Payment | `/api/payment/*` | Подготовка платежа и callback |
| Loyalty | `/api/loyalty/*` | Баланс, списание, подписки |

**Принцип:** внешние API (CDEK, платёжка) не вызываются из браузера — только через серверный прокси.

---

## Критичный контракт: создание заказа

```http
POST /api/orders
Content-Type: application/json
```

**Request (фрагмент):**

```json
{
  "customer": { "name": "Ivan Petrov", "phone": "+79990000000", "email": "ivan@example.com" },
  "delivery": { "country": "RU", "city": "Moscow", "cdekPickupPoint": "MSK123" },
  "items": [{ "variantId": "variant-uuid", "printId": "print-uuid", "quantity": 1 }],
  "loyalty": { "useCashback": true, "amountCopecks": 50000 }
}
```

**Response 201:**

```json
{
  "orderId": "order-uuid",
  "status": "pending",
  "total": 3990,
  "trackingToken": "public-token",
  "payment": { "required": true, "paymentUrl": "https://payment.example.com/session" }
}
```

**Ошибки:**

| HTTP | Код | Когда |
|---|---|---|
| 400 | `INVALID_CART` | Пустая корзина или некорректные позиции |
| 400 | `INVALID_DELIVERY` | Не выбран город / ПВЗ / страна |
| 404 | `VARIANT_NOT_FOUND` | Вариант товара не найден |
| 409 | `OUT_OF_STOCK` | Недостаточно остатков |
| 409 | `LOYALTY_BALANCE_NOT_ENOUGH` | Недостаточно бонусов |

---

## Критичный контракт: payment callback

```http
POST /api/payment/selfwork/callback
```

**Требования (NFR / бизнес-правила):**

- Callback **идемпотентен** — повтор не создаёт новый заказ
- Сумма платежа сверяется с суммой заказа
- Некорректный callback не переводит заказ в `paid`
- Успех: `pending` → `paid`

---

## Публичный трекинг заказа

```http
GET /api/orders/track/{token}
```

**Privacy notes:**

- Не возвращать админские и платёжные поля
- Не раскрывать полный профиль пользователя
- Только статус, состав заказа, публичные метаданные

---

## State machine заказа (связанный артефакт)

```
pending → paid → in_progress → ready → completed
                ↘ canceled
```

Валидация переходов на уровне API (`PATCH /api/orders/:id/status`).

---

## Что это доказывает для вакансии SA

| Требование вакансии | Подтверждение |
|---|---|
| Проектирование REST API | Доменная декомпозиция, контракты request/response |
| OpenAPI/Swagger | Структура готова к импорту в Swagger Editor / Postman |
| Интеграции | CDEK, payment callback, Telegram Auth |
| NFR | Идемпотентность, privacy, коды ошибок |
| Анализ API | Сравнение внешних API, прокси-слой, retry/fallback |

Полная версия: `../artifacts/ecommerce/API_CONTRACT.md` · `REST_API_VISUAL_MAP.md`
