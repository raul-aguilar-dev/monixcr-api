# MonixCR

MonixCR is a backend API focused on aggregating and exposing USD exchange rates from Costa Rican banks through a simple and developer-friendly interface.

The project consumes official data from the Banco Central de Costa Rica (BCCR) and transforms it into a clean and accessible format for mobile and web applications.

---

## Features

- USD buy and sell exchange rates
- Aggregated bank information
- Clean REST API
- Lightweight public access
- Health check endpoint
- Ready for future alerts and notifications

---

## Tech Stack

- PHP 8.4+
- Laravel Framework
- REST API
- Supabase

---

## Project Goals

MonixCR aims to simplify access to financial exchange rate data in Costa Rica by:

- Centralizing information from multiple banks
- Providing a unified API
- Supporting future mobile applications and financial tools
- Offering a scalable foundation for alerts, analytics, and historical tracking

---

## Getting Started

### Requirements

- PHP 8.4+
- Composer

---

### Installation

```bash
git clone <repository-url>
cd monixcr-api

composer install
cp .env.example .env

php artisan key:generate
php artisan serve
```
---

```http
GET /api/health
```

Example response:

```json
{
  "status": "ok",
  "timestamp": "2026-05-07T18:00:00Z"
}
```

---

## Future Roadmap

- Historical exchange rates
- Exchange rate alerts
- Push notifications
- User accounts
- Charts and analytics
- Currency conversion tools

---



## License
The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
