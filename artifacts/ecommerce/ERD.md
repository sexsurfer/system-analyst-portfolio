# ERD

## Где визуализировать

- Mermaid Live Editor: https://mermaid.live
- Cursor / VS Code Markdown Preview.
- dbdiagram.io: если захочется перевести схему в DBML и получить более "database-style" ERD.
- draw.io: для финальной ручной схемы в презентацию.

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--|| LOYALTY_ACCOUNTS : owns
    LOYALTY_ACCOUNTS ||--o{ LOYALTY_TRANSACTIONS : has

    PRODUCTS ||--o{ PRODUCT_OPTIONS : has
    PRODUCT_OPTIONS ||--o{ PRODUCT_OPTION_VALUES : has
    PRODUCTS ||--o{ PRODUCT_VARIANTS : has
    PRODUCT_VARIANTS ||--o{ PRODUCT_VARIANT_OPTIONS : configured_by
    PRODUCT_OPTION_VALUES ||--o{ PRODUCT_VARIANT_OPTIONS : used_in

    PRINT_CATEGORIES ||--o{ PRINT_SUBCATEGORIES : has
    PRINT_CATEGORIES ||--o{ PRINTS : groups
    PRINT_SUBCATEGORIES ||--o{ PRINTS : groups

    ORDERS ||--o{ ORDER_ITEMS : contains
    ORDERS ||--o{ ORDER_ITEM_VARIANTS : contains
    BLANKS ||--o{ ORDER_ITEMS : used_in
    PRINTS ||--o{ ORDER_ITEMS : used_in
    PRODUCT_VARIANTS ||--o{ ORDER_ITEM_VARIANTS : used_in
    PRINTS ||--o{ ORDER_ITEM_VARIANTS : customizes

    USERS {
        string id PK
        string email UK
        string role
        string telegram_id UK
        int loyalty_points
        string cdek_pickup_point
    }

    PRODUCTS {
        string id PK
        string title
        string image_url
        boolean active
    }

    PRODUCT_VARIANTS {
        string id PK
        string product_id FK
        string sku UK
        int price
        int stock
        boolean active
    }

    ORDERS {
        string id PK
        string user_id FK
        string status
        float total
        string tracking_token UK
        string shipping_city
        string cdek_pickup_point
    }

    LOYALTY_ACCOUNTS {
        string id PK
        string user_id FK
        string level
        int cashback_balance
        int purchases_count
    }
```

## Проектные решения

- `orders.tracking_token` уникален и используется для публичного отслеживания.
- `product_variants` хранит SKU, цену и остатки отдельно от базового товара.
- `order_items` и `order_item_variants` фиксируют цену и состав заказа на момент покупки.
- `loyalty_transactions` хранит журнал изменений баланса, а не только итоговое значение.
- Категории принтов отделены от товаров, чтобы переиспользовать принты в разных сценариях.

