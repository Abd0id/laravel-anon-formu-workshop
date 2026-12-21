# The Whisper Gallery — Anonymous Forum (Laravel Workshop)

An anonymous forum workshop built on Laravel 12: anyone can post "Whispers" (posts) and others can comment — no accounts, no passwords. The exercise is to wire static Blade views to real controllers, models, and routes.

> **Project status: workshop starter.** The static views, empty resource controllers, models, and migrations are in place, but the wiring is intentionally left as the exercise: `routes/web.php` only serves the default welcome page, `PostController`/`CommentController` methods are empty, the `posts`/`comments` migrations contain only `id` + timestamps, and the Blade forms still contain placeholder comments (e.g. `<!-- FORM_ACTION_TO_STORE_POST -->`). The route table below is the target to implement, not routes that exist today.

## What's in the repository

- `app/Http/Controllers/PostController.php` and `CommentController.php` — empty resource controllers to complete
- `app/Models/Post.php` and `Comment.php` — Eloquent models with factories (`HasFactory`); no `$fillable` or relationships defined yet
- `database/migrations/` — `posts` and `comments` tables (currently only `id` and timestamps; content columns are part of the exercise)
- `database/seeders/` — `PostSeeder`, `CommentSeeder`, and a `DatabaseSeeder` that creates a test user
- `resources/views/posts/` — static `index`, `create`, and `show` (with comments section) Blade views to convert to dynamic Blade
- `Dockerfile` (PHP 8.2 CLI, serves via `php artisan serve` on `$PORT`, default 8000) and `CHEATSHEET.md`

## Target routes (to implement)

| Method | URI | Controller action | Purpose |
|---|---|---|---|
| GET | `/posts` | `PostController@index` | The gallery (list posts) |
| GET | `/posts/create` | `PostController@create` | New whisper form |
| POST | `/posts` | `PostController@store` | Save a whisper |
| GET | `/posts/{id}` | `PostController@show` | Read one whisper + comments |

## Tech stack

- PHP `^8.2`, Laravel `^12.0` (`laravel/framework`, `laravel/tinker`)
- Blade templates; Vite 7, Tailwind CSS 4, and Axios in `package.json`
- SQLite by default (`.env.example` sets `DB_CONNECTION=sqlite`)
- Pest 4 for tests (currently only the default example tests)
- Docker for deployment (e.g. Render, as described in the original workshop notes)

## Getting started

Requirements: PHP 8.2+, Composer, and Node.js/npm.

```bash
git clone https://github.com/Abd0id/laravel-anon-formu-workshop.git
cd laravel-anon-formu-workshop
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate:fresh --seed
npm install
npm run build
php artisan serve
```

Then open <http://127.0.0.1:8000> (currently the default Laravel welcome page until the workshop routes are wired).

Key environment variables (see `.env.example` for the full list): `APP_KEY`, `APP_URL`, `DB_CONNECTION`, `DB_DATABASE`. For a Docker/Render deployment, set `APP_KEY`, `DB_CONNECTION=sqlite`, and `DB_DATABASE` to the SQLite file path inside the container.

## The workshop mission

1. Add content columns to the `posts`/`comments` migrations and `$fillable` + relationships to the models.
2. Implement the controller actions (e.g. `Post::latest()->get()`, `Post::findOrFail($id)`, validated `Post::create(...)`).
3. Register the routes above in `routes/web.php` (`php artisan route:list` shows the current map).
4. Replace the placeholder comments in the Blade views with real directives (`@foreach`, `{{ $post->title }}`, `@csrf`, `@method('DELETE')` where needed).

## Tests

```bash
php artisan test
```
