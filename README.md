# Expenser - Expense Monitor

A multi-user personal expense tracker with one-click expense presets, weekly spending charts and a categorised link logger.

![PHP](https://img.shields.io/badge/PHP-5.x-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-2.1.4-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![AngularJS](https://img.shields.io/badge/AngularJS-1.3-E23237?logo=angularjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-3-7952B3?logo=bootstrap&logoColor=white)
![RedBeanPHP](https://img.shields.io/badge/ORM-RedBeanPHP-B22222)

## Overview

Expenser (shown in the app as **Expense Monitor**) is a personal productivity web app from 2016. I built it on the CodeIgniter skeleton of my earlier [Sanchaar ERP](https://github.com/accessallow/ECApp) project to track my daily spending and keep useful links in one place. The first commit lists what it covered: bill entry (single entries and shortcuts from presets), link logging, categories, password management and multi-user support.

## Features

- **Expense entries**: amount, comment, date and a category tag, stored per user.
- **Presets**: save recurring expenses and log them with one click (`Expense/hitPreset/{id}`). Presets live in the `shortcuts` table.
- **Dashboards**: today's total, all-time total and a line chart of spending over the current and previous four weeks (Google Charts, fed by AngularJS).
- **User categories**: each user keeps their own set of expense categories.
- **Link logger**: save links with notes into "chapters" (folders). Chapters are stored with RedBeanPHP.
- **Multi-user login** with a session per user and a change-password screen.
- The SQL dump in `sql_dumps/expenser.sql` is kept in step with the schema.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | PHP, CodeIgniter 2.1.4 |
| Data access | CodeIgniter Active Record + RedBeanPHP (`application/libraries/rb.php`) |
| Database | MySQL (`expenses`, `shortcuts`, `linklogs`, `chapter`, `product_category`, `users`, `ci_sessions`) |
| Frontend | Bootstrap 3, AngularJS 1.3, jQuery, DataTables, Google Charts |

## Project Structure

```
application/
  controllers/  Expense, ExpensePresets, Shortcut, Logger, Front (login)
                + modules inherited from the Sanchaar ERP base
  models/       expense_model, preset_model, logger_model (RedBean), user_model ...
  views/        expense/, logger/, template/
sql_dumps/
  expenser.sql  database schema + seed data
```

## Getting Started

**Prerequisites:** PHP 5.x, MySQL, Apache (XAMPP/WAMP).

1. Clone into `htdocs/Expenser`.
2. Create a database and import the dump:
   ```bash
   mysql -u root -p -e "CREATE DATABASE expenser"
   mysql -u root -p expenser < sql_dumps/expenser.sql
   ```
3. Set your connection details in `application/config/database.php`, and `base_url` in `application/config/config.php` (default `http://localhost/Expenser/`).
4. Open `http://localhost/Expenser/` (the default controller is `Expense`).

## Author

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
