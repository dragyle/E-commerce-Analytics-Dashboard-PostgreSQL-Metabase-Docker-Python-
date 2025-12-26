# E-commerce-Analytics-Dashboard-PostgreSQL-Metabase-Docker-Python-
E-commerce analytics pet-project: synthetic data → PostgreSQL (raw/mart) → Metabase dashboard (funnel, retention, revenue, AOV, top categories). Docker Compose + Python generator + SQL marts.
# E-commerce Analytics Pet Project (PostgreSQL + Metabase)
 генерируем синтетические e-commerce данные, загружаем в PostgreSQL, строим витрины (raw → mart) и собираем дашборд в Metabase.

## Стек
- PostgreSQL
- Metabase
- Docker Compose
- Python (генератор данных)
- SQL (DDL, импорт, витрины)

## Что внутри
### Данные (CSV)
Генерируются в `./data`:
- `products.csv` — товары (категория, цена)
- `users.csv` — пользователи (страна, канал, устройство)
- `sessions.csv` — сессии
- `events.csv` — события (view_product / add_to_cart / checkout_start / purchase)
- `orders.csv` — заказы
- `order_items.csv` — позиции заказа (qty, price)

### Слои данных
- `raw.*` — “сырые” таблицы после загрузки CSV
- `mart.*` — витрины под аналитику:
  - `mart.funnel_daily` — дневная воронка + конверсии
  - `mart.retention_cohorts` — когортный retention (D1/D7/D30)

## Метрики и дашборд (Metabase)
- Воронка (users_view → users_cart → users_checkout → users_purchase)
- Конверсии (например, view→purchase, checkout→purchase)
- KPI: Revenue / Orders / AOV по дням
- ТОП категорий по выручке
- Retention cohorts (D1/D7/D30)# E-commerce Analytics Pet Project (PostgreSQL + Metabase)

Pet-проект для портфолио аналитика данных: генерируем синтетические e-commerce данные, загружаем в PostgreSQL, строим витрины (raw → mart) и собираем дашборд в Metabase.

## Стек
- PostgreSQL
- Metabase
- Docker Compose
- Python (генератор данных)
- SQL (DDL, импорт, витрины)

## Что внутри
### Данные (CSV)
Генерируются в `./data`:
- `products.csv` — товары (категория, цена)
- `users.csv` — пользователи (страна, канал, устройство)
- `sessions.csv` — сессии
- `events.csv` — события (view_product / add_to_cart / checkout_start / purchase)
- `orders.csv` — заказы
- `order_items.csv` — позиции заказа (qty, price)

### Слои данных
- `raw.*` — “сырые” таблицы после загрузки CSV
- `mart.*` — витрины под аналитику:
  - `mart.funnel_daily` — дневная воронка + конверсии
  - `mart.retention_cohorts` — когортный retention (D1/D7/D30)

## Метрики и дашборд (Metabase)
- Воронка (users_view → users_cart → users_checkout → users_purchase)
- Конверсии (например, view→purchase, checkout→purchase)
- KPI: Revenue / Orders / AOV по дням
- ТОП категорий по выручке
- Retention cohorts (D1/D7/D30)
