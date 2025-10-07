<div align="center">

# 📝 Django Tailwind Blog

### Modern, fast, and responsive blog platform built with Django and Tailwind CSS

[![Django](https://img.shields.io/badge/Django-4.2+-green.svg?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<img src="https://via.placeholder.com/800x400?text=Django+Tailwind+Blog" alt="Django Tailwind Blog Preview" width="600px">

</div>

## 📋 Overview

A minimal, SEO-friendly blog platform built with Django and styled using Tailwind CSS. Features a clean, responsive design, powerful admin interface, and a foundation built for growth and customization. Fast to set up, easy to extend.

## ✨ Features

<table>
  <tr>
    <td>📝 <b>Content Management</b></td>
    <td>Create, edit, publish, and delete blog posts through Django Admin</td>
  </tr>
  <tr>
    <td>📱 <b>Responsive Design</b></td>
    <td>Fully responsive UI with Tailwind's utility-first approach</td>
  </tr>
  <tr>
    <td>🔍 <b>SEO Optimization</b></td>
    <td>Clean URLs, semantic HTML, and meta tag structure for better search visibility</td>
  </tr>
  <tr>
    <td>🛠️ <b>Admin Interface</b></td>
    <td>Powerful Django Admin panel for content and user management</td>
  </tr>
  <tr>
    <td>📂 <b>Organized Structure</b></td>
    <td>Scalable app architecture for future expansion</td>
  </tr>
  <tr>
    <td>⚡ <b>Development Speed</b></td>
    <td>Fast workflow with Tailwind JIT and Django's rapid development features</td>
  </tr>
  <tr>
    <td>🧩 <b>Reusable Components</b></td>
    <td>Template partials and components for consistent UI elements</td>
  </tr>
  <tr>
    <td>📑 <b>Pagination</b></td>
    <td>Built-in support for paginated content (when implemented)</td>
  </tr>
</table>

## 🛠️ Tech Stack

<table>
  <tr>
    <td align="center"><b>Backend</b></td>
    <td>
      • <b>Django</b>: High-level Python web framework<br>
      • <b>Python</b>: Core programming language<br>
      • <b>SQLite/PostgreSQL</b>: Database systems
    </td>
  </tr>
  <tr>
    <td align="center"><b>Frontend</b></td>
    <td>
      • <b>Tailwind CSS</b>: Utility-first CSS framework<br>
      • <b>PostCSS</b>: CSS transformation tool<br>
      • <b>HTML</b>: Django Template Language
    </td>
  </tr>
  <tr>
    <td align="center"><b>Tools</b></td>
    <td>
      • <b>Python virtualenv</b>: Environment isolation<br>
      • <b>pip</b>: Package management<br>
      • <b>Node.js/npm</b>: (Optional) For Tailwind build process
    </td>
  </tr>
</table>

## 📁 Project Structure

```
project_root/
├─ blog/                # Django app (posts, views, models)
├─ core/                # Project settings, URLs, WSGI/ASGI
├─ static/              # Collected static files (generated)
├─ templates/           # Base + component templates
├─ manage.py
├─ requirements.txt
└─ tailwind/            # Tailwind configuration
```

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/blackcoder234/blog-website.git
   cd blog-website
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv .venv
   
   # Windows
   .\.venv\Scripts\Activate.ps1  # PowerShell
   # OR
   .\.venv\Scripts\activate.bat  # Command Prompt
   
   # Linux/macOS
   source .venv/bin/activate
   ```

3. **Upgrade pip (recommended)**
   ```bash
   python -m pip install --upgrade pip
   ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Set up Tailwind CSS (if needed)**
   ```bash
   # If using standalone Tailwind
   npm install
   
   # Build Tailwind CSS
   npx tailwindcss -i ./static/src/input.css -o ./static/dist/output.css --minify
   ```

6. **Apply migrations**
   ```bash
   python manage.py migrate
   ```

7. **Create a superuser**
   ```bash
   python manage.py createsuperuser
   ```

8. **Run the development server**
   ```bash
   python manage.py runserver
   ```

9. Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

## 🔧 Environment Setup (Optional)

Create a `.env` file in the project root:

```
DEBUG=True
SECRET_KEY=your-dev-secret-key
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3  # or postgres url
```

## 📱 Usage

<table>
  <tr>
    <td>🔐 <b>Admin Access</b></td>
    <td>Log in at <code>/admin</code> using your superuser credentials</td>
  </tr>
  <tr>
    <td>✍️ <b>Creating Content</b></td>
    <td>Add posts through the admin panel with title, slug, content, and status</td>
  </tr>
  <tr>
    <td>🏠 <b>Browsing Posts</b></td>
    <td>View your published posts on the homepage, sorted by date</td>
  </tr>
  <tr>
    <td>📄 <b>Post Details</b></td>
    <td>Click on post titles to access the full content on detail pages</td>
  </tr>
  <tr>
    <td>🧰 <b>Common Commands</b></td>
    <td>
      <code>python manage.py makemigrations</code>: Generate migrations<br>
      <code>python manage.py migrate</code>: Apply migrations<br>
      <code>python manage.py collectstatic</code>: Collect static files
    </td>
  </tr>
</table>

## 🌐 Deployment (Render.com)

1. **Push your code to GitHub**

2. **Create a Web Service in Render**
   - Connect your GitHub repository
   - Select the branch to deploy

3. **Configure build settings**
   ```bash
   # Build command
   pip install -r requirements.txt && npm install && npx tailwindcss -i ./static/src/input.css -o ./static/dist/output.css --minify && python manage.py collectstatic --noinput
   
   # Start command
   gunicorn core.wsgi:application --log-file -
   ```

4. **Set environment variables**
   - `DEBUG`: `False`
   - `SECRET_KEY`: `your-production-secret-key`
   - `ALLOWED_HOSTS`: `your-domain.com,www.your-domain.com`
   - `DATABASE_URL`: Your database connection string (if using PostgreSQL)

5. **Create a database** (optional)
   - Add a PostgreSQL instance if needed
   - Update `DATABASE_URL` to point to it

### ✅ Production Checklist

- Set `DEBUG=False`
- Use a strong, unique `SECRET_KEY`
- Configure `ALLOWED_HOSTS` properly
- Ensure static files are served correctly
- Set up database properly and apply all migrations
- Secure admin with strong credentials
- Consider adding SSL/TLS

## 🔮 Future Improvements

- Comment system for reader engagement
- Full-text search functionality
- Tagging and category filtering
- RSS/Atom feed generation
- Newsletter subscription integration
- Dark/light mode toggle
- Image optimization and cloud storage
- Social sharing integration
- Sitemap and improved SEO metadata

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add some amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a pull request

For major changes, please open an issue first to discuss proposed changes.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Made with ❤️ by [Amarnath Bera](https://amarnath404.in)**  
*Visit [amarnath404.in](https://amarnath404.in) for more exciting projects!*

</div>