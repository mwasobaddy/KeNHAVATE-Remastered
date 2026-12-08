# KeNHAVATE

An idea and innovation management platform built for the Kenya National Highways Authority. Staff submit ideas, reviewers classify and score them, and promising ideas move into collaboration, change requests and intellectual property protection.

## Status

This repository is the Laravel and React rebuild. It is complete but **not deployed**, because KeNHA restricted third-party hosting after the first version.

The original version was built solo in PHP and JavaScript and launched in September 2023 by the Cabinet Secretary for Roads and Transport, Kipchumba Murkomen. It reached more than 100 registered users, 15 reviewed ideas and one challenge with more than 10 participants.

## What it does

- **Idea lifecycle.** Draft, submit, classify, assign reviewers, review, decide, track progress, request a revision and resubmit.
- **Collaboration.** Staff ask to join an idea or work with its owner. Requests are approved or rejected with a record of the decision.
- **Change requests.** Proposed edits to an idea are reviewed separately, then approved, rejected or hidden without overwriting the original.
- **Intellectual property.** IP documents and rights are attached to an idea, alongside supporting documents and invitations.
- **Points and leaderboard.** Submissions, reviews and other contributions earn points. Every movement is kept as a transaction.
- **Access.** Email OTP, Google sign-in, onboarding, terms acceptance, roles and permissions.
- **Administration.** Directorates, departments, regions, idea categories, classifications, contract types and point values are configurable.
- **Support and audit.** Bug reports with attachments, a review queue and an audit log for sensitive actions.
- **Public pages.** Landing page and a how-it-works page for staff who have not signed in.

## Stack

- Laravel 13, PHP 8.4, MySQL
- Inertia v3, React 19, TypeScript, Tailwind CSS 4
- Laravel Fortify, Socialite, Sanctum, Reverb and Wayfinder
- Resend for email, including OTP delivery
- `spatie/laravel-permission`
- Radix UI and Headless UI components
- Pest, Pint and ESLint

## A decision worth explaining: separate records, not overwritten fields

Reviews, collaboration requests and change requests are first-class records with their own status and reviewer. An approved change does not erase what the idea said before. That costs a little more schema, but it gives the authority a readable history of who proposed what, who approved it, and when. For an innovation programme, that history is the point.

## Getting started

Requirements: PHP 8.4, Composer, Node 22, and MySQL or SQLite.

```bash
composer setup
composer run dev
```

`composer setup` installs dependencies, creates `.env`, generates the key, migrates, and builds the front end.

Set these in `.env` before signing in:

- `APP_URL` and the `DB_*` values
- Mail credentials for OTP delivery, or `MAIL_MAILER=log` for local testing
- Google OAuth credentials if Google sign-in is needed
- Reverb credentials if the websocket server is running

## Tests and checks

```bash
composer test
composer ci:check
```

`composer test` runs Pint and the Pest suite. `composer ci:check` adds frontend lint, format and TypeScript checks.

## Limitations

- No public demo. The build is not hosted.
- OTP sign-in needs working mail credentials.
- Reverb needs a separate websocket process in production.
- The platform was written for KeNHA's internal structure, so the seeded directorates, departments and roles are specific to that organisation.

## Author

Kelvin Mwangi Wanjohi, Nairobi, Kenya.

- Email: kelvinramsiel@gmail.com
- LinkedIn: [linkedin.com/in/kelvin-mwangi-wanjohi](https://www.linkedin.com/in/kelvin-mwangi-wanjohi)
- GitHub: [github.com/mwasobaddy](https://github.com/mwasobaddy)
