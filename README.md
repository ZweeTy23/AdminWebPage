# AdminWebPage

Small content management system for a company website: a public site plus an admin panel. Built with Laravel 12.

## Features

**Public site**
- Home page with slides
- Enterprise, contact and blog pages
- Product catalog by category, with product pages
- Blog posts with slug URLs

**Admin panel** (`/admin`, login required)
- Slides, pages, categories, products and posts (full CRUD)
- User profile management
- Authentication: login, registration, password reset, email verification

## Stack

Laravel 12, PHP 8.2, Blade, MySQL or any database supported by Laravel.

## Run locally

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm install && npm run dev
php artisan serve
```

Open `http://127.0.0.1:8000`. Admin routes start at `/admin`.

## Structure

```
app/Http/Controllers/Admin   admin CRUD controllers
app/Http/Controllers         public site controllers (Front, Blog)
app/Models                   Category, Page, Post, Product, Profile, Slide
resources/views              admin, auth, front and layouts
routes/web.php               public and admin routes
```

## Test

```bash
php artisan test
```