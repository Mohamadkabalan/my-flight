# my-flight

A JSON REST API for managing flight itineraries: a **Flight** has ordered **Legs**, and each Leg has ordered **Segments** (origin, destination, departure/arrival time, cabin class, airline, flight number). Every endpoint is protected by an API key.

**Built on** the [Laravel](https://laravel.com) 13 application skeleton (MIT). The domain models, migrations, controllers, form requests, API resources, middleware and seeders are my own work.

## Features

- **Nested resources** under `/api/v1`, using Laravel `apiResource` with scoped bindings:
  - `flights`
  - `flights/{flight}/legs`
  - `flights/{flight}/legs/{leg}/segments`
- **Create a whole itinerary in one request**: `POST /api/v1/flights` accepts `legs[].segments[]` and writes the flight, legs and segments in one database transaction. Leg and segment positions come from array order.
- **Validation with Form Requests**: 3-letter uppercase IATA codes, cabin class and flight status as PHP enums, and arrival after departure for every segment.
- **API Resources** shape every response. Flight status values are `draft`, `confirmed`, `cancelled` and `completed`. Cabin class values are `economy`, `premium_economy`, `business` and `first`.
- **API-key auth**: `ApiKeyMiddleware` compares the `Api-Key` request header with `API_KEY` from `.env` using `hash_equals`.
- **Seeders** for currencies and airports, plus factories for flights, legs and segments.

## Stack

PHP 8.3+, Laravel 13, MySQL 8.4, Redis (cache, session, queue), Laravel Horizon, Laravel Sail (Docker), Pint, PHPUnit.

## Getting started

With Docker (Laravel Sail):

```bash
composer install
cp .env.example .env          # set API_KEY and the DB_* values
php artisan key:generate
./vendor/bin/sail up -d
./vendor/bin/sail artisan migrate --seed
```

Without Docker, `composer setup` installs dependencies, creates `.env`, generates the app key, migrates and builds front-end assets. Then run `composer dev` to start the server, the queue listener, the log viewer and Vite together.

Example request:

```bash
curl -H "Api-Key: $API_KEY" -H "Accept: application/json" http://localhost/api/v1/flights
```

## Tests

```bash
composer test     # runs php artisan test
```

Only the default Laravel example tests exist so far.
