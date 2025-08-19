# Leave Management System - Documentation

This repository contains the **documentation and architecture** for the Leave Management System project.

---

## 📌 Project Overview
The Leave Management System is a full-stack web application that enables employees to:
- Apply for leaves
- Track leave status
- Allow admins/HRs to manage leave requests efficiently

---

## 🏗️ Architecture

Frontend (React + Tailwind) --> API Calls --> Backend (Node.js + Express) --> Database (MySQL)

- **Frontend (React + Vercel)**  
  Provides user interface for employees and admins.  

- **Backend (Node.js + Express + Render)**  
  Exposes REST APIs for authentication, leave management, and employee data.  

- **Database (MySQL)**  
  Stores user accounts, leave requests, and approvals.  

---

## 🗄️ Database Schema (MySQL)

**Database Name:** `leave_management`

### Tables:
- **users**
  - `id` (PK, int, auto increment)
  - `name` (varchar)
  - `email` (varchar, unique)
  - `password` (hashed string)
  - `role` (enum: 'employee', 'admin')
  - `createdAt`, `updatedAt`

- **leaves**
  - `id` (PK, int, auto increment)
  - `userId` (FK → users.id)
  - `leaveType` (varchar)
  - `startDate`, `endDate` (date)
  - `status` (enum: 'pending', 'approved', 'rejected')
  - `createdAt`, `updatedAt`

---

## 🚀 Deployment Guide

### Backend (Render)
1. Push backend repo → `leave-backend`
2. Go to [Render](https://render.com)
3. Create a **Web Service**
   - Link your `leave-backend` GitHub repo
   - Set:
     - **Environment**: Node
     - **Build Command**: `npm install`
     - **Start Command**: `node server.js`
   - Add environment variables:
     - `DB_HOST`
     - `DB_USER`
     - `DB_PASSWORD`
     - `DB_NAME=leave_management`
     - `JWT_SECRET`
4. Deploy → Render will give you a live API URL.

---

### Frontend (Vercel)
1. Push frontend repo → `leave-frontend`
2. Go to [Vercel](https://vercel.com)
3. Import your repo
4. Set:
   - **Framework**: React
   - **Build Command**: `npm run build`
   - **Output Directory**: `build`
5. Add environment variable:
   - `REACT_APP_API_URL=<your-backend-render-url>`
6. Deploy → Vercel gives a frontend URL.

---

## 📖 Contents
- `architecture-diagram.png` (System Design)
- `database-schema.sql` (SQL schema + seed data)
- `deployment-steps.md` (Detailed deployment guide)

---


## 📈 Scaling & Future Enhancements

### Horizontal Scaling
- **Backend**:  
  - Render auto-scales web services.  
  - Use a **load balancer** if traffic increases.  
  - Stateless API design ensures multiple instances can run in parallel.

- **Frontend**:  
  - Vercel automatically scales React apps using edge CDN.  
  - Static assets are cached globally.

### Database Scaling
- Start with a single **MySQL instance**.  
- For higher load:
  - Use **read replicas** for reporting/analytics.  
  - Apply **sharding/partitioning** for large data.  
  - Add proper **indexes** to frequently queried columns (`userId`, `status`, `email`).

### Security & Reliability
- Store secrets in **Render / Vercel Environment Variables**.  
- Use **JWT expiration & refresh tokens**.  
- Enable **HTTPS** on both frontend & backend.  
- Regular **backups** for the MySQL database.  

### Monitoring
- Use **Render dashboard** or tools like **Prometheus + Grafana**.  
- Track:
  - API response times  
  - Error rates  
  - Database query performance  

### Future Enhancements
- Role-based dashboards (Employee vs Admin).  
- Leave balance calculations.  
- Integration with HR systems (e.g., payroll).  
- Mobile app version (React Native).  

## 👨‍💻 Author
- Eswar Kumar
