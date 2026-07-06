# Slide Artifact Map

Эта карта помогает превратить презентацию по e-commerce проекту в набор доказательных артефактов для интервью. Под каждый слайд можно показать не только текст, но и конкретный документ: flow, ERD, API contract, BPMN, acceptance criteria или dashboard spec.

## Карта слайдов

| Слайд | Что доказывает | Артефакт | Где визуализировать |
|---|---|---|---|
| 1. Intro / Product Case | Ownership и полный цикл | `ECOMMERCE_PRODUCT_ANALYST_CASE.md` | Markdown Preview, PDF export, Notion |
| 2. Контекст проекта | Понимание доменов продукта | `DOMAIN_MAP.md` | Mermaid Live Editor, GitHub Markdown |
| 3. Зоны ответственности | Личный вклад и роль | `RESPONSIBILITY_MATRIX.md` | Markdown Preview, презентация |
| 4. Product Discovery | Аналитическое мышление | `DISCOVERY_NOTES.md` | Markdown Preview, Notion |
| 5. MVP-декомпозиция | Умение резать scope | `MVP_DECOMPOSITION.md` | Markdown Preview, Miro/FigJam |
| 6. User Flow | Проектирование клиентского сценария | `USER_FLOWS.md` | Mermaid Live Editor, Cursor Markdown Preview |
| 7. BPMN / Order Process | Процесс по участникам: клиент, система, платежи, админ | `BPMN_ORDER_FLOW.md` | Mermaid Live Editor, Miro/FigJam, bpmn.io |
| 8. State Machine заказа | Системное проектирование состояний | `ORDER_STATE_MACHINE.md` | Mermaid Live Editor, draw.io |
| 9. Проектирование данных | ERD и доменная модель | `ERD.md` | Mermaid Live Editor, dbdiagram.io |
| 10. REST API Visual Map | API как доменная карта и sequence flow | `REST_API_VISUAL_MAP.md` | Mermaid Live Editor, Cursor Markdown Preview |
| 11. REST API Contract | Request/response, ошибки, privacy notes | `API_CONTRACT.md` | Swagger Editor, Postman, Stoplight |
| 12. Интеграции | Внешние системы и риски | `INTEGRATION_MAP.md` | Mermaid Live Editor, Miro |
| 13. Почему релевантно вакансии | Маппинг под требования | `VACANCY_MATCH_MATRIX.md` | Markdown Preview, презентация |
| 14. Что это доказывает | Финальный вывод | `INTERVIEW_TALK_TRACK.md` | Speaker notes, Notion |
| Доп. слайд: Grafana | Аналитика и мониторинг | `GRAFANA_DASHBOARD_SPEC.md` | Grafana, Google Sheets mockup |
| Доп. слайд: Приемка | QA и delivery-мышление | `ACCEPTANCE_CRITERIA.md` | Markdown Preview, Jira/Linear |
| Доп. слайд: Релиз | Умение доводить до запуска | `RELEASE_CHECKLIST.md` | Jira, Linear, Notion |
| Доп. слайд: Figma | UX/prototyping | `FIGMA_PROTOTYPE_BRIEF.md` | Figma/FigJam |
| Speaker notes | Что говорить на каждом слайде | `SPEAKER_NOTES.md` | Открыть рядом с презентацией |
| Full interview script | Полный текст от самопрезентации до финала | `FULL_INTERVIEW_SCRIPT.md` | Открыть перед интервью / использовать как сценарий |

## Как использовать на интервью

1. Открыть презентацию как основной рассказ.
2. Открыть `SPEAKER_NOTES.md` рядом как подсказку, что говорить на каждом слайде.
3. На вопрос "а где это видно?" показывать соответствующий артефакт.
4. Для технических интервью показать ERD, REST API visual map, API contract и state machine.
5. Для продуктовых интервью показать discovery, MVP, user flow, BPMN и Grafana spec.
6. Для руководителя или PO показать vacancy match matrix и release checklist.

## Лучший порядок демонстрации

```text
Intro
  -> User Flow
  -> BPMN Order Flow
  -> State Machine
  -> ERD
  -> REST API Visual Map
  -> API Contract, если попросят детали
  -> Integration Map
  -> Acceptance Criteria
  -> Grafana Dashboard Spec
  -> Vacancy Match Matrix
```

