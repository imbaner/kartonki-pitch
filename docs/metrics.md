# Метрики и аналитика (каркас, без реальных чисел)

> Этот документ описывает **как** измерять успех продукта kartonki. Здесь нет приватных данных и нет фактических метрик (они не публикуются).

## North Star Metric (NSM)
**NSM (зафиксировано):** **Weekly Contact‑Intent Users (WCIU)** — число уникальных пользователей в неделю, которые сделали действие “связаться” с партнёром (`contact_intent`).

Как считаем `contact_intent` (без “чтения” персональных данных):
- клик “показать контакты / связаться” в профиле партнёра,
- переход в мессенджер (например, Telegram) по ссылке контакта,
- копирование контакта (если такой UX есть).

Почему так: ценность kartonki раскрывается не в “просмотре каталога”, а в **сокращении трения до первого контакта** между коллекционерами.

## Дерево метрик (пример)

```mermaid
flowchart TB
  NSM["NSM: Weekly Contact-Intent Users (WCIU)"]

  A["Activation: дошёл до 1-го ценностного момента"]
  L["Liquidity: есть достаточные лоты/предложения"]
  M["Match Quality: совпадения релевантны"]
  C["Conversion: match → contact intent"]
  R["Retention: возвращается"]

  NSM --> A
  NSM --> L
  NSM --> M
  NSM --> C
  NSM --> R

  A --> A1["Создал аккаунт"]
  A --> A2["Выбрал серию"]
  A --> A3["Добавил ≥ N карт в коллекцию"]
  A --> A4["Создал ≥ 1 лот"]

  L --> L1["Лоты на активную серию / user"]
  L --> L2["Доля пользователей с ≥1 лотом"]
  L --> L3["Свежесть лотов (days since update)"]

  M --> M1["CTR из списка партнёров в профиль"]
  M --> M2["Доля 'пустых' профилей (0 совпадений)"]
  M --> M3["Доля партнёров с понятным превью совпадений"]

  C --> C1["Contact intent rate (profile→contact)"]
  C --> C2["Time-to-contact (от 1-й сессии)"]

  R --> R1["D7/W1 Retention"]
  R --> R2["Повторные сессии в неделю"]
  R --> R3["Возврат к сохранённым партнёрам"]
```

## Воронка (AARRR-лайт)

```mermaid
flowchart LR
  V["Visit"] --> P["PWA install / return"]
  P --> S["Sign up / Login"]
  S --> C["1st Collection Action"]
  C --> O["1st Lot Created"]
  O --> E["Exchange List Viewed"]
  E --> D["Partner Profile Viewed"]
  D --> K["Contact intent"]
  K --> T["Repeat / Retain"]
```

## События (event taxonomy, без реализации)
Цель: минимальный набор событий, чтобы проверять гипотезы активации и обмена.

**Acquisition / entry**
- `page_view` (page, referrer_type)
- `pwa_install_prompt_shown`, `pwa_installed` (platform)

**Activation**
- `auth_signup`, `auth_login`
- `series_selected` (set_id)
- `collection_add`, `collection_remove`, `collection_update` (set_id, has_revision, condition, want_upgrade)

**Liquidity**
- `lot_create`, `lot_update`, `lot_delete` (set_id, type=trade|sale, price_bucket)

**Matching**
- `exchange_list_view` (city_filter, sort)
- `exchange_partner_open` (source=list|search)
- `exchange_match_tab_open`
- `follow_add`, `follow_remove`
- `contact_intent` (method=telegram|phone|other, source=profile|match)

## Принципы измерений
- Сначала измеряем **активацию** и **ликвидность**, иначе matching “не взлетит”.
- Метрики должны отвечать на продуктовые вопросы (“почему не дошли до ценности”), а не на vanity.
- Любые публичные цифры — только демонстрационные/диапазоны (в этом репозитории фактических нет).
