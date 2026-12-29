# Laravel Cashier driver for iyzico

Subscriptions and one-off payments through [iyzico](https://www.iyzico.com), with an API modelled on Laravel Cashier.

> **Status: early development.** Not published on Packagist yet. The API can change without notice, so don't use it in production.

## What works today

- Subscriptions on a `Billable` model: create, swap, cancel, resume and trial days
- One-off charges, 3D Secure and refunds
- A webhook route with signature verification that updates subscriptions and transactions
- Events for subscription and payment changes, and dedicated exceptions

## Requirements

PHP 8.4 and Laravel 11, 12 or 13.

## Configuration

```dotenv
CASHIER_IYZICO_API_KEY=
CASHIER_IYZICO_API_SECRET=
CASHIER_IYZICO_WEBHOOK_SECRET=
CASHIER_IYZICO_BASE_URL=https://sandbox-api.iyzipay.com
```

## Testing

```bash
composer test
```

## License

MIT. See [LICENSE.md](LICENSE.md).
