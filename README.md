<div align="center">

# Django Tailwind Blog

Modern, fast, and responsive blog platform built with Django and styled using Tailwind CSS. Supports clean content management, SEO-friendly pages, and a powerful admin interface with room to grow.

</div>

## Features

- 📝 Create, edit, publish, and delete blog posts
- 📱 Fully responsive UI (Tailwind utility-first design)
- 🔍 SEO-friendly meta structure (clean slugs, semantic HTML)
- 🛠 Django Admin panel for content + user management
- 📂 Organized app structure for scalability
- ⚡ Fast development workflow with Tailwind JIT
- 🧩 Reusable components / templates
- 📑 Pagination-ready (if implemented)
- 🧪 Easy to extend with tests

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Django (Python) |
| Styling | Tailwind CSS + PostCSS |
| Templates | Django Template Language (HTML) |
| Tooling | Python virtualenv / pip |
| Optional | SQLite (default) or PostgreSQL in production |

## Project Structure (Example)

```
project_root/
├─ blog/                # Django app (posts, views, models)
├─ core/                # Project settings, URLs, WSGI/ASGI
├─ static/              # Collected static files (generated)
├─ templates/           # Base + component templates
├─ manage.py
├─ requirements.txt
└─ tailwind/ (if using django-tailwind or custom build pipeline)
```

Note: Adjust to match your actual layout if different.

## Prerequisites

- Python 3.10+ (check with: `python --version`)
- Git
- Node.js + npm (only if customizing Tailwind build manually)

## Installation (Local Development)

PowerShell commands shown for Windows (adapt for macOS/Linux as needed).

```powershell
# 1. Clone the repository
git clone https://github.com/blackcoder234/blog-website.git
cd blog-website

# 2. Create & activate virtual environment
python -m venv .venv
./.venv/Scripts/Activate.ps1

# 3. Upgrade pip (optional but recommended)
python -m pip install --upgrade pip

# 4. Install Python dependencies
pip install -r requirements.txt

# 5. (If Tailwind build required) Install Node deps (example)
# npm install

# 6. Apply database migrations
python manage.py migrate

# 7. Create a superuser (for admin access)
python manage.py createsuperuser

# 8. Run development server
python manage.py runserver
```

Visit: http://127.0.0.1:8000/ and Admin at http://127.0.0.1:8000/admin/

## Tailwind CSS Workflow

Depending on setup:

1. Using a Tailwind integration (e.g., django-tailwind): run its dev watcher (e.g., `python manage.py tailwind start`).
2. Using a standalone PostCSS build: add an npm script like `npm run dev` that calls `postcss` with `tailwind.config.js`.
3. Collect static for production: `python manage.py collectstatic` (after building Tailwind output).

Ensure `TAILWIND_CSS` output file is referenced in your base template.

## Environment Variables (Optional)

Create a `.env` file (if using `python-dotenv` / custom loader) or set system vars:

```
DEBUG=True
SECRET_KEY=your-dev-secret
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3  # or postgres url
```

## Usage

1. Log into the Django Admin to add a post.
2. Fill in title, slug (unique), body/content fields, and publish status.
3. Visit the homepage to see the list of posts.
4. Click a post to view its detail page.
5. Extend templates for categories, tags, archives, etc.

### Common Management Commands

```powershell
python manage.py makemigrations   # Create new migrations
python manage.py migrate          # Apply migrations
python manage.py createsuperuser  # Admin user
python manage.py collectstatic    # Prepare static assets (production)
python manage.py runserver        # Start dev server
```

## Deployment (Render.com Example)

1. Push code to GitHub (public or private).
2. Create a new Web Service in Render.
3. Set Build Command (example):
	- `pip install -r requirements.txt` (and `npm install && npm run build` if Tailwind build required)
4. Set Start Command: `gunicorn core.wsgi:application --log-file -` (adjust project module name)
5. Add Environment Variables (SECRET_KEY, DEBUG=False, ALLOWED_HOSTS, DATABASE_URL, etc.).
6. (If using Postgres) Create a Render PostgreSQL instance and set `DATABASE_URL`.
7. Run `python manage.py collectstatic` via a Render build script or predeploy command.
8. Redeploy after changes.

Alternative hosts: Railway, Fly.io, Heroku (if using container), DigitalOcean App Platform, or a VPS (Docker + Nginx + Gunicorn).

### Production Checklist

- DEBUG=False
- Strong SECRET_KEY
- Allowed hosts configured
- Static files collected
- Database migrated
- Admin protected (strong password / optional 2FA)
- Optional: Configure caching (Redis) and security headers

## SEO Notes

- Use semantic tags: `<article>`, `<header>`, `<main>`
- Set `<title>` and meta description per post
- Human-readable slugs
- Add Open Graph tags for social sharing later

## Future Improvements

- Comment system (custom or django-contrib-comments)
- Full-text search (Postgres `search_vector` or django-haystack)
- Tagging & categories
- RSS feed generation
- Newsletter / email subscriptions
- Dark mode toggle
- Image optimization & media uploads
- Sitemap + Open Graph / Twitter Card metadata

## Contributing

Pull requests welcome. For major changes, open an issue first to discuss the proposal.

## License

This project is licensed under the terms of the license found in the `LICENSE` file.

---

Happy building! If you improve this project, consider sharing your enhancements.

