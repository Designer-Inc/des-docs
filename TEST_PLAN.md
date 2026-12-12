# План тестування релізу v1.0.0

Документ описує перевірки наскрізного циклу покупки зі заглушками: кошик, оформлення, оплата, історія замовлень і базове керування статусами. Джерела вимог: `PRODUCT_SPEC.md`, `openapi.yaml`, `TEST_VECTORS.md`, `STUBS.md`.

## 1. Обсяг

| Входить | Не входить |
| --- | --- |
| Каталог, картка товару, пошук, сторінка дизайнів | Реальні LiqPay, Nova Poshta, Resend, друкарня |
| Реєстрація, вхід, відновлення пароля, аватар, видалення акаунта | 3D/AR, мобільні застосунки, автоматичні виплати |
| Конструктор: upload, текст, шари, undo/redo, autosave, DPI | Повний WCAG-аудит і матриця всіх браузерів |
| Публікація, версії, fork, скарги, модерація дизайнів | Навантажувальний тест 10 000 відвідувачів |
| Кошик, quote, знижки, залишки, замовлення |  |
| Картка/банківський переказ, рахунок PDF, історія, скасування |  |
| B2B: реквізити, брендбук, зразок, список імен |  |
| Адмінка: каталог, замовлення, друк, користувачі, аудит, дашборд |  |
| Статуси, залишки, cron скасування, кеш і ETag |  |

## 2. Середовище

- Локально: `des-backend` на `localhost:8787` з власним Supabase dev, `DEMO_MODE=true`; `des-frontend` на `localhost:5173`.
- Demo-акаунт: `customer@demo.dyzainer.ua` / `DemoPass123!` (`DEVELOPMENT.md`).
- Дані: `supabase/seed.sql`, глобальні знижки 5/10/15 %.
- Demo-сторінка оплати: `/dev/payment/{paymentId}`.

## 3. Критерії входу й виходу

Вхід: міграції застосовані, seed виконано, `bun run check` зелений в обох репозиторіях.

Вихід: усі Must-сценарії нижче пройдені, критичних дефектів немає, суми й статуси збігаються з `PRODUCT_SPEC` 5.1 та 6.2.

## 4. Автоматичні перевірки

| Перевірка | Команда | Очікування |
| --- | --- | --- |
| Backend lint + typecheck + unit | `cd des-backend && bun run check` | 0 помилок, тести зелені |
| Frontend typecheck | `cd des-frontend && bun run check` | 0 помилок |
| Frontend unit | `cd des-frontend && bun test` | тести зелені |
| Frontend build | `cd des-frontend && bun run build` | успішний build |
| Контракт | `scripts/sync-contract.sh contract-v1.2.1` | без змін у `contract/` |

## 5. Наскрізні сценарії

| ID | Сценарій | Кроки | Очікування |
| --- | --- | --- | --- |
| E2E-01 | Happy path карткою | Вхід → товар → кошик → checkout → картка → Success | Замовлення створене, оплата success, статус `in_production`, видно в історії |
| E2E-02 | Відмова оплати | Те саме, на demo-сторінці Fail | `payments.status=failed`, замовлення `pending_payment`, можна повторити |
| E2E-03 | Повтор payment | Двічі відкрити оплату для того самого замовлення | Той самий `payment.id` і сума, без дубля |
| E2E-04 | Ідемпотентність замовлення | Повторити `POST /orders` з тим самим `Idempotency-Key` і тілом | Той самий `order.id`, без другого списання залишку |
| E2E-05 | Інше тіло з тим самим ключем | Повторити `POST /orders` зі зміненою кількістю | 409 `CONFLICT` |
| E2E-06 | Знижка | 10 шт одного товару | 5 %, сума в копійках, half-up |
| E2E-07 | Пробний зразок | `isSample=true`, кількість 2 | 422 `VALIDATION_ERROR` |
| E2E-08 | Немає залишку | Кількість більша за `stock_quantity` | 409 `OUT_OF_STOCK`, залишок не змінився |
| E2E-09 | Скасування до оплати | `POST /orders/{id}/cancel` з причиною | Статус `cancelled`, залишок повернуто один раз |
| E2E-10 | Чуже замовлення | Відкрити `/orders/{id}` іншим покупцем | 404 |
| E2E-11 | Адмін-статус | `PATCH /admin/orders/{id}/status` | Дозволений перехід проходить, недозволений — 409 `INVALID_STATUS_TRANSITION` |
| E2E-12 | Регресія конструктора | Відкрити `/editor/{productId}` | Canvas, зона друку, upload і DPI-попередження працюють |

