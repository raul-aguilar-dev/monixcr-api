# AGENTS.md

Guidance for AI coding agents working in this repo. Follows the [agents.md](https://agents.md) convention.

## Project Overview

MonixCR is a Laravel 13 REST API that aggregates USD exchange rates from Costa Rican banks by consuming data from the Banco Central de Costa Rica (BCCR). The project is API-only — no web frontend is shipped from this repo.

## Commands

```bash
# First-time setup
composer setup

# Run all services concurrently (server, queue, log viewer, Vite)
composer dev

# Run tests (clears config cache first)
composer test

# Run a single test file or filter
php artisan test --filter=ExampleTest
php artisan test tests/Feature/ExampleTest.php

# Code formatting (Laravel Pint)
./vendor/bin/pint

# Tail logs interactively
php artisan pail
```

## Architecture

**Stack:** PHP 8.3+, Laravel 13, Laravel Sanctum (token auth), PostgreSQL via Supabase.

**Routing:** All API routes live in `routes/api.php` and are served under `/api`. The framework health check is at `/up`; the app's own health check is at `/api/health`.

**Authentication:** Sanctum token-based. Protected routes use `middleware('auth:sanctum')`.

**Testing:** PHPUnit 12, organized into `tests/Unit` and `tests/Feature`. Tests run against an in-memory SQLite database (configured in `phpunit.xml`) — no PostgreSQL connection is needed to run the test suite.

**Models:** Use PHP 8 attribute syntax (`#[Fillable]`, `#[Hidden]`) instead of `$fillable`/`$hidden` arrays — follow this pattern for new models.

## Environment

Copy `.env.example` to `.env`. The default database is PostgreSQL (`DB_CONNECTION=pgsql`) pointing to a local Supabase instance. Credentials needed: `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`.
