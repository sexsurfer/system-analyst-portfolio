# Domain Map

## Где визуализировать

- Mermaid Live Editor: https://mermaid.live
- Miro / FigJam: domain map.
- Презентация: слайд "из чего состоит продукт".

## Product Domains

```mermaid
flowchart LR
    Customer[Customer Experience] --> Catalog[Catalog]
    Customer --> Cart[Cart]
    Customer --> Checkout[Checkout]
    Customer --> Tracking[Tracking]

    Catalog --> Products[Products]
    Catalog --> Variants[Product Variants]
    Catalog --> Prints[Prints]

    Checkout --> Orders[Orders]
    Checkout --> Payment[Payment]
    Checkout --> Delivery[Delivery]
    Checkout --> Loyalty[Loyalty]

    Admin[Admin Operations] --> Products
    Admin --> Variants
    Admin --> Prints
    Admin --> Orders
    Admin --> Loyalty

    Payment --> PaymentProvider[Payment Provider]
    Delivery --> CDEK[CDEK]
    Customer --> Auth[Auth / Telegram]
    Orders --> Notifications[Email Notifications]
```

## Доменная логика

| Domain | Ответственность |
|---|---|
| Customer Experience | Клиентский путь и UX |
| Catalog | Витрина и ассортимент |
| Product Variants | SKU, цена, остатки |
| Prints | Кастомизация товара |
| Cart | Подготовка заказа |
| Checkout | Контакты, доставка, оплата |
| Orders | Статусы и операционный учет |
| Payment | Подготовка платежа и callback |
| Delivery | CDEK, ПВЗ, расчет |
| Loyalty | Бонусы и удержание |
| Admin Operations | Управление бизнесом |
| Notifications | Коммуникация по событиям |

