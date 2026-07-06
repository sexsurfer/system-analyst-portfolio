# Пакет артефактов к резюме

Прикладывайте к отклику на HH или отправляйте рефералу **вместе с CV.md**.

## Минимальный набор (3 файла)

Достаточно для первого скрининга рекрутером:

| Файл | Зачем |
|------|--------|
| `01_BA_Artifacts_Event_Store.md` | Use Cases, User Stories + AC, NFR, backlog — полный цикл аналитики |
| `02_API_Contract_Summary.md` | REST API: домены, критичные контракты, ошибки |
| `03_Vacancy_Match_Matrix.md` | Маппинг требований вакансии → артефакты |

## Расширенный набор (для техсобеседования)

| Файл | Зачем |
|------|--------|
| `04_ORDER_STATE_MACHINE.md` | UML state diagram, переходы статусов |
| `05_BPMN_ORDER_FLOW.md` | BPMN-процесс заказа по участникам |
| `06_INTEGRATION_MAP.md` | Интеграции CDEK, платежи, риски |
| `07_ACCEPTANCE_CRITERIA.md` | Gherkin AC, smoke-тесты |
| `08_ERD.md` | Модель данных |

## Как отправить

1. **ZIP (готово):** `attachments/CV_Rustam_Gilimshin_Package.zip` — CV + все артефакты
2. **Вручную:** упакуйте `CV.md` + файлы `01`–`03` (минимум) или `01`–`08` (полный)
3. **GitHub:** ссылка на `src/app/cv/resume-portfolio/`
4. **На интервью:** `../artifacts/ecommerce/SLIDE_ARTIFACT_MAP.md` как навигатор

## Полный кейс

Подробный narrative: `../ECOMMERCE_PRODUCT_ANALYST_CASE.md`
