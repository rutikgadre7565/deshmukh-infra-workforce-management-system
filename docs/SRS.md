# Software Requirements Specification (SRS)
## Deshmukh Infra Workforce Management System (DIWMS)

**Version:** 1.0
**Prepared for:** Deshmukh Infra Solution LLP
**Document status:** Draft — Version 1.0 scope

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [System Features / Functional Requirements](#3-system-features--functional-requirements)
4. [External Interface Requirements](#4-external-interface-requirements)
5. [Non-Functional Requirements](#5-non-functional-requirements)
6. [Use Case Diagram](#6-use-case-diagram)
7. [Entity-Relationship (ER) Diagram](#7-entity-relationship-er-diagram)
8. [Class Diagram](#8-class-diagram)
9. [Sequence Diagrams](#9-sequence-diagrams)
10. [Appendix](#10-appendix)

---

## 1. Introduction

### 1.1 Purpose
This document specifies the functional and non-functional requirements for the Deshmukh Infra Workforce Management System (DIWMS), a mobile-first platform for managing attendance, employees, sites, leave, salary, and daily work reporting for Deshmukh Infra Solution LLP. It is intended for the development team, project guide/reviewers, and future contributors as the authoritative reference for what the system must do.

### 1.2 Scope
DIWMS replaces manual paper attendance registers with a digital, GPS-verified, photo-based attendance system, combined with employee, site, leave, salary, and reporting modules. The system consists of:

- A **Flutter mobile application** used by Admins, Supervisors, and Labour.
- A **Node.js/Express REST API backend** with **PostgreSQL** persistence.
- **Firebase Storage** for attendance/site photos and **Firebase Cloud Messaging** for push notifications.
- A future **Admin Web Panel** (post-v1.0) consuming the same REST API.

Version 1.0 scope is intentionally focused to ship a polished, working product rather than a broad but shallow one. Salary management, offline mode, face recognition, QR attendance, and AI analytics are explicitly deferred to later versions (see §1.5 Version Plan).

### 1.3 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|---|---|
| Admin | Company owner / HR / office staff with full system access |
| Supervisor | Field-level user responsible for marking labour attendance and submitting site reports |
| Labour | Field worker whose attendance, salary, and leave are tracked |
| EPC | Engineering, Procurement, and Construction |
| JWT | JSON Web Token, used for stateless authentication |
| FCM | Firebase Cloud Messaging |
| GPS | Global Positioning System |
| SRS | Software Requirements Specification |

### 1.4 References
- Project overview and module specification provided by Deshmukh Infra Solution LLP stakeholders (internal planning document).
- IEEE 830 SRS structure, adapted for an agile mobile/backend project.

### 1.5 Version Plan

| Version | Scope |
|---|---|
| **v1.0 (this document's primary scope)** | Login, role-based access, employee management, site management, GPS + photo attendance, dashboard, reports, daily work reports |
| v2.0 | Leave management, salary module, notifications, enhanced daily work reporting |
| v3.0 | Offline attendance + background sync, face recognition, QR attendance, AI attendance analytics, geo-fencing |

---

## 2. Overall Description

### 2.1 Product Perspective
DIWMS is a new, standalone system (not an extension of an existing product). It follows a client-server architecture: the Flutter mobile app is the primary client, communicating over HTTPS with a Node.js/Express REST API backed by PostgreSQL. Media assets (attendance selfies, site photos) are stored in Firebase Storage; the API stores references (URLs) to these assets rather than binary blobs, keeping the relational database lean. A web-based Admin Panel is planned for a later phase, consuming the same API — meaning the API must remain UI-agnostic from day one.

### 2.2 User Classes and Characteristics

| Role | Technical proficiency | Primary device | Core needs |
|---|---|---|---|
| Admin | Moderate (office staff) | Mobile app (v1.0), web panel (later) | Oversight, reporting, approvals, configuration |
| Supervisor | Basic-to-moderate, field-based | Mobile app (Android, primarily on-site) | Fast attendance marking, GPS/photo capture, minimal friction |
| Labour | Basic | Mobile app | Simple, read-mostly views: attendance, salary, leave, profile |

### 2.3 Operating Environment
- Mobile app: Android (primary target; iOS support is a future consideration), built with Flutter.
- Backend: Node.js/Express, deployable to any standard Linux-based host or cloud VM.
- Database: PostgreSQL 14+.
- External services: Firebase (Storage, FCM), Google Maps (GPS/location display).

### 2.4 Design and Implementation Constraints
- Must run in real field conditions: variable network quality on construction/EPC sites (offline support deferred to v3.0, but v1.0 must degrade gracefully on poor connectivity).
- GPS accuracy depends on device hardware and site conditions (open sky vs. covered structures).
- Role-based authorization must be enforced server-side, not just hidden in the UI.
- Database schema must be normalized and support future modules (salary, leave, offline sync) without major redesign.

### 2.5 Assumptions and Dependencies
- Supervisors and labour are provisioned with valid login credentials by an Admin (no public self-registration).
- Devices used in the field have a working camera and GPS module.
- The company provides Firebase project credentials and Google Maps API access.

---

## 3. System Features / Functional Requirements

Each feature is listed with an ID, description, and key functional requirements (FR).

### 3.1 Authentication Module
**Description:** Secure login and session handling for all three roles.

- **FR-1.1:** The system shall allow users to log in using registered mobile number/employee ID and password.
- **FR-1.2:** The system shall issue a JWT on successful login and require it for all authenticated endpoints.
- **FR-1.3:** The system shall support "Forgot Password" via a secure reset mechanism.
- **FR-1.4:** The system shall allow authenticated users to change their password.
- **FR-1.5:** The system shall invalidate sessions on logout.
- **FR-1.6:** The system shall enforce role-based access control (Admin / Supervisor / Labour) on every protected endpoint.

### 3.2 Employee Management (Admin)
**Description:** Full CRUD lifecycle for employee records.

- **FR-2.1:** Admin shall be able to add an employee with: Employee ID, Name, Mobile, Address, Aadhaar, PAN, Designation, Salary, Joining Date, Site, Status.
- **FR-2.2:** Admin shall be able to update, delete, and search employee records.
- **FR-2.3:** Admin shall be able to view full employee details, including assigned site and attendance summary.
- **FR-2.4:** The system shall validate Aadhaar/PAN format before saving.

### 3.3 Site Management (Admin)
**Description:** Management of physical project sites.

- **FR-3.1:** Admin shall be able to add, update, and delete sites with location data.
- **FR-3.2:** Admin shall be able to assign supervisors and labour to a site.
- **FR-3.3:** The system shall track site status (Active / Inactive / Completed).

### 3.4 Attendance Module
**Description:** Core GPS- and photo-verified attendance capture.

- **FR-4.1:** Supervisor shall mark attendance for assigned labour, capturing GPS coordinates, accuracy, and timestamp.
- **FR-4.2:** The system shall require an attendance photo at the time of marking.
- **FR-4.3:** The system shall support attendance statuses: Present, Absent, Half Day, Leave, Late.
- **FR-4.4:** The system shall automatically mark an entry as "Late" if submitted after a configurable cutoff time.
- **FR-4.5:** The system shall reject attendance submissions with GPS accuracy below a configurable threshold (flag for review rather than silently accept).

### 3.5 Leave Management (v2.0)
- **FR-5.1:** Labour/Employee shall be able to apply for leave with date range and reason.
- **FR-5.2:** Admin shall be able to approve or reject leave requests.

### 3.6 Salary Module (v2.0)
- **FR-6.1:** The system shall compute monthly salary based on attendance records.
- **FR-6.2:** The system shall generate a downloadable salary slip in PDF format.

### 3.7 Daily Work Report (Supervisor)
- **FR-7.1:** Supervisor shall submit a daily work report including number of labour present, work completed, site images, and remarks.
- **FR-7.2:** Admin shall be able to view daily work reports filtered by site and date.

### 3.8 Reporting Module
- **FR-8.1:** The system shall generate Attendance, Employee, Site, Salary, Leave, and Daily Work reports.
- **FR-8.2:** Reports shall be filterable by date range, site, and employee.

### 3.9 Dashboard (Admin)
- **FR-9.1:** The dashboard shall display live counters: Total Employees, Total Labour, Present Today, Absent Today, Active Sites, Pending Leaves.
- **FR-9.2:** The dashboard shall display attendance trend, employee distribution, and site distribution charts.

### 3.10 Notifications (v2.0)
- **FR-10.1:** The system shall send push notifications via FCM for attendance reminders, leave approval/rejection, salary release, and site updates.

---

## 4. External Interface Requirements

### 4.1 User Interfaces
- Flutter mobile app with distinct navigation flows per role (Admin / Supervisor / Labour).
- Future web-based Admin Panel consuming the same REST API.

### 4.2 Hardware Interfaces
- Device GPS module (for location capture).
- Device camera (for attendance selfies and site photos).

### 4.3 Software Interfaces
- **PostgreSQL** — primary relational data store.
- **Firebase Storage** — photo/image storage, referenced by URL from PostgreSQL records.
- **Firebase Cloud Messaging** — push notification delivery.
- **Google Maps API** — GPS coordinate display and geolocation context.

### 4.4 Communication Interfaces
- REST API over HTTPS, JSON request/response bodies, JWT bearer-token authentication on protected routes.

---

## 5. Non-Functional Requirements

| Category | Requirement |
|---|---|
| Security | JWT-based auth, bcrypt password hashing, role-based authorization, server-side input validation on all endpoints |
| Performance | Attendance submission (including photo upload) should complete within a few seconds on typical 4G connectivity |
| Scalability | Normalized schema and modular backend to support additional sites, employees, and future modules (salary, leave, offline sync) without redesign |
| Maintainability | Clean, modular Express architecture (routes/controllers/services/models), consistent naming conventions, documented API |
| Reliability | Graceful handling of network failures during attendance submission (e.g. clear error state; local retry logic considered for v1.0, full offline queue deferred to v3.0) |
| Usability | Supervisor attendance flow optimized for speed — minimal taps in field conditions |
| Auditability | Attendance and leave-approval actions should be timestamped and attributable to the acting user |

---

## 6. Use Case Diagram

```mermaid
graph TD
    Admin((Admin))
    Supervisor((Supervisor))
    Labour((Labour))

    Admin --> UC1[Manage Employees]
    Admin --> UC2[Manage Sites]
    Admin --> UC3[View Reports]
    Admin --> UC4[View Dashboard]
    Admin --> UC5[Approve/Reject Leave]

    Supervisor --> UC6[Mark Attendance]
    Supervisor --> UC7[Capture GPS + Photo]
    Supervisor --> UC8[Submit Daily Work Report]
    Supervisor --> UC9[View Assigned Labour]

    Labour --> UC10[View Attendance]
    Labour --> UC11[View Salary]
    Labour --> UC12[Apply for Leave]
    Labour --> UC13[View Profile]

    UC6 --> UC7
```

---

## 7. Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    USER {
        int user_id PK
        string name
        string mobile
        string password_hash
        string role
        string status
    }
    EMPLOYEE {
        int employee_id PK
        int user_id FK
        string address
        string aadhaar
        string pan
        string designation
        decimal salary
        date joining_date
        int site_id FK
        string status
    }
    SITE {
        int site_id PK
        string name
        string location
        decimal latitude
        decimal longitude
        string status
    }
    ATTENDANCE {
        int attendance_id PK
        int employee_id FK
        int marked_by FK
        date attendance_date
        time attendance_time
        decimal gps_latitude
        decimal gps_longitude
        decimal gps_accuracy
        string photo_url
        string status
    }
    LEAVE {
        int leave_id PK
        int employee_id FK
        date start_date
        date end_date
        string reason
        string status
    }
    SALARY {
        int salary_id PK
        int employee_id FK
        string month_year
        decimal amount
        string slip_url
    }
    DAILY_WORK_REPORT {
        int report_id PK
        int site_id FK
        int supervisor_id FK
        date report_date
        int labour_count
        string work_completed
        string remarks
    }

    USER ||--o| EMPLOYEE : "is"
    SITE ||--o{ EMPLOYEE : "assigned to"
    EMPLOYEE ||--o{ ATTENDANCE : "has"
    USER ||--o{ ATTENDANCE : "marks (supervisor)"
    EMPLOYEE ||--o{ LEAVE : "applies for"
    EMPLOYEE ||--o{ SALARY : "receives"
    SITE ||--o{ DAILY_WORK_REPORT : "has"
    USER ||--o{ DAILY_WORK_REPORT : "submits (supervisor)"
```

---

## 8. Class Diagram

```mermaid
classDiagram
    class User {
        +int userId
        +string name
        +string mobile
        +string passwordHash
        +string role
        +login()
        +logout()
        +changePassword()
    }

    class Employee {
        +int employeeId
        +string aadhaar
        +string pan
        +string designation
        +decimal salary
        +date joiningDate
        +string status
        +getProfile()
    }

    class Site {
        +int siteId
        +string name
        +string location
        +string status
        +assignSupervisor()
        +assignLabour()
    }

    class Attendance {
        +int attendanceId
        +date attendanceDate
        +decimal gpsLatitude
        +decimal gpsLongitude
        +string photoUrl
        +string status
        +markAttendance()
        +verifyGps()
    }

    class Leave {
        +int leaveId
        +date startDate
        +date endDate
        +string status
        +applyLeave()
        +approve()
        +reject()
    }

    class DailyWorkReport {
        +int reportId
        +date reportDate
        +int labourCount
        +string remarks
        +submitReport()
    }

    User "1" --> "0..1" Employee : extends
    Employee "many" --> "1" Site : assigned to
    Employee "1" --> "many" Attendance : has
    Employee "1" --> "many" Leave : applies
    Site "1" --> "many" DailyWorkReport : has
```

---

## 9. Sequence Diagrams

### 9.1 Attendance Marking Flow

```mermaid
sequenceDiagram
    actor Supervisor
    participant App as Flutter App
    participant API as Node.js API
    participant DB as PostgreSQL
    participant FS as Firebase Storage

    Supervisor->>App: Select labour + open attendance screen
    App->>App: Capture GPS coordinates
    App->>App: Capture attendance photo
    App->>FS: Upload photo
    FS-->>App: Return photo URL
    App->>API: POST /attendance (employeeId, GPS, photoUrl, timestamp)
    API->>API: Validate JWT + role
    API->>API: Check GPS accuracy threshold
    API->>DB: Insert attendance record
    DB-->>API: Confirm insert
    API-->>App: 201 Created (attendance status)
    App-->>Supervisor: Show confirmation
```

### 9.2 Leave Approval Flow (v2.0)

```mermaid
sequenceDiagram
    actor Labour
    participant App as Flutter App
    participant API as Node.js API
    participant DB as PostgreSQL
    actor Admin

    Labour->>App: Submit leave request
    App->>API: POST /leave (dates, reason)
    API->>DB: Insert leave record (status = pending)
    DB-->>API: Confirm
    API-->>App: 201 Created

    Admin->>App: Open pending leave requests
    App->>API: GET /leave?status=pending
    API->>DB: Query pending leaves
    DB-->>API: Return records
    API-->>App: Return list
    Admin->>App: Approve/Reject
    App->>API: PATCH /leave/:id (status)
    API->>DB: Update leave status
    API-->>App: 200 OK
```

---

## 10. Appendix

### 10.1 Traceability Note
Every functional requirement in §3 maps to a module described in the original project planning document. Requirements tagged for v2.0/v3.0 (Leave, Salary, Notifications, Offline, Face Recognition, QR Attendance, AI Analytics) are included here for completeness but are explicitly out of scope for the v1.0 implementation.

### 10.2 Open Items for Review
- Configurable thresholds (late cutoff time, minimum GPS accuracy) — need business input on exact values.
- Data retention policy for attendance photos in Firebase Storage.
- Confirm whether iOS support is required for v1.0 or can remain Android-only.
