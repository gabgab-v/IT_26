<p align="center">
  <img src="public/images/jgab_logo3.png" width="130" alt="JGAB Express logo">
</p>

<h1 align="center">JGAB Express Order Tracking System</h1>

<p align="center">
  A Laravel application for managing parcel orders, warehouse handling, driver assignments, and delivery tracking.
</p>

## Overview

JGAB Express provides a central place for an administrator to manage orders and warehouses, drivers to update the progress of their assigned deliveries, and customers to check an order's status using its tracking number. The application uses separate authentication guards for administrators, drivers, and regular users.

## Features

- **Public order tracking** — search an order by its generated `JGAB-...` tracking number.
- **Admin dashboard** — review order, customer, and revenue summaries, with recent-order and date-range views.
- **Order management** — create, view, edit, cancel/archive, and review delivered orders.
- **Warehouse management** — maintain warehouses and associate orders with their handling location.
- **Driver assignment and delivery updates** — assign a driver to an order; drivers can update parcel locations and delivery statuses for their own orders.
- **Delivery history** — track order dates, expected arrival, locations, delivery completion, and delivery timestamps.

## Screenshots

### Admin dashboard

The dashboard gives administrators an at-a-glance view of operational metrics, filters, and order analytics.

<p align="center">
  <img src="doc/Admin%20Dashboard.png" alt="JGAB Express admin dashboard" width="100%">
</p>

### Orders list

The order-management screen supports filtering and presents the shipment details needed to review and act on each order.

<p align="center">
  <img src="doc/Orders%20Lists.png" alt="JGAB Express orders list" width="100%">
</p>

## Technology

| Area | Stack |
| --- | --- |
| Backend | PHP 8.1+ and Laravel 10 |
| Database | MySQL |
| Frontend | Blade, Vite, Tailwind CSS, Alpine.js |
| Authentication | Laravel session guards for users, admins, and drivers |

## Requirements

- PHP 8.1 or later
- [Composer](https://getcomposer.org/)
- Node.js and npm
- MySQL

## Installation

1. Clone the repository and enter the project directory.

   ```bash
   git clone <repository-url>
   cd IT_26
   ```

2. Create your local environment file and configure the database variables in `.env`.

   ```bash
   cp .env.example .env
   ```

   Update these values to match your MySQL installation:

   ```dotenv
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=jgab_express
   DB_USERNAME=root
   DB_PASSWORD=
   ```

3. Install PHP dependencies, generate an application key, and create the database tables.

   ```bash
   composer install
   php artisan key:generate
   php artisan migrate --seed
   ```

4. Install and build the frontend assets.

   ```bash
   npm install
   npm run build
   ```

5. Start the application.

   ```bash
   php artisan serve
   ```

   For frontend development, run the Vite development server in a second terminal:

   ```bash
   npm run dev
   ```

The application will be available at [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Application entry points

| Audience | URL | Purpose |
| --- | --- | --- |
| Visitors | `/track-order` | Look up an order using its tracking number. |
| Administrators | `/admin/login` | Sign in to the dashboard, orders, and warehouse tools. |
| Drivers | `/driver/login` | Sign in to view assigned orders and update delivery progress. |
| New drivers | `/driver/register` | Register a driver account. |

`php artisan migrate --seed` runs the included development seeders. Review and change the seeded credentials in `database/seeders` before deploying or sharing the application.

## Useful commands

| Command | Description |
| --- | --- |
| `php artisan migrate` | Run outstanding database migrations. |
| `php artisan migrate:fresh --seed` | Re-create the development database and run seeders. This deletes existing database data. |
| `php artisan test` | Run the automated test suite. |
| `npm run dev` | Start Vite with hot reload for local frontend development. |
| `npm run build` | Build frontend assets for production. |

## Project structure

```text
app/Http/Controllers/   Application logic for orders, admin, driver, and profile workflows
app/Models/             Eloquent models for orders, customers, drivers, warehouses, and logs
database/migrations/    Database schema and order-tracking fields
database/seeders/       Development data seeders
resources/views/        Blade templates for public, admin, and driver screens
routes/                 Web, API, authentication, and console routes
doc/                    GitHub documentation screenshots
```

## Testing

After installing Composer dependencies and configuring the environment, run:

```bash
php artisan test
```

## Deployment notes

Before a production deployment, set `APP_ENV=production`, set `APP_DEBUG=false`, use strong unique credentials, configure the production database, build assets with `npm run build`, and cache Laravel configuration as appropriate for your environment.
