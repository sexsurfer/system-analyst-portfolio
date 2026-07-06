# Figma Prototype Brief

## Где визуализировать

- Figma: clickable prototype.
- FigJam: user flows, journey map, discovery board.
- Презентация: 4-6 ключевых экранов как screenshots.

## Цель прототипа

Показать, что интерфейс проектировался из пользовательских сценариев, а не как набор отдельных экранов. Прототип должен покрывать клиентский путь, checkout, tracking и админский контур.

## Frames для Figma

| Frame | Что показать | Зачем |
|---|---|---|
| 01. Catalog | Список товаров, категории, карточки | Вход в клиентский путь |
| 02. Product Details | Товар, варианты, принты, цена | Выбор конфигурации |
| 03. Cart | Состав заказа, количество, итог | Проверка перед checkout |
| 04. Checkout | Контакты, доставка, оплата | Критичный conversion step |
| 05. Success | Номер заказа, tracking link | Завершение сценария |
| 06. Tracking Page | Статус заказа без авторизации | Снижение нагрузки на поддержку |
| 07. Admin Orders | Список заказов и статусы | Операционный контур |
| 08. Admin Product | Управление товаром и вариантами | B2B/операционный сценарий |
| 09. Loyalty Profile | Баланс, уровень, история | Retention-механика |

## Prototype links

```text
Catalog -> Product Details -> Cart -> Checkout -> Success -> Tracking
Admin Login -> Admin Orders -> Order Details -> Status Change
Admin Products -> Product Details -> Variant Management
Profile -> Loyalty -> Cashback History
```

## UX hypotheses

- Чем меньше полей в checkout, тем выше конверсия в заказ.
- Telegram Auth снижает трение регистрации.
- Tracking link снижает количество обращений "где мой заказ?".
- Админский список заказов должен быть построен вокруг статусов, а не вокруг даты создания.
- Варианты товара нужно показывать как бизнес-значимые SKU, а не как технические комбинации.

## Что приложить в презентацию

- Скрин customer flow из FigJam.
- 3-4 ключевых mobile/desktop экрана.
- Один экран админки.
- Один экран tracking page.
- Один экран с annotations: где какие требования закрываются.

