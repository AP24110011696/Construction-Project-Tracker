<div align="center">

# 🏗️ Construction Progress Tracker

**A full-stack MERN app for tracking construction projects, consultants, material usage and site progress — in one dashboard.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_4-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

</div>

---

## 📌 Overview

Construction Progress Tracker helps project owners and admins keep every site on one screen: create and update projects, assign consultants, log daily material usage (cement, bricks, steel, labour) and follow the projects that matter to them. A role-based admin portal gives a system-wide view of all projects.

## ✨ Features

- 🔐 **Authentication** — register / login with JWT, protected routes, role-based admin portal
- 📊 **Dashboard** — summary of projects and activity at a glance
- 🏢 **Project management** — list, view, create and update projects
- 🧱 **Material usage logs** — record daily cement, bricks, steel bars, other materials and labour charges per project
- 🥧 **Remaining-stock view** — remaining material totals with per-material pie charts on each project page
- ⏳ **Timeline tracking** — completion date and days left worked out automatically from commencement date and contract period
- 🛡️ **Role-based visibility** — admins see every project; regular users see only the projects they created
- 👷 **Consultants** — list and add consultants, link them to projects
- ⭐ **Follow projects** — follow / unfollow projects to track them
- 🗄️ **Domain models** — Users, Consultants, Projects, Schedules, Plans, Progress reports, Payments

## 🛠️ Tech Stack

| Layer     | Technology                                              |
|-----------|---------------------------------------------------------|
| Frontend  | React 18, Vite 6, React Router 6, Axios                 |
| Backend   | Node.js, Express 4, express-validator, Morgan           |
| Database  | MongoDB with Mongoose 8                                 |
| Auth      | JSON Web Tokens, bcryptjs, cookie-parser                |

## 📁 Project Structure

```text
Construction-Project-Tracker/
├── backend/
│   ├── data/consultants/     # Seed data for consultants
│   └── src/
│       ├── config/           # DB + environment config
│       ├── controllers/      # Route handlers
│       ├── middleware/       # Auth + error handling
│       ├── models/           # Mongoose schemas
│       ├── routes/           # API routes
│       ├── utils/
│       ├── app.js
│       └── server.js
└── frontend/
    └── src/
        ├── components/       # Layout, ProtectedRoute, AdminRoute
        ├── context/          # AuthContext
        ├── lib/api.js        # Axios client
        └── pages/            # Dashboard, Projects, Consultants, Auth pages
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+
- [MongoDB](https://www.mongodb.com/) running locally, or a MongoDB Atlas connection string

### 1. Clone the repository

```bash
git clone https://github.com/AP24110011696/Construction-Project-Tracker.git
cd Construction-Project-Tracker
```

### 2. Backend

```bash
cd backend
cp .env.example .env      # on Windows: copy .env.example .env
npm install
npm run dev
```

API runs at **http://localhost:5000**

### 3. Frontend

Open a second terminal:

```bash
cd frontend
cp .env.example .env      # on Windows: copy .env.example .env
npm install
npm run dev
```

App runs at **http://localhost:5173**

## ⚙️ Environment Variables

**`backend/.env`**

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/construction_dashboard
JWT_SECRET=replace_me
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

**`frontend/.env`**

```env
VITE_API_URL=http://localhost:5000/api
```

## 🔌 API Endpoints

All routes are prefixed with `/api`.

| Method | Endpoint                       | Description                    | Auth |
|--------|--------------------------------|--------------------------------|:----:|
| GET    | `/health`                      | Health check                   |      |
| POST   | `/auth/register`               | Register a new user            |      |
| POST   | `/auth/login`                  | Log in and receive a JWT       |      |
| GET    | `/auth/me`                     | Current user                   | ✅   |
| GET    | `/dashboard/summary`           | Dashboard summary              | ✅   |
| GET    | `/consultants`                 | List consultants               | ✅   |
| POST   | `/consultants`                 | Add a consultant               | ✅   |
| GET    | `/projects`                    | List projects                  | ✅   |
| GET    | `/projects/:id`                | Project details                | ✅   |
| POST   | `/projects`                    | Create a project               | ✅   |
| PUT    | `/projects/:id`                | Update a project               | ✅   |
| GET    | `/projects/:id/materials`      | Material usage log             | ✅   |
| POST   | `/projects/:id/materials`      | Add a material usage entry     | ✅   |
| POST   | `/projects/:id/follow`         | Follow / unfollow a project    | ✅   |

## 🔑 Demo Admin Login

For local testing, the app creates a built-in admin account:

| Email                       | Password       |
|-----------------------------|----------------|
| `admin@construction.local`  | `Admin@12345`  |

> ⚠️ This is a demo credential for local development only. Change it before deploying anywhere public.

If the backend was already running before auth changes were made, restart it before using the admin login.

## 🤝 Contributors

### Namburu Sravya — [@AP24110011696](https://github.com/AP24110011696)
- **Frontend:** React app setup, routing, login, dashboard, projects list, project details with material pie charts, project create/edit form
- **Backend:** Express server setup, MongoDB connection, JWT authentication, role-based access, project and material tracking logic
- **APIs:** Auth APIs (register, login, current user), project APIs (create, update, list, details, follow), material usage APIs, dashboard summary API

### Sai Datta Tanakala
- **Frontend:** Consultants page, admin portal, register page, layout and styling
- **Backend:** Consultant model, error handling, consultant seed data
- **APIs:** Consultant APIs (list, add), health check API, API testing
- **Sravya Namburu** — [@AP24110011696](https://github.com/AP24110011696)

---

<div align="center">⭐ If you found this useful, consider giving the repo a star!</div>
