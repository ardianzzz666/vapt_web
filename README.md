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
