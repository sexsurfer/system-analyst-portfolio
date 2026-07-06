# Order State Machine

## Где визуализировать

- Mermaid Live Editor: https://mermaid.live
- Cursor / VS Code Markdown Preview.
- draw.io, если нужно перерисовать в корпоративный UML-style.

## Диаграмма состояний

```mermaid
stateDiagram-v2
    [*] --> pending: order created
    pending --> paid: payment callback success
    pending --> canceled: user/admin cancel
    pending --> failed: payment failed

    paid --> in_progress: admin starts processing
    paid --> refunded: refund requested

    in_progress --> ready: order prepared
    in_progress --> canceled: admin cancel

    ready --> completed: delivered/picked up
    ready --> refunded: issue after ready

    failed --> pending: retry payment
    canceled --> [*]
    completed --> [*]
    refunded --> [*]
```

## Таблица переходов

| From | To | Инициатор | Проверки | Результат |
|---|---|---|---|---|
| `pending` | `paid` | Payment callback | Сумма, order id, подпись/валидность callback | Заказ готов к обработке |
| `pending` | `canceled` | Пользователь / админ | Заказ не оплачен | Заказ исключен из обработки |
| `pending` | `failed` | Payment provider | Ошибка оплаты | Можно повторить оплату |
| `paid` | `in_progress` | Администратор | Роль, заказ существует | Заказ уходит в работу |
| `paid` | `refunded` | Администратор / payment | Есть успешная оплата | Фиксируется возврат |
| `in_progress` | `ready` | Администратор | Заказ не отменен | Заказ готов к выдаче |
| `ready` | `completed` | Администратор | Заказ выдан / доставлен | Заказ закрыт |

## Acceptance notes

- Нельзя переводить `completed` обратно в рабочие статусы без отдельного административного сценария.
- Повторный payment callback не должен создавать новый заказ.
- Статус заказа должен быть достаточен для построения операционного dashboard.
- Публичный tracking page показывает только безопасный набор данных.

