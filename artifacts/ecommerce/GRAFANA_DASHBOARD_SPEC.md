# Grafana Dashboard Specification

## Где визуализировать

- Grafana: как настоящий dashboard.
- Google Sheets / Looker Studio: быстрый mockup для презентации.
- Figma / FigJam: визуальный layout dashboard.
- Markdown Preview: как specification artifact.

## Dashboard: E-commerce Operations Overview

Цель dashboard: показать состояние продукта, платежей, заказов, интеграций и операционной нагрузки.

## Верхний ряд: бизнес KPI

| Panel | Metric | Visualization | Зачем |
|---|---|---|---|
| Orders created | `orders_created_total` | Stat | Объем заказов |
| Paid orders | `orders_paid_total` | Stat | Реальная конверсия в оплату |
| Revenue | `gross_revenue_total` | Stat | Выручка |
| Checkout conversion | `checkout_conversion_rate` | Gauge | Здоровье воронки |
| Average order value | `average_order_value` | Stat | Экономика заказа |

## Воронка

| Step | Metric |
|---|---|
| Catalog view | `catalog_view_count` |
| Product view | `product_view_count` |
| Add to cart | `add_to_cart_count` |
| Checkout started | `checkout_started_count` |
| Order created | `order_created_count` |
| Payment success | `payment_success_count` |

## Заказы по статусам

| Panel | Metric | Visualization |
|---|---|---|
| Orders by status | `orders_by_status{status}` | Bar chart |
| Pending too long | `orders_pending_age_minutes_p95` | Time series |
| Processing time | `order_processing_duration_minutes_p95` | Time series |

## Интеграции

| Panel | Metric | Alert |
|---|---|---|
| Payment callback errors | `payment_callback_error_total` | > 5 за 10 минут |
| Duplicate callbacks | `payment_callback_duplicate_total` | резкий рост |
| CDEK API errors | `cdek_api_error_total` | > 10 за 15 минут |
| CDEK latency p95 | `cdek_api_latency_p95_ms` | > 3000 ms |
| Email delivery errors | `email_send_error_total` | > 3 за 10 минут |

## API health

| Panel | Metric | Alert |
|---|---|---|
| API error rate | `http_requests_error_rate` | > 2% |
| API latency p95 | `http_request_duration_p95_ms` | > 1000 ms |
| Order API latency | `order_api_duration_p95_ms` | > 1500 ms |
| DB query latency | `db_query_duration_p95_ms` | > 500 ms |

## Loyalty

| Panel | Metric | Зачем |
|---|---|---|
| Cashback accrued | `loyalty_cashback_accrued_total` | Сколько начисляем |
| Cashback redeemed | `loyalty_cashback_redeemed_total` | Сколько списывают |
| Active loyalty users | `loyalty_active_users_total` | Использование программы |
| Manual adjustments | `loyalty_manual_adjustments_total` | Контроль ручных операций |

## Layout для презентации

```text
+---------------------------------------------------------------+
| Orders | Paid | Revenue | Checkout Conversion | AOV           |
+---------------------------------------------------------------+
| Checkout Funnel                  | Orders by Status            |
+---------------------------------------------------------------+
| Payment Errors | CDEK Errors     | API Latency p95             |
+---------------------------------------------------------------+
| Loyalty Accrued/Redeemed         | Admin Operations            |
+---------------------------------------------------------------+
```

## Что сказать на интервью

Я заложил dashboard не только для технического мониторинга, но и для продуктового контроля: где ломается checkout, сколько заказов зависает в статусах, какие интеграции дают ошибки, как используется лояльность и где возникает операционная нагрузка.

