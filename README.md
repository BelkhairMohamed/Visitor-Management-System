# Visitor Management System

Web application for registering and tracking visitors at the Ministère de la Justice, built during an internship.
Staff members (admins and agents) register visitors, follow their status from arrival to exit,
view statistics and export reports.

Backend: Laravel 12 REST API with Sanctum authentication. Frontend: React 19 with Vite and Tailwind CSS.

## Features

**Visitors**
- Register a visitor with CIN, name, phone and reason for the visit
- Track status: En attente, then Entré, then Sorti
- Search by name or CIN
- Edit and delete (admins only)

**Dashboard**
- Total visitors, visits today, visits this month
- Monthly visit trend (line chart)
- Most frequent visitors and visits per agent

**History**
- Full list of visits in chronological order
- Filters by status, date range, name or CIN

**Export**
- PDF report of the visitor list (jsPDF)
- CSV export for Excel and other spreadsheets (PapaParse)

## Roles

| Action | Admin | Agent |
|:---|:---:|:---:|
| Add visitors | Yes | Yes |
| View visitors, statistics and history | Yes | Yes |
| Update visitor status | Yes | Yes |
| Export PDF / CSV | Yes | Yes |
| Edit visitor information | Yes | No |
| Delete visitors | Yes | No |

## Tech stack

| Part | Tools |
|:---|:---|
| Backend | Laravel 12, PHP 8.2+, Laravel Sanctum |
| Database | MySQL or MariaDB |
| Frontend | React 19, Vite 6, React Router 7, Axios |
| Interface | Tailwind CSS 4, Recharts, React Toastify |
| Export | jsPDF, jspdf-autotable, PapaParse |

## Project structure

```
Project01/
├── backend/                      Laravel API
│   ├── app/
│   │   ├── Http/Middleware/AdminMiddleware.php
│   │   └── Models/               User.php, Visitor.php
│   ├── database/                 Migrations and seeders
│   └── routes/api.php
├── frontend/                     React application
│   └── src/
│       ├── components/           AddVisitorModal, ProtectedRoute
│       ├── pages/                Home, Login, Dashboard, History, EditVisitor
│       ├── App.jsx
│       └── main.jsx
├── rapports/                     Internship reports
├── visitors.sql                  Database dump (optional)
└── Procfile                      Deployment configuration
```

## Installation

Requirements: PHP 8.2+, Composer, Node.js 18+ with npm, and MySQL or MariaDB.

### Backend

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```

Set the database connection in `backend/.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=gestion_visiteurs
DB_USERNAME=your_username
DB_PASSWORD=your_password

APP_URL=http://localhost:8000
FRONTEND_URL=http://localhost:5173
```

Then create the tables and start the server:

```bash
php artisan migrate
php artisan db:seed      # optional
php artisan serve
```

The API runs on http://localhost:8000.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The application runs on http://localhost:5173. The API address is set to `http://127.0.0.1:8000` in the frontend code.

### Production

```bash
cd frontend
npm run build
```

The build is written to `frontend/dist`. On the server, point Apache or Nginx to `backend/public`.

## API

All routes except register and login need a Sanctum token sent as `Authorization: Bearer <token>`.

| Method | Route | Description | Access |
|:---|:---|:---|:---|
| POST | `/api/auth/register` | Create an account | Public |
| POST | `/api/auth/login` | Log in and get a token | Public |
| POST | `/api/auth/logout` | Log out | Signed in |
| GET | `/api/auth/user` | Current user | Signed in |
| GET | `/api/visitors` | List visitors | Signed in |
| GET | `/api/visitors/{id}` | One visitor | Signed in |
| POST | `/api/visitors` | Add a visitor | Signed in |
| PUT | `/api/visitors/{id}` | Edit a visitor | Admin |
| DELETE | `/api/visitors/{id}` | Delete a visitor | Admin |
| PUT | `/api/visitors/{id}/status` | Change status | Signed in |
| GET | `/api/visitor-stats` | Statistics | Signed in |
| GET | `/api/visitor-history` | History with filters | Signed in |

`/api/visitor-history` accepts `status`, `start_date`, `end_date` and `search` (name or CIN).

## Database

**users**: `id`, `name`, `email` (unique), `password` (bcrypt), `role` (`admin` or `agent`), timestamps

**visitors**: `id`, `name`, `cin` (unique), `phone`, `reason`, `status` (`En attente`, `Entré`, `Sorti`),
`user_id` (agent who registered the visit, references `users.id`), timestamps

## Security

- Passwords hashed with bcrypt
- Token authentication with Laravel Sanctum
- Admin routes protected by `AdminMiddleware`
- Eloquent queries against SQL injection, CSRF and XSS protection from Laravel

## Tests

```bash
cd backend
php artisan test
```

## Context

Internship project carried out for the Ministère de la Justice.
