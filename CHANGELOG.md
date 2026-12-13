# Changelog

Усі зміни контракту «Дизайнер». Формат: [Keep a Changelog](https://keepachangelog.com/uk/1.1.0/), версіонування: [Semantic Versioning](https://semver.org/lang/uk/).

## [1.4.0] - 2026-12-13

### Added

- `GET /admin/author-bonuses`: список винагород авторів із фільтром за статусом.
- `POST /admin/author-bonuses/{bonusId}/mark-paid`: позначення винагороди виплаченою з аудитом і сповіщенням автора.
- `PublicConfig.holiday` з дедлайном новорічного замовлення й активними святковими знижками.
- `estimatedDeliveryDate`, `arrivesBeforeNewYear` у доставці та кошику; `discountEndsAt` у відповіді кошика.
- `DiscountTier.startsAt`/`endsAt` для знижок з обмеженим вікном.
- Підказка `des_session=1`, яку frontend читає замість HttpOnly refresh cookie.
- `avatar` у `file_kind`, щоб схема збігалася з upload kind із 1.2.0.

### Changed

- `discount_tiers` отримує nullable `starts_at`/`ends_at`; tier без дат діє постійно.

## [1.2.1] - 2026-12-11

### Fixed

- Seed містить додаткові демо-товари Oversize Hoodie, Enamel Mug, Poster A2, Canvas Tote і Heavy T-shirt, які вже використовує frontend.

## [1.2.0] - 2026-12-11

### Added

- `GET /files/{fileId}` повертає вміст файлу для аватарів і бібліотеки бренду.
- `GET /delivery/methods` повертає способи доставки з ціною й очікуваними днями.
- Upload kind `avatar` для зображень профілю.

## [Unreleased]

### Added

- Нічого.

### Changed

- Нічого.

### Fixed

- Нічого.

## [1.1.2] - 2026-11-05

### Fixed

- Seed: оновлення token-колонок `auth.users` виконується лише коли hosted GoTrue-колонки існують. Це повертає зеленый docs CI на локальній schema-stub.
- OpenAPI production server: same-origin `/api` замість `api.dyzainer.ua`.
- `PRODUCT_SPEC`: refresh cookie `Path=/`; `FREE_TIER`: keepalive на `api.designer.r0ma.top`.

### Changed

- Локальний setup застосовує demo seed через `db push --include-seed`.

## [1.1.1] - 2026-11-05

### Changed

- Уточнено major-версію SvelteKit: 3 (фактичний scaffold frontend).

## [1.1.0] - 2026-11-05

### Added

- ADR-0006: SvelteKit 3 з гібридним SSR/SSG/CSR.

### Changed

- Frontend stack: React SPA → SvelteKit 3, Svelte 5, Vite, Fabric.js 6.
- Production API base URL: same-origin `/api` через SvelteKit server proxy; CORS у production не потрібен.
- Refresh cookie: `Path=/` для same-origin `/api/auth/*`.
- Frontend deploy: Cloudflare Workers замість статичного Cloudflare Pages.

## [1.0.1] - 2026-11-05

### Fixed

- Seed для `auth.users` тепер ініціалізує `confirmation_token`, `recovery_token`, `email_change_token_new` і `email_change`, бо hosted Supabase Auth не приймає `NULL` у цих колонках.

## [1.0.0] - 2026-11-05

### Added

- Product specification v1.0: ролі, FR, бізнес-правила, стани, NFR, інтеграції.
- OpenAPI 3.0.3: 78 path-ів, 93 операції, 135 схем.
- PostgreSQL 15 schema: 29 таблиць, RLS, тригери, версії дизайну.
- Seed: 5 демо-користувачів, 5 товарів, 20 варіантів, 5 дизайнів, демо-замовлення.
- ER-діаграми та правила цілісності.
- Free-tier deployment profile.
- Geometry contract: px, `pxPerMm`, `mockupPxPerMm`.
- 5 шрифтів із кирилицею та OFL-ліцензіями.
- 3 JSON-приклади payload-ів.
- Development guide: auth, CORS, cookies, Postman, міграції, DoD.
- Stubs для payment, delivery, print, email.
- Frontend route map.
- Test vectors.
