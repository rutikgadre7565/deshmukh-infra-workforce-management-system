# Deshmukh Infra Workforce Management System (DIWMS)

A production-grade workforce management platform built for **Deshmukh Infra Solution LLP**, a company operating in solar EPC, piling, surveying, civil construction, and infrastructure projects. DIWMS replaces manual attendance registers with a GPS-verified, photo-based digital attendance and workforce management system.

> This is not a college assignment — it is a real operational tool for the company, engineered with production software practices (clean architecture, REST APIs, role-based access, modular backend) and designed to double as a placement-ready portfolio project.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [User Roles](#user-roles)
- [Folder Structure](#folder-structure)
- [Getting Started](#getting-started)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

DIWMS digitizes daily workforce operations across multiple construction/EPC sites:

- GPS-verified, photo-based attendance capture
- Employee, supervisor, and site management
- Daily work reporting from the field
- Leave and salary management
- Real-time dashboards and analytics
- Push notifications for attendance, leave, and salary events

## Key Features

| Category | Capabilities |
|---|---|
| Attendance | GPS verification, selfie capture, auto-late marking, Present/Absent/Half Day/Leave/Late statuses |
| Employee Management | Add/update/delete/search employees, full profile (Aadhaar, PAN, designation, salary, site) |
| Site Management | Add/update/delete sites, assign supervisors and labour, track site status and location |
| Leave Management | Employee leave requests, admin approve/reject workflow |
| Salary | Monthly and attendance-based salary computation, PDF salary slips |
| Daily Work Reports | Supervisor-submitted reports with labour count, work completed, site images, remarks |
| Reporting | Attendance, employee, site, salary, leave, and daily work reports |
| Dashboard | Live cards (total employees, present/absent today, active sites, pending leaves) and trend charts |
| Notifications | FCM push notifications for attendance reminders, leave decisions, salary release, site updates |
| Security | JWT auth, password hashing, role-based authorization, input validation |

## Tech Stack

**Mobile App:** Flutter (Dart)
**Backend:** Node.js, Express.js, REST API
**Database:** PostgreSQL
**Image Storage:** Firebase Storage
**Notifications:** Firebase Cloud Messaging (FCM)
**Auth:** JWT, bcrypt password hashing, role-based authorization
**Tooling:** VS Code, Android Studio, Git/GitHub, Postman, pgAdmin

## System Architecture

```mermaid
flowchart TD
    A[Flutter Mobile App] -->|HTTPS REST API| B[Node.js + Express API]
    B --> C[(PostgreSQL Database)]
    B --> D[Firebase Storage]
    B --> E[Firebase Cloud Messaging]
    F[Admin Web Panel - Phase 2] -->|HTTPS REST API| B
```

Full architecture rationale, data flow, and component responsibilities are documented in [`docs/SRS.md`](docs/SRS.md).

## User Roles

1. **Admin** (Owner / HR / Office Staff) — manages employees, supervisors, labour, sites, attendance, reports, salaries, leave approvals, and dashboard analytics.
2. **Supervisor** — marks attendance, captures GPS + photo, submits daily work reports, views assigned labour and attendance history.
3. **Labour** — logs in, views attendance, views salary, applies for leave, views profile.

## Folder Structure

```
deshmukh-infra-workforce-management-system/
├── backend/            # Node.js + Express REST API
├── mobile_app/         # Flutter application
├── database/           # PostgreSQL schema, migrations, seeds
├── docs/               # SRS, architecture, API docs, diagrams
│   ├── SRS.md
│   ├── diagrams/
│   └── screenshots/
├── README.md
├── CHANGELOG.md
└── LICENSE
```

## Getting Started

> Detailed installation and deployment steps live in `docs/installation-guide.md` (to be added alongside backend scaffolding). Quick start below.

### Prerequisites
- Node.js LTS
- PostgreSQL 14+
- Flutter SDK
- Firebase project (Storage + FCM enabled)

### Backend
```bash
cd backend
npm install
cp .env.example .env   # configure DB, JWT secret, Firebase keys
npm run migrate
npm run dev
```

### Mobile App
```bash
cd mobile_app
flutter pub get
flutter run
```

## Documentation

| Document | Description |
|---|---|
| [SRS](docs/SRS.md) | Full Software Requirements Specification — functional & non-functional requirements, use cases, ER diagram, class diagram, sequence diagrams |
| API Documentation | REST endpoint reference (added with backend scaffolding) |
| Database Documentation | Schema, normalization notes, migrations (added with DB scaffolding) |
| Installation Guide | Local + deployment setup |
| User Manual | End-user guide for Admin / Supervisor / Labour roles |

## Roadmap

**v1.0 (MVP):** Login, role-based access, employee management, site management, GPS + photo attendance, dashboard, reports, daily work reports
**v2.0:** Leave management, salary module, notifications, daily work report enhancements
**v3.0:** Offline attendance + background sync, QR code attendance, face recognition, AI-driven attendance analytics, geo-fencing

## Contributing

This repository follows a `main` / `development` / feature-branch workflow with meaningful, conventional commit messages. See `CONTRIBUTING.md` (to be added) for branch naming and PR conventions.

## License

To be finalized — proprietary license for internal company use recommended, given this is a commercial deployment for Deshmukh Infra Solution LLP rather than an open-source tool.
