# Telemedicine

A telemedicine web application built on Laravel.

> **Status: early prototype — not for production or patient data.**
> The code base is the Laravel 5.4 starter project. Laravel 5.4 and the PHP
> versions it supports no longer receive security fixes; a framework upgrade is
> required before clinical features are built. See [SECURITY.md](SECURITY.md).

## Requirements

- PHP 7.1 (Laravel 5.4 limit)
- Composer 2
- MySQL 5.7+ or another supported database
- Node.js (only to build front-end assets)

## Local setup

```bash
composer install
cp .env.example .env
```

`.env.example` is production-safe by default. For local development over plain
HTTP, set in your `.env`:

```
APP_ENV=local
APP_DEBUG=true
SESSION_SECURE_COOKIE=false
```

Then generate the application key:

```bash
php artisan key:generate
```

The application refuses to start when `APP_ENV=production` and `APP_DEBUG=true`.

Build front-end assets (they are not committed):

```bash
npm ci
npm run dev
```

## Tests and checks

```bash
vendor/bin/phpunit
composer audit
npm audit --audit-level=high
```

The same checks, plus a gitleaks secret scan, run in GitHub Actions on every
push and pull request (`.github/workflows/ci.yml`).

## Security

See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

## License

MIT — see [LICENSE](LICENSE).
