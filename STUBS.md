# Заглушки бізнес-інтеграцій

Мета: розробники можуть пройти повний сценарій без реальних LiqPay, Нової Пошти, Resend і друкарні. Публічний OpenAPI не змінюється: заглушки реалізують ті самі інтерфейси, що й реальні адаптери.

## Перемикачі

```env
PAYMENT_PROVIDER=stub        # stub | liqpay, обидва реалізовані
EMAIL_PROVIDER=console       # console | resend, обидва реалізовані
AUTH_EMAIL_MODE=stub         # stub | real
DEMO_MODE=true
```

Доставка й рендер друку поки без env-перемикача: це фіксовані demo-адаптери.
`AUTH_EMAIL_MODE=stub` створює підтверджений акаунт через Supabase Admin API без листа. Це демо-режим: у реальному продукті поверніть `real` і налаштуйте поштового провайдера.

## 1. PaymentProvider

```ts
interface PaymentProvider {
  createPayment(input: {
    orderId: string;
    amountMinor: number;
    currency: string;
    description: string;
    returnUrl: string;
  }): Promise<{ paymentId: string; paymentUrl: string }>;

  verifyWebhook(request: Request): Promise<{
    eventId: string;
    paymentId: string;
    status: "success" | "failed" | "refunded";
    amountMinor: number;
  }>;

  refund(paymentId: string, amountMinor?: number): Promise<void>;
}
```

Stub:

- `createPayment` створює `payments` рядок зі статусом `pending` і повертає `paymentUrl` на dev-сторінку frontend: `http://localhost:5173/dev/payment/{paymentId}`.
- Dev-сторінка має кнопки «Success» і «Fail». Вони викликають dev-only endpoint `POST /dev/payments/{paymentId}/complete` з `{status}`. Цей endpoint не входить у публічний OpenAPI і працює тільки при `DEMO_MODE=true`.
- `verifyWebhook` для stub не потрібен; dev endpoint сам оновлює `payments.status`, а trigger `payments_status_sync` переводить замовлення.
- LiqPay adapter реалізований: `action=pay` для checkout і `action=refund` для повернення. Потрібні `LIQPAY_PUBLIC_KEY` і `LIQPAY_PRIVATE_KEY`; без них production повертає 503, а не робить вигляд, що оплата можлива.

## 2. DeliveryProvider

```ts
interface DeliveryProvider {
  listCities(query?: string): Promise<DeliveryCity[]>;
  listWarehouses(cityId: string, query?: string): Promise<DeliveryWarehouse[]>;
  quote(cityId: string, warehouseId: string, items: CartItem[]): Promise<{
    deliveryMinor: number;
    estimatedDaysMin?: number;
    estimatedDaysMax?: number;
  }>;
  createShipment(orderId: string): Promise<{
    trackingNumber: string;
    raw: unknown;
  }>;
  track(trackingNumber: string): Promise<ShipmentStatus>;
}
```

Stub:

- Міста: 21 обласний центр, по 3 відділення на місто.
- Способи доставки: відділення 80 грн, поштомат 60 грн, курʼєр 140 грн; 1–3 дні.
- `createShipment`: `DEMO-{orderNumber}`, статус `created`.
- `track`: повертає `in_transit`, поки адміністратор не змінить вручну.
- Реальний Nova Poshta adapter пізніше використовує test API key і методи Нової Пошти.

## 3. PrintRenderer

```ts
interface PrintRenderer {
  render(input: {
    orderId: string;
    orderItemId: string;
    designVersionId: string;
    kind: "direct" | "mirrored";
  }): Promise<{ fileId: string }>;
}
```

Stub:

- Бере `design_versions.preview_file_id` або генерує простий placeholder PNG.
- Для `mirrored` робить горизонтальне відображення через `imagescript` або canvas.
- Створює `print_files` зі статусом `ready`.
- `print_jobs` переводить у `ready`.
- Автоматичний рендер створює файли для `personalization_index=0`. Файли для кожного імені адміністратор завантажує вручну на сторінці «Друк»: форма приймає імʼя та номер.
- Не застосовує CMYK, bleed, safe area або специфічний формат друкарні. Це свідомо: без партнерської друкарні немає сенсу гадати.
- Реальний render worker пізніше використовує Fabric.js + node-canvas і формат, погоджений із друкарнею.

## 4. EmailProvider

```ts
interface EmailProvider {
  send(input: {
    to: string;
    template: string;
    data: Record<string, unknown>;
  }): Promise<{ id: string }>;
}
```

Stub:

- `EMAIL_PROVIDER=console` пише лист у лог Worker-а. `notifications` створюють бізнес-обробники, а не email-провайдер.
- `EMAIL_PROVIDER=resend` викликає Resend API; без `RESEND_API_KEY` і `EMAIL_FROM` лист не йде.
- Шаблони: welcome, order_created, order_paid, order_shipped, order_delivered, moderation_approved, moderation_rejected, invoice_issued, payment_failed, report_resolved.
- Підтвердження email і скидання пароля йдуть через Supabase Auth, не через Resend.

## 5. Що тестувати на заглушках

1. Checkout з `PAYMENT_PROVIDER=stub`: замовлення створюється, payment URL веде на dev-сторінку, Success переводить у `paid`.
2. Checkout з Fail: замовлення лишається `pending_payment`, `payments.status=failed`, можна повторити.
3. Delivery stub: 21 місто, відділення, три тарифи, ЕН `DEMO-...`.
4. Print stub: `print_jobs` стає `ready`, `print_files` має direct і mirrored; per-name файли завантажуються вручну.
5. Email stub: лист у лог; при `EMAIL_PROVIDER=resend` перевіряється HTTP-запит до Resend.
6. Повторний webhook/dev success не дублює замовлення або платіж.

## 5.1. Artwork у demo

Двоетапний upload зберігає байти в `files.metadata.dataBase64`, бо Supabase Storage bucket і CDN не завжди налаштовані. Це demo-заглушка: після створення bucket `private-files` замініть PUT на signed URL Supabase Storage і приберіть base64 з metadata.

Доступ до файлів: `artwork`, `preview`, `product_image` і `avatar` публічні, бо їх рендерить браузер. `vector`, `brand_asset`, `personalization_list`, `print_file` та `invoice` приватні: `GET /files/{id}` перевіряє bearer і власника або персонал.

## 6. Що не робити

- Не додавати в публічний OpenAPI dev-only endpoint-и. Вони живуть тільки при `DEMO_MODE=true` і не є контрактом.
- Не хардкодити LiqPay/Nova Poshta ключі у frontend.
- Не реалізовувати CMYK/bleed/формат друкарні, поки немає письмового формату від партнера.
- Не використовувати stub у production.
