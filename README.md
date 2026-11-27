# eLibrary SMADA

School e-library and book loan management web application.

## Stack

- **Backend:** Laravel 12, PHP 8.2+, Inertia.js, Maatwebsite Excel, Ziggy
- **Frontend:** Vue 3, TypeScript, Tailwind CSS, Vite

## Features

- Book catalog and detail pages (`/`, `/book/{book}`)
- Bookshelf management (`BookshelvesController`)
- Book loan tracking (`LoanController`)
- User and role management (`UserManagementController`)
- Dashboard and built-in documentation routes (`/documentation`)

## Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run dev
php artisan serve
```

Database entity relations are documented in [erd.md](./erd.md).