## 6. Матриця трасовності

| Вимога | Перевірка | Стан |
| --- | --- | --- |
| FR-19 Кошик на клієнті, ціна через quote | E2E-01, E2E-06; `src/lib/cart.test.ts` | Пройдено |
| FR-20 Ціна, знижка, доставка в копійках | E2E-01, E2E-06; `lib/pricing.test.ts` | Пройдено |
| FR-21 Оформлення, disclaimer, фіксація версії | E2E-01; `routes/orders.ts` | Пройдено: товар без дизайну і чернетка зі снапшотом |
| FR-22 Оплата карткою, ідемпотентний webhook | E2E-01..E2E-03; `routes/payments.ts` | Пройдено на demo-провайдері |
| FR-24 Історія лише своїх замовлень | E2E-01, E2E-10 | Пройдено |
| FR-25 Скасування до оплати | E2E-09 | Пройдено |
| FR-28 Пробний зразок | E2E-07; `lib/pricing.test.ts` | Пройдено на API |
| FR-29 Знижки 10/50/100 | E2E-06; `lib/pricing.test.ts` | Пройдено |
| FR-43 Статуси за state machine | E2E-11; `lib/order-status.test.ts` | Пройдено на API |
| NFR-06 Дані картки не проходять через сервер | E2E-01; `/dev/payment` | Пройдено |
| FR-15 DPI < 72 блокує checkout | `lib/dpi.test.ts`, quote warnings | Пройдено на unit-рівні |
| FR-01..FR-03 Каталог і товар | E2E-12, регресія | Пройдено |
| FR-10..FR-18 Конструктор | E2E-12; upload/designs tests | Пройдено: upload, DPI, шари, autosave, публікація, fork, версії |
| FR-23 Банківський перерахунок | E2E-01; `routes/invoices.ts` | Пройдено: PDF рахунку й ручне підтвердження оплати |
| FR-26, FR-27 B2B-реквізити й векторний логотип | upload/company tests | Пройдено: реквізити, завантаження AI/EPS/PDF |
| FR-30, FR-31 Список імен | personalization tests | Пройдено: CSV/XLSX, перевірка найдовшого імені |
| FR-32..FR-39 Публікація, модерація, скарги | moderation/designs tests | Пройдено |
| FR-40..FR-46 Адмінка | admin tests, UI | Пройдено, крім автоматичної зони друку (US25) |
| FR-47, FR-48 Сповіщення й email | email tests | Пройдено: 10 шаблонів, Resend або console |

## 7. Докази прогону 04.12.2026

- API E2E: `DZ-20261204-80A34582`, 10 шт, discount 27 500 коп., total 530 500 коп., payment success, статус `in_production`.
- UI E2E (Playwright): `DZ-20261204-13B9A942`, 1 шт + доставка 80 грн, total 630 грн, статус «Друкується», деталі й таймлайн відкриваються.
- Повтор `POST /orders` з тим самим ключем повернув той самий `order.id`.
- Конструктор → кошик: PNG 1280×1600 → чернетка → quote 144 DPI warning → замовлення `DZ-20261204-611A6747` (1180 грн) → оплата success → `on_moderation` з `designVersionId`.
- Backend: 431 тест у 49 файлах; frontend: 54 тести у 11 файлах; build успішний.
- Додано unit-тести на межі canvas, file locks, view count, оплату, email, cron, upload limits, доступ до файлів і винагороди авторів.

## 8. Відомі обмеження

- Production Worker має `DEMO_MODE=false`. Stub-оплата віддає 503, поки не задані `PAYMENT_PROVIDER=liqpay` і ключі LiqPay. Вмикати `DEMO_MODE=true` у production заборонено.
- Email за замовчуванням `console`; Resend вмикається `EMAIL_PROVIDER=resend`, `RESEND_API_KEY`, `EMAIL_FROM`.
- Байти artwork у demo зберігаються в `files.metadata`, а не в Supabase Storage: `shortcut` до появи bucket/CDN.
- Друк лишається stub-renderer: він не робить Fabric-паритет, CMYK, bleed і safe area. Автоматичні файли створюються для `personalization_index=0`; файли з іменами адміністратор завантажує вручну на `/admin/print`.
- E2E Playwright, RLS-тести, k6 і axe не додані в CI; RTM у Drive не оновлений після 12.12.
- Реальні інтеграції Нової Пошти й друкарні замінені заглушками; LiqPay і Resend мають адаптери, але потребують ключів.
