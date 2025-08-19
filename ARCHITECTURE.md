# Architecture – Leave Management System

```
[Frontend (React/Vite)]  <--->  [Backend (Express + Sequelize)]  <--->  [MySQL DB]
      (Vercel)                        (Render)                         (Railway/ClearDB)
```

## Components
- **Frontend (React)**: UI for Employees + HR (forms, dashboards).
- **Backend (Express API)**: Handles auth, employees, leave requests, validations.
- **Database (MySQL)**: Stores HR, employees, and leave data.

## Data Flow
1. **Employee applies leave** → Frontend sends `POST /api/leaves/apply` → Backend validates → stores in DB.
2. **HR views requests** → Frontend calls `GET /api/leaves` with JWT → Backend fetches from DB.
3. **HR approves/rejects** → `PATCH /api/leaves/:id/status` → Backend updates DB + leave balance.

---

## Deployment
- **Frontend** → Vercel
- **Backend** → Render
- **MySQL** → Railway/ClearDB
