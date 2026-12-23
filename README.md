# Vanis

A university course-registration system built as a course project, with both a static HTML prototype (in this repo's root) and a fuller Laravel application (packaged in `vanis.zip`).

## What's here

- `index.html`, `course-registration.html`, `formb.html`, `profile.html`, `result.html` — static HTML/CSS/JS mockups of the course-registration flow (registration form, profile, results).
- `vanis.zip` — the backing Laravel application: student records, course registration, and results, with a MySQL schema (`courses`, `users`, `registered_courses`).
- `vanisProj.pdf` — the project write-up/report.

## Tech stack

- Static prototype: HTML, CSS, vanilla JS
- Laravel app (in the zip): PHP/Laravel, MySQL

## Running it

The static pages can be opened directly in a browser. For the Laravel app, extract `vanis.zip`, run `composer install`, copy `.env.example` to `.env`, set a database, then:

```bash
php artisan migrate
php artisan serve
```

---

Developed by Nfor Nde Nyambi — https://nde.ndetek.com
