# PHP Voting System

A web-based voting application built with PHP and MySQL, with separate portals for voters and administrators.

## Features

- Voter login and single-session voting flow
- Position-based ballots with per-position vote limits (`max_vote`)
- Candidate platform previews before submitting ballots
- Admin dashboard with:
  - positions, candidates, and voters management
  - live vote tally charts
  - votes table and vote reset action
  - printable election result report (PDF via TCPDF)
- Election title configurable from the admin panel (`admin/config.ini`)

## Tech Stack

- PHP (mysqli)
- MySQL / MariaDB
- AdminLTE + Bootstrap + jQuery
- DataTables, iCheck, Chart.js
- TCPDF for result export

## Project Structure

- `index.php`: voter login page
- `home.php`: voter ballot page
- `admin/index.php`: admin login page
- `admin/home.php`: admin dashboard
- `includes/conn.php`, `admin/includes/conn.php`: DB connection config
- `db/votesystem.sql`: database schema + seed admin row
- `admin/config.ini`: election title

## Requirements

- PHP 7.1+ (works with modern 7.x/8.x in most local setups)
- MySQL or MariaDB
- Local server stack (XAMPP, MAMP, WAMP, or Apache/Nginx + PHP)

## Local Setup

1. Place this project in your web root.
   - Example (XAMPP macOS): `/Applications/XAMPP/xamppfiles/htdocs/votesystem`
2. Create database `votesystem`.
3. Import [`db/votesystem.sql`](/Users/rishabhahlawat/Game Dev/code/votesystem/db/votesystem.sql).
4. Update DB credentials if needed in:
   - [`includes/conn.php`](/Users/rishabhahlawat/Game Dev/code/votesystem/includes/conn.php)
   - [`admin/includes/conn.php`](/Users/rishabhahlawat/Game Dev/code/votesystem/admin/includes/conn.php)
5. Start Apache + MySQL.
6. Open app:
   - Voter login: `http://localhost/votesystem/`
   - Admin login: `http://localhost/votesystem/admin/`

## Login Notes

- Seed admin username from SQL dump: `shakti`
- Seed admin password is stored as a hash only (plain text password is not included in the dump).

If you need to reset the admin password:

1. Generate a hash:

```bash
php -r "echo password_hash('NewStrongPassword', PASSWORD_DEFAULT), PHP_EOL;"
```

2. Update DB:

```sql
UPDATE admin SET password = 'PASTE_HASH_HERE' WHERE username = 'shakti';
```

For voter accounts, create them from the admin panel (`Admin > Voters > Add`). The system auto-generates `voters_id` values.

## How Voting Works

- Ballot is built from `positions` ordered by `priority`.
- Each position enforces `max_vote`.
- Submitted selections are stored in `votes` with links to voter, candidate, and position.
- A voter who already has votes recorded cannot vote again.

## Common Admin Tasks

- Change election title: `Dashboard > Config`
- Manage positions/candidates/voters from sidebar menus
- Reset all votes: `Votes > Reset`
- Print results PDF: `Dashboard > Print`

## Troubleshooting

- **DB connection error**: verify host/user/password/database in both `conn.php` files.
- **Blank styles/scripts**: ensure the app is served from a web server and `bower_components/`, `plugins/`, and `dist/` folders are present.
- **Cannot log in as admin**: verify username exists in `admin` table and reset password hash if needed.
- **PDF export not opening**: check PHP output buffering/errors and confirm TCPDF files exist in `tcpdf/`.

## Security Notes (Important)

This codebase is intended for local/lab usage and includes patterns that should be hardened before production use (for example, SQL queries built directly from request input). If deploying publicly, add prepared statements, CSRF protection, stricter validation, and secure session/cookie settings.
