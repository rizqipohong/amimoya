# amimoya

Multi-page marketing site built with Laravel Blade templates.

## Pages
- /
- /about
- /service
- /service_detail
- /case
- /contact

## Tech stack
- Laravel 8
- Blade templates
- Laravel Mix (optional for assets)

## Setup
1. `composer install`
2. Copy `.env.example` to `.env`
3. `php artisan key:generate`
4. `php artisan serve`

## Notes
- No database usage in current routes.
- Views live in `resources/views/` with shared layouts/partials.
