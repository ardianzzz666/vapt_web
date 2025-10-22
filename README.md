# vapt_web

This is a Laravel + Vue project management application.

Notes:
- Any modification to routing, dependencies, or sitemap will be documented here.

Login:
- Uses Laravel Fortify with Inertia + Vue front-end.
- Routes: `/login` (GET) renders the login page, `/login` (POST) stores credentials via Fortify.

Admin:
- A migration was added to include `is_admin` boolean on `users` table.
- `AdminSeeder` creates an admin user `admin@example.com` / `password`.
- Middleware `EnsureUserIsAdmin` added to protect admin routes.

Run migrations and seeders:

```powershell
php artisan migrate
php artisan db:seed --class=AdminSeeder
```

Register middleware:

1. Ensure `app/Http/Kernel.php` contains the `'admin' => \App\Http\Middleware\EnsureUserIsAdmin::class` alias in `$routeMiddleware`.

Protect admin routes:

Add routes under the `admin` prefix and apply the `admin` middleware, e.g. `routes/web.php` contains an `admin` group.
