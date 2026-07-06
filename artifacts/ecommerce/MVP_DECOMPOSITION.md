# MVP Decomposition

## Где визуализировать

- Miro / FigJam: impact map или story map.
- Jira / Linear: epic breakdown.
- Markdown Preview: портфолио-артефакт.

## MVP Goal

Пользователь может пройти полный путь от выбора товара до отслеживания заказа, а администратор может принять заказ в работу и менять его статус.

## Epic Breakdown

| Epic | Must | Should | Later |
|---|---|---|---|
| Catalog | Список активных товаров | Категории | Рекомендации |
| Product variants | SKU, размер, цвет, цена, stock | Автогенерация вариантов | Bulk import |
| Prints | Выбор принта | Категории принтов | Персональные принты |
| Cart | Добавление, удаление, total | Persist cart | Saved carts |
| Checkout | Контакты, доставка, заказ | Telegram Auth | One-click checkout |
| Payment | Prepare + callback | Refund flow | Payment analytics |
| Tracking | Public token page | Timeline событий | Push notifications |
| Admin | Заказы, статусы, каталог | Файлы и медиа | Audit log |
| Loyalty | Баланс, транзакции | Уровни | Сегментация |

## Story Map

```text
Browse
  -> View product
  -> Configure variant
  -> Add print
  -> Add to cart
  -> Checkout
  -> Pay
  -> Track order
  -> Admin processes order
```

## Критерий MVP

MVP считается готовым, когда можно провести один заказ end-to-end без ручного вмешательства разработчика:

- товар доступен в каталоге;
- пользователь может выбрать вариант;
- заказ создается;
- платежный callback обновляет статус;
- tracking page показывает статус;
- админ может обработать заказ.

