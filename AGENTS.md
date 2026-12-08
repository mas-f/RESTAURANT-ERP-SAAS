# AGENTS.md

## What this repo is

- Multi-tenant restaurant ERP SaaS (QR ordering, KDS, POS, inventory, finance, HR) per `PRD.md`. Docs and user-facing copy are Indonesian.
- The code is still a bare Laravel skeleton: only the `/` welcome route, the `User` model, and default auth-less migrations. No tenancy, modules, or ERP domain code exists yet — do not assume it does or "fix" it as if it were missing.
- `PRD.md` is the product source of truth. It requires analysis/design and explicit user approval before implementation, and a modular monolith with `app/Modules/*` (proposed, not created). Ask before inventing business rules.

## Stack (verified)

Laravel 13.45 · PHP 8.4 · Pest 5 · Tailwind 4 (via `@tailwindcss/vite`) · Vite 8 · SQLite.

## Commands

```sh
composer setup          # install, .env, key, migrate, npm install, build
composer dev            # = php artisan dev: serve + queue:listen + vite, concurrently
php artisan test --compact
php artisan test --compact tests/Feature/ExampleTest.php
php artisan test --compact --filter=testName
composer test           # config:clear then artisan test
vendor/bin/pint         # format (see gotcha below)
npm run build           # or npm run dev
```

- **No git repo**, so `vendor/bin/pint --dirty` fails with "only available when using Git". Pass paths (`vendor/bin/pint app tests`) or run it with no args.
- `composer update` runs `boost:update`, which regenerates Laravel Boost's guideline block in this file.

## Testing quirks

- `phpunit.xml` forces `sqlite` / `:memory:` and `array`/`sync` drivers; tests need no external services.
- `RefreshDatabase` is commented out in `tests/Pest.php`; opt in per test or file when touching the DB.
- Pest style: no class wrappers; feature tests in `tests/Feature`, unit tests in `tests/Unit`. Test output is agent-optimized JSON via `laravel/pao`.

## Architecture gotchas

- Only `routes/web.php` is registered (`bootstrap/app.php`). There is no `routes/api.php` and no API middleware — PRD APIs require wiring `api:` there first.
- `.env` uses SQLite (`database/database.sqlite`) plus database-backed session/cache/queue. Run `php artisan migrate` after a fresh clone; queued work needs `php artisan queue:listen` (included in `composer dev`).
- Tailwind 4 is configured in CSS (`@theme` in `resources/css/app.css`); there is no `tailwind.config.js`. `resources/js/app.js` is empty.
- No auth starter kit (Breeze/Fortify/Livewire) is installed.

## UI templates (`templete/`, not app code)

- `templete/` holds five reference screens as static `code.html` mockups (`admin_analytics_stok_bahan`, `customer_qr_order_meja_a01`, `kasir_billing_pos_meja_a01`, `kitchen_display_system_kds`) using Tailwind CDN + Material Symbols, with Indonesian copy. Treat them as visual references to port into Blade, not as app code.
- `templete/gustopos_restoflow/DESIGN.md` is the design-token source (Material 3 colors, Plus Jakarta Sans/Inter type scale, spacing). Move tokens into `resources/css/app.css` `@theme` instead of shipping the CDN `tailwind.config`.

## Tooling and conventions

- Laravel Boost MCP is configured in `opencode.json` (`php artisan boost:mcp`); prefer its tools for DB schema/queries, logs, and docs search.
- Domain skills live in `.agents/skills/` (`laravel-best-practices`, `testing-best-practices`, `tailwindcss-development`, `infer-conventions`); load the relevant one before that kind of work.
- Do not add dependencies, top-level folders, or documentation files without approval.
- No CI, no `.ai/rules` directory, and no git repository in this workspace.
