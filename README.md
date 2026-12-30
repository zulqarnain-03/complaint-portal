# MCQser (QuizMaster) — Laravel Online MCQ Quiz & Student Assessment Platform

![Laravel 12](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=flat&logo=laravel&logoColor=white)
![PHP 8.2+](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=flat&logo=php&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Vite 7](https://img.shields.io/badge/Vite-7.x-646CFF?style=flat&logo=vite&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=flat)

**MCQser (QuizMaster)** is an open-source, classroom-ready **online MCQ quiz platform and student assessment portal** built with **Laravel 12** and **PHP 8.2+**. Designed for teachers, institutes, and students, it streamlines multiple-choice exam creation, timed online testing, anti-cheating enforcement, instant grading, bulk CSV question/student imports, and one-click CSV result exports.

> **Project Credit:** This application is **designed by one of my students, zulqarnain Abbasi** ([SoulWP](https://soulwp.com)), and published here as part of our student project showcase.

---

## Table of Contents

- [Why MCQser / QuizMaster?](#why-mcqser--quizmaster)
- [Key Features](#key-features)
  - [Student Experience](#student-experience)
  - [Exam Integrity & Anti-Cheating Controls](#exam-integrity--anti-cheating-controls)
  - [Admin & Classroom Management Pack](#admin--classroom-management-pack)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation & Local Setup](#installation--local-setup)
- [Creating an Admin Account](#creating-an-admin-account)
- [Bulk CSV Import & Export Formats](#bulk-csv-import--export-formats)
- [Application Routes Overview](#application-routes-overview)
- [Included Companion Module (`task-manager`)](#included-companion-module-task-manager)
- [Credits & Attribution](#credits--attribution)
- [License](#license)

---

## Why MCQser / QuizMaster?

Running classroom MCQ tests manually is slow, error-prone, and difficult to grade at scale. **MCQser (QuizMaster)** provides a lightweight, self-hosted Laravel quiz management system that works out of the box with SQLite or MySQL:

- **For Teachers & Admins:** Upload entire question banks and class rosters via CSV in seconds, publish quizzes on schedule, monitor attempts, and download ranked grade sheets as CSV files.
- **For Students:** Register or log in with classroom credentials, filter published quizzes by category, take distraction-free timed MCQ exams on desktop or mobile, and immediately view scores and historical progress.

---

## Key Features

### Student Experience
- **Modern Responsive Landing Page:** Interactive homepage with a live sample MCQ preview widget, scroll-reveal animations, and subject categories (*Computer Science*, *Mathematics*, *General Knowledge*, and custom categories).
- **Student Authentication & Dashboard:** Dedicated registration, login, and student dashboard with quick access to available quizzes and personal attempt history.
- **Category-Filtered Quiz Catalog:** Browse published quizzes filtered by topic/category.
- **Focused Question-by-Question UI:** Clean MCQ interface with a live progress bar, option selection (`A`–`D`), and mobile-friendly layout.
- **Instant Results & Quiz History:** Immediate score and percentage calculation upon completion, with all completed attempts stored in **My Quiz History**.

### Exam Integrity & Anti-Cheating Controls
- **Single-Attempt Enforcement:** Classroom rule prevents a student from retaking an already completed quiz and redirects them to their recorded result.
- **Live Countdown Timer + Server-Side Validation:** Displays a sticky countdown timer (turns red under 60 seconds) and auto-submits when time expires. Time limits are also enforced server-side in `QuizAttemptController` even if JavaScript is disabled.
- **Tab-Switch Detection:** Uses the browser `visibilitychange` event to warn and automatically submit the quiz if the student leaves the active tab/window during a timed exam.
- **Back-Button Lock:** Prevents navigating backward to alter previously submitted answers.
- **Sequential Locking & Concurrency Safety:** Uses database row locking (`lockForUpdate()`) inside transactions to guarantee questions are answered strictly in order and each question can only be submitted once.

### Admin & Classroom Management Pack
- **Admin Dashboard Analytics:** Real-time counts for **Total Students**, **Total Quizzes**, and **Completed Attempts**.
- **Full Quiz Management:** Create, edit, delete, set quiz duration (1–180 minutes), assign categories, and **Publish / Unpublish** quizzes on demand.
- **Full MCQ Question Management:** Add, edit, and delete 4-option multiple-choice questions (`option_a` through `option_d` + `correct_option`).
- **Bulk Questions CSV Import:** Import dozens or hundreds of MCQ questions into any quiz in a single upload with transactional saves and row-by-row validation feedback.
- **Bulk Students CSV Import:** Provision an entire class of student accounts from a single CSV file with automatic duplicate-email skipping and validation error reporting.
- **Quiz Results Dashboard & CSV Export:** Review all student attempts, remove individual attempt records if needed, and export quiz results sorted by highest score directly to CSV.
- **Role-Based Access Control (RBAC):** Custom `EnsureUserIsAdmin` middleware protects all teacher/admin endpoints.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend Framework** | Laravel 12 (`laravel/framework: ^12.0`) |
| **Language** | PHP `^8.2` |
| **Frontend & Styling** | Laravel Blade Templates, Tailwind CSS v4 (`@tailwindcss/vite`), Vanilla JS |
| **Asset Bundler** | Vite 7 (`laravel-vite-plugin`) |
| **Database** | SQLite (default) / MySQL / MariaDB / PostgreSQL |
| **Testing & Tooling** | PHPUnit 11, Laravel Pint, Laravel Pail, Laravel Breeze |

---

## Project Structure

```text
mcqser/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/
│   │   │   │   ├── QuizResultController.php    # View, delete & CSV export quiz results
│   │   │   │   ├── StudentController.php       # List & remove student accounts
│   │   │   │   └── StudentImportController.php # Bulk CSV student registration
│   │   │   ├── AuthController.php              # Register, login, logout
│   │   │   ├── DashboardController.php         # Role-based admin/student dashboards
│   │   │   ├── QuestionController.php          # Question CRUD & bulk CSV import
│   │   │   ├── QuizAttemptController.php       # Timed attempts, anti-cheat & grading
│   │   │   ├── QuizController.php              # Quiz CRUD, filtering & publish toggle
│   │   │   └── QuizHistoryController.php       # Student completed attempt history
│   │   └── Middleware/
│   │       └── EnsureUserIsAdmin.php           # Admin-only route protection
│   └── Models/
│       ├── Question.php
│       ├── Quiz.php
│       ├── QuizAttempt.php
│       ├── Task.php
│       └── User.php
├── database/
│   ├── migrations/                             # Users, roles, quizzes, questions, attempts, tasks
│   └── seeders/
├── resources/views/
│   ├── admin/                                  # Results, student list & CSV import views
│   ├── auth/                                   # Login & registration views
│   ├── dashboard/                              # Admin & student dashboards
│   ├── partials/                               # Shared topbar partial
│   └── *.blade.php                             # Welcome, quizzes, attempt, result & history pages
├── routes/web.php                              # Full web route definitions
└── task-manager/                               # Companion Laravel Task Manager mini-project
```

---

## Installation & Local Setup

### Prerequisites
- **PHP 8.2+** (with `pdo_sqlite` or `pdo_mysql`, `mbstring`, `openssl`, `fileinfo` extensions)
- **Composer**
- **Node.js 18+ & npm**

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Saad-Abbasi/mcqser.git
   cd mcqser
   ```

2. **Install PHP and JavaScript dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Configure the environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   By default, `.env.example` uses SQLite (`DB_CONNECTION=sqlite`). Create the SQLite database file if it does not already exist:
   ```bash
   touch database/database.sqlite
   ```
   *(Alternatively, configure MySQL/PostgreSQL credentials inside `.env`.)*

4. **Run database migrations**
   ```bash
   php artisan migrate
   ```

5. **Build frontend assets and start the server**
   ```bash
   npm run build
   php artisan serve
   ```
   Or run the full Laravel development workflow (server, queue, logs, and Vite HMR):
   ```bash
   composer run dev
   ```

6. Open `http://127.0.0.1:8000` in your browser.

---

## Creating an Admin Account

New sign-ups via `/register` are assigned the `student` role by default. To promote a user to `admin`, register an account and update its role using Laravel Tinker:

```bash
php artisan tinker
```
```php
$user = App\Models\User::where('email', 'zulqarnain.ajk.01@gmail.com')->first();
$user->role = 'admin';
$user->save();
```

---

## Bulk CSV Import & Export Formats

### 1. Import MCQ Questions (`POST /quizzes/{quiz}/questions/import`)
Upload a `.csv` or `.txt` file (up to 5 MB) with 6 columns (`correct_option` must be `A`, `B`, `C`, or `D`):

```csv
question_text,option_a,option_b,option_c,option_d,correct_option
"Which data structure follows FIFO?",Stack,Queue,Tree,Graph,B
"What does HTTP stand for?",HyperText Transfer Protocol,High Transfer Text Process,Hyperlink Text Tool,Host Transfer Protocol,A
```

### 2. Import Students (`POST /admin/students/import`)
Upload a `.csv` or `.txt` file (up to 5 MB) with 3 columns (minimum password length: 4 characters):

```csv
name,email,password
Ali Khan,ali@example.com,pass1234
Sara Ahmed,sara@example.com,pass1234
```

### 3. Export Quiz Results (`GET /admin/quiz-results/{quiz}/export`)
Downloads `quiz-{id}-results.csv` ranked from highest to lowest score with columns:
`Name,Email,Score,Total,Percent,Submitted`

---

## Application Routes Overview

| Role | Method & Endpoint | Purpose |
| :--- | :--- | :--- |
| Public | `GET /` | Landing page with interactive sample quiz |
| Public | `GET /quizzes` | Browse published quizzes (supports `?category=...`) |
| Auth | `GET /dashboard` | Role-aware Student or Admin dashboard |
| Student | `GET /quizzes/{quiz}/attempt` | Start or resume a timed MCQ quiz attempt |
| Student | `POST /quizzes/{quiz}/attempt` | Submit an answer for the current question |
| Student | `POST /quizzes/{quiz}/attempt/timeout` | Auto-submit quiz on timeout or tab switch |
| Student | `GET /quiz-attempts/{attempt}/result` | View completed quiz score and percentage |
| Student | `GET /quiz-history` | View personal history of completed quizzes |
| Admin | `GET /quizzes/create` | Manage quizzes & create new quizzes |
| Admin | `POST /quizzes/{quiz}/toggle-publish` | Publish or unpublish a quiz |
| Admin | `GET /quizzes/{quiz}/questions` | Manage MCQ questions for a quiz |
| Admin | `GET /quizzes/{quiz}/questions/import` | Bulk import MCQ questions via CSV |
| Admin | `GET /admin/students` | View & manage registered students |
| Admin | `GET /admin/students/import` | Bulk import students via CSV |
| Admin | `GET /admin/quiz-results` | Review all student quiz attempts |
| Admin | `GET /admin/quiz-results/{quiz}/export` | Export ranked quiz results as CSV |

---

## Included Companion Module (`task-manager`)

This repository also includes a standalone Laravel mini-project in [`task-manager/`](./task-manager) implementing a CRUD **Task Manager** (`tasks` resource routes) built during the learning process.

---

## Credits & Attribution

- **Designed & Developed by:** **Sayam Abbasi** — Student of **Saad Abbasi** ([SoulWP](https://soulwp.com))
- **Maintained & Published by:** [Saad Abbasi](https://github.com/Saad-Abbasi)

---

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
