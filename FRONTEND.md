# Frontend route map

Мінімальна карта сторінок, щоб frontend міг працювати без окремих питань. Усі API-виклики йдуть на відносний `/api`.

## Публічні сторінки

| Route | Сторінка | Дані |
| --- | --- | --- |
| `/` | Головна, банер, каталог | `GET /products`, `GET /categories` |
| `/catalog/[[slug]]` | Каталог із фільтрами | `GET /products`, `GET /categories` |
| `/product/[slug]` | Картка товару | `GET /products/{id}` |
| `/designs` | Каталог авторських дизайнів | `GET /designs` |
| `/designs/[id]` | Картка дизайну, версії, fork, скарга | `GET /designs/{id}`, `GET /designs/{id}/versions` |
| `/search?q=` | Пошук товарів і дизайнів | `GET /search` |
| `/login` | Вхід, Google | `POST /auth/login`, `POST /auth/oauth/google` |
| `/register` | Реєстрація | `POST /auth/register` |
| `/forgot-password` | Запит скидання | `POST /auth/password/forgot` |
| `/reset-password?token=` | Новий пароль | `POST /auth/password/reset` |
| `/legal/[doc]` | Умови, приватність, модерація, cookie | статичні тексти |

## Покупець

| Route | Сторінка | Доступ |
| --- | --- | --- |
| `/editor/[productId]` | Конструктор | Авторизований, будь-яка роль |
| `/cart` | Кошик | Авторизований |
| `/checkout` | Оформлення, картка або банківський перерахунок | Авторизований, кошик не порожній |
| `/account` | Профіль, аватар, видалення акаунта | Авторизований |
| `/account/orders` | Історія замовлень | Авторизований |
| `/account/orders/[id]` | Деталі, PDF рахунку, скасування | Власник або staff |
| `/account/designs` | Мої дизайни | Власник |
| `/account/company` | B2B-реквізити | Авторизований |
| `/account/brand` | Бібліотека векторних логотипів | Авторизований |
| `/account/notifications` | Сповіщення | Авторизований |
| `/account/author` | Статистика й винагорода автора | Авторизований автор |

## Модератор

| Route | Сторінка | Доступ |
| --- | --- | --- |
| `/moderation` | Redirect на чергу дизайнів | moderator/admin |
| `/moderation/designs` | Черга дизайнів, рішення | moderator/admin |
| `/moderation/orders` | Черга замовлень, рішення | moderator/admin |
| `/moderation/reports` | Скарги | moderator/admin |

## Адміністратор

| Route | Сторінка | Доступ |
| --- | --- | --- |
| `/admin` | Дашборд | admin |
| `/admin/orders` | Усі замовлення | admin |
| `/admin/orders/[id]` | Замовлення, друк, платіж, ЕН, повернення | admin |
| `/admin/bonuses` | Винагороди авторів, позначення виплати | admin |
| `/admin/catalog` | Товари | admin |
| `/admin/catalog/new` | Новий товар | admin |
| `/admin/catalog/[id]` | Редагування товару, зони друку, знижки | admin |
| `/admin/catalog/categories` | Категорії | admin |
| `/admin/print` | Черга друку й файли | admin |
| `/admin/users` | Користувачі | admin |
| `/admin/audit` | Журнал дій | admin |

## Guards

- Гість на захищеному route: redirect на `/login?next=<encoded path>`.
- Після логіну: повернутися на `next`, інакше `/account`.
- Немає ролі: 403-сторінка, не порожній екран.
- Чужий ресурс: 404, не 403, щоб не розкривати існування.
- Кошик порожній на `/checkout`: redirect на `/cart` з повідомленням.
- Опублікований дизайн: кнопки редагування немає, тільки «Взяти за основу» (fork).
- Чернетка: кнопки «Зберегти», «Опублікувати», «Видалити».
- Замовлення після оплати: скасування недоступне, тільки інформація.

## Стани, які треба передбачити

- Loading skeleton для каталогу, картки, історії.
- Empty state для кошика, дизайнів, замовлень, черг.
- Error state з `error.code` і `requestId`.
- 401: один refresh, потім redirect на логін.
- 403: сторінка «Немає доступу».
- 404: сторінка «Не знайдено».
- 409: показати конфлікт і запропонувати оновити дані.
- 422: підсвітити поля або показати бізнес-помилку.
- 429: показати `Retry-After`.
- Offline: не втрачати чернетку, показати статус.

## Що не робити

- Не тримати access token у localStorage.
- Не викликати Supabase напряму для даних, тільки через `/api`.
- Не дублювати розрахунок ціни на клієнті: джерело істини `POST /cart/quote`.
- Не показувати рейтинг, промокод, відгуки або обране: їх немає в контракті.
- Не редагувати `designVersionId` або `orderItem` на клієнті.
