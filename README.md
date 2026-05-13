# AD-Deen Engineering ERP Suite

A single-page ERP management system with 7 integrated modules — CRM, Accounting, Inventory, Procurement, Payroll, Engineering, and Invoicing. Data persisted via SQLite with a RESTful Node.js backend.

## Features

- **Dashboard** — Real-time KPI cards across all modules
- **CRM** — Contacts, leads, opportunities, pipeline, activities
- **Accounting** — Chart of accounts, journal entries, receivables, payables, trial balance, reports
- **Inventory** — Products, stock movements, warehouse layout, categories, suppliers, analytics
- **Procurement** — Vendors, purchase orders, requisitions, receiving records, contracts
- **Payroll** — Employees, payroll runs, benefits, time records
- **Engineering** — Projects with inline task list + duration tracking, Gantt chart, team members, code repositories, analytics
- **Planner** — Monthly calendar with events, project milestone overlay
- **Invoicing** — Quotations (with email sending) and invoices with PDF printing
- **Multi-User** — Role-based access (admin/staff), per-user data isolation
- **Dark Mode** — Toggle in the top bar, persists via localStorage
- **Online Presence** — Live user count shown in sidebar
- **Print to PDF** — All report and detail views

## Quick Start

```bash
cd backend
npm install
node server.js
```

Open **http://localhost:3001** in your browser.

## Login Credentials

| Username | Password | Role  |
|----------|----------|-------|
| admin    | admin123 | Admin |
| demo     | demo123  | Staff |
| staff    | staff123 | Staff |

- **Admin** — full access to all 9 modules
- **Staff** — restricted to Dashboard, Engineering, Planner, Invoicing

## Project Structure

```
CRM/
├── index_CRM.html          # Single-page application (all CSS + JS)
├── backend/
│   ├── server.js           # Express API server (port 3001)
│   ├── db.js               # SQLite schema, migrations, seed data
│   ├── package.json
│   └── crm.db              # SQLite database (auto-created)
└── README.md
```

## Architecture

### Frontend
All-in-one HTML file. Each module is an IIFE that exports a `render()` function to `window`. The app controller (`moduleMap`) routes nav clicks to the appropriate module renderer.

Script load order:
1. Core (API helper, modal, notifications, theme, permissions, login)
2. Dashboard → CRM → Accounting → Inventory → Procurement → Payroll → Engineering → Planner → Invoicing
3. App controller (nav routing)

### Backend
Express server on port 3001. Generic CRUD routes for 30+ tables using a `tables.forEach()` pattern. Auth via JWT with per-user `created_by` filtering for data isolation.

### Data Isolation
Every table has a `created_by TEXT` column. All queries filter by `req.userId` extracted from the JWT. Each user has their own workspace.

## API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/login` | No | Returns JWT + user info |
| GET/POST/PUT/DELETE | `/api/:table` | Yes | Generic CRUD (30+ tables) |
| POST | `/api/heartbeat` | Yes | Keep online session alive |
| GET | `/api/online-users` | Yes | List currently active users |
| GET | `/api/dashboard` | Yes | Aggregated KPI data |
| POST | `/api/send-quotation/:id` | Yes | Email a quotation via SMTP |

## Email Configuration

1. Click the **gear icon** (⚙) in the sidebar footer
2. Add one or more SMTP configurations (name, email, host, port, password)
3. From any quotation, click the **envelope icon** (✉) to send
4. Select which sender profile to use from the dropdown

For Gmail, use an [App Password](https://support.google.com/accounts/answer/185833) on port 587.

## Dark Mode

Click the **moon/sun icon** in the top bar (next to the messages bell). Preference is saved in localStorage and restored on page reload.

## Permissions

- **Staff** users see only: Dashboard, Engineering, Planner, Invoicing
- **Admin** users see all modules
- Role is assigned per user in the database (`users.role` column)

## Technology Stack

- **Frontend**: Vanilla JS, CSS custom properties, Font Awesome 6
- **Backend**: Express 4, sql.js, bcryptjs, jsonwebtoken, nodemailer
- **Database**: SQLite (via sql.js WASM)
- **Font**: Inter (Google Fonts)
