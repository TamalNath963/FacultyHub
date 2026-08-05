<div align="center">

# 🎓 FacultyHub
### Faculty Review & Evaluation System

**A full-stack MERN web application where students evaluate faculty, admins manage the system, and performance reports are auto-generated from real reviews.**

<br/>

[![React](https://img.shields.io/badge/React-18.x-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18.x-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.18-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB Atlas](https://img.shields.io/badge/MongoDB_Atlas-Cloud-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-Image_Storage-3448C5?style=flat-square&logo=cloudinary&logoColor=white)](https://cloudinary.com/)
[![Render](https://img.shields.io/badge/Backend-Render-46E3B7?style=flat-square&logo=render&logoColor=white)](https://render.com/)
[![Vercel](https://img.shields.io/badge/Frontend-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

<br/>

**🔗 [Live Demo](https://faculty-hub-two.vercel.app/)** · [🐛 Report Bug](https://github.com/TamalNath963/FacultyHub/issues) · [✨ Request Feature](https://github.com/TamalNath963/FacultyHub/issues) · [🍴 Fork Project](https://github.com/TamalNath963/FacultyHub/fork)

</div>

---

## 📸 Screenshots

<div align="center">

### 🔐 Login & Signup
![Login Page](screenshots/facultyhub.png)

### 🏠 Dashboard
![Dashboard](screenshots/dashboard.png)

### 📁 Faculty Directory
![Faculty Directory](screenshots/faculty-directory.png)

### ⭐ Submit Review
![Submit Review](screenshots/submit-review.png)

### 📊 Performance Reports
![Performance Reports](screenshots/reports.png)

### 🛡️ Admin Dashboard
![Admin Dashboard](screenshots/admin-dashboard.png)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Live Deployment](#-live-deployment)
- [Requirements & Features](#-requirements--features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [How to Run the Project Locally](#-how-to-run-the-project-locally)
- [Deploying Your Own Copy](#-deploying-your-own-copy)
- [Role-Based Access](#-role-based-access)

---

## 🌟 Overview

**FacultyHub** is a complete MERN stack web application built for universities and academic institutions. Students evaluate faculty through a structured review system, faculty manage their own academic profiles, and administrators oversee the entire evaluation pipeline from one dashboard.

### 👥 Three User Roles

| Role | What They Can Do |
|------|-----------------|
| 🎓 **Student** | Register, submit reviews with star ratings, view faculty directory, view reports, manage own profile |
| 👨‍🏫 **Faculty** | Create and update their own academic profile, view their reviews and performance reports |
| 🛡️ **Admin** | Full system control — manage faculty, approve reviews, view reports & statistics, configure system |

---

## 🚀 Live Deployment

FacultyHub is fully deployed and live:

| Layer | Service | URL |
|-------|---------|-----|
| 🌐 Frontend | Vercel | [faculty-hub-two.vercel.app](https://faculty-hub-two.vercel.app/) |
| 🖥️ Backend API | Render | `https://facultyhub-backend-20qi.onrender.com/api` |
| 🗄️ Database | MongoDB Atlas | Cloud-hosted cluster |
| 🖼️ Image Storage | Cloudinary | Profile & faculty photos |

> ⚠️ **Note:** The backend runs on Render's free tier, which spins down after periods of inactivity. The first request after idle time may take 30–60 seconds to wake up.

---

## ✅ Requirements & Features

### 📌 Requirement 1 — Faculty Profile Management System

| # | Feature | What It Does |
|---|---------|-------------|
| 1 | **Faculty profile creation** | Admin or faculty creates a profile with name, department, subjects taught, designation, phone |
| 2 | **View faculty directory** | Browse all faculty in Grid view or Table view. Search by name, department, or subject |
| 3 | **Update professional details** | Edit qualification (PhD/Masters), years of experience, designation at any time |
| 4 | **Profile photo upload** | Drag & drop or browse to upload, stored on Cloudinary. Supports JPG, PNG, WebP up to 5MB |
| 5 | **Faculty status tracking** | Set status to Active 🟢, On Leave 🟡, or Retired ⚪ from the directory |

---

### 📌 Requirement 2 — Review & Rating Management System

| # | Feature | What It Does |
|---|---------|-------------|
| 1 | **Submit faculty reviews** | Students give a star rating (1–5) and write feedback (minimum 10 characters) |
| 2 | **Rating categories** | 4 detailed categories: Teaching Quality, Subject Knowledge, Communication, Availability |
| 3 | **Anonymous review option** | Choose anonymous → shown as "Anonymous Student" publicly |
| 4 | **View overall rating score** | Average rating calculated from all approved reviews with star distribution chart |
| 5 | **Filter by subject or semester** | Filter reviews by subject name (e.g. "Data Structures") or semester (e.g. "Spring 2025") |

**Review lifecycle:**
```
Student submits  →  Status: Pending  →  Admin approves  →  Status: Approved  →  Visible publicly
                                      →  Admin rejects   →  Status: Rejected  →  Hidden
```

---

### 📌 Requirement 3 — Academic Performance & Report System

| # | Feature | What It Does |
|---|---------|-------------|
| 1 | **Generate faculty performance reports** | Auto-calculated from approved reviews using MongoDB aggregation — no manual work needed |
| 2 | **Display average ratings in chart format** | Horizontal bar charts for each rating category per faculty member |
| 3 | **Semester-wise comparison** | Rating cards grouped by semester to compare performance over time |
| 4 | **Export reports** | Export as PDF (print dialog) or CSV (Excel-compatible) |
| 5 | **Identify top-rated faculty** | Leaderboard with 🥇 🥈 🥉 medals, sorted by average rating |

**Performance grades assigned automatically:**

| Average Rating | Grade |
|---------------|-------|
| 4.5 – 5.0 | 🏅 Excellent |
| 3.5 – 4.4 | 🏅 Good |
| 2.5 – 3.4 | 🏅 Satisfactory |
| Below 2.5 | 🏅 Needs Improvement |

---

### 📌 Requirement 4 — Admin Dashboard & Management System

| # | Feature | What It Does |
|---|---------|-------------|
| 1 | **Create or remove faculty accounts** | Add new faculty profiles, delete existing ones, change Active/Leave/Retired status |
| 2 | **Moderate or delete reviews** | Approve ✅ or Reject ❌ pending reviews. Permanently delete any review |
| 3 | **Update admin info** | Admin has a personal profile page with photo upload and password change |
| 4 | **View system statistics** | Total faculty, active faculty, approved reviews, pending reviews, avg rating, department breakdown |
| 5 | **Admin Panel** | 3-tab dashboard: Overview (stats + reports), Top Faculty, Activity Log |

---

### 📌 Requirement 5 — Authentication System

| # | Feature | What It Does |
|---|---------|-------------|
| 1 | **Student registration** | 3-step signup: Personal Info → Password (with strength meter) → Role Selection |
| 2 | **User login** | Email + password → JWT token issued, valid for 7 days |
| 3 | **User logout** | Token cleared from localStorage → user returned to login page |
| 4 | **Password update** | Change password from My Profile page by verifying current password first |
| 5 | **Role-based access control** | Admin / Faculty / Student — UI hides/shows features based on role. API enforces same rules |

---

## 🛠️ Tech Stack

### Backend
| Technology | Why It's Used |
|-----------|--------------|
| **Node.js** | JavaScript runtime that runs the server |
| **Express.js** | Framework for building API routes |
| **MongoDB Atlas** | Cloud-hosted database — stores all users, faculty, reviews |
| **Mongoose** | Makes MongoDB easier to work with in Node.js |
| **JWT (jsonwebtoken)** | Issues login tokens — proves who the user is |
| **bcryptjs** | Hashes passwords so they're never stored as plain text |
| **Multer + Cloudinary** | Handles photo uploads and stores them permanently in the cloud (not on local disk) |
| **dotenv** | Loads secret config from `.env` file |
| **Nodemon** | Auto-restarts server when you save changes |
| **Concurrently** | Runs frontend + backend together with one command |

### Frontend
| Technology | Why It's Used |
|-----------|--------------|
| **React 18** | Builds the user interface |
| **React Router v6** | Handles page navigation without full reload |
| **Axios** | Sends requests from frontend to backend |
| **React Hot Toast** | Shows success/error popup notifications |
| **React Icons** | Icon library for the sidebar and buttons |
| **CSS Variables** | Powers the dark theme design system |

### Deployment & Infrastructure
| Service | Role |
|---------|------|
| **Render** | Hosts the Express backend as a web service |
| **Vercel** | Hosts the React frontend as a static site |
| **MongoDB Atlas** | Cloud database cluster (replaces local MongoDB) |
| **Cloudinary** | Cloud image storage for profile & faculty photos (survives redeploys, unlike local disk) |

---

## 📁 Project Structure

```
Faculty Evaluation System/
│
├── 📄 package.json               ← Root: runs both servers together (concurrently)
├── 📄 README.md
├── 📄 .gitignore
│
├── 🖥️  backend/
│   ├── server.js                 ← Entry point, registers all routes
│   ├── .env                      ← ⚠️  Your secrets (NOT in GitHub)
│   ├── .env.example              ← ✅  Template — safe to share
│   ├── .gitignore
│   │
│   ├── middleware/
│   │   ├── auth.js               ← JWT token verification (guards routes)
│   │   └── upload.js             ← Multer config for photo uploads
│   │
│   ├── models/
│   │   ├── Faculty.js            ← Faculty profile schema
│   │   ├── Report.js             ← Report schema
│   │   ├── Review.js             ← Review & rating schema
│   │   └── User.js               ← User account schema (all roles)
│   │
│   ├── routes/
│   │   ├── adminRoutes.js        ← Stats, activity log, system settings
│   │   ├── authRoutes.js         ← Register, login, change password
│   │   ├── facultyRoutes.js      ← Faculty CRUD, photo upload, status
│   │   ├── reportRoutes.js       ← Auto-generated performance reports
│   │   └── reviewRoutes.js       ← Submit, view, approve, filter reviews
│   │
│   ├── uploads/                  ← Profile photos stored here (not in GitHub)
│   └── package.json
│
└── 🌐  frontend/
    ├── .gitignore
    ├── package.json
    └── src/
        ├── App.js                ← All page routes defined here
        ├── index.js              ← React app entry point
        ├── index.css             ← Global dark theme + CSS variables
        │
        ├── components/           ← Reusable UI pieces
        │   ├── FacultyCard.js    ← Faculty grid card component
        │   ├── ProtectedRoute.js ← Blocks unauthenticated access
        │   ├── Sidebar.js        ← Left navigation (role-aware, shows photo)
        │   └── StarRating.js     ← Interactive + display star components
        │
        ├── context/
        │   └── AuthContext.js    ← Global logged-in user state
        │
        ├── pages/
        │   ├── AdminDashboard.js ← 4-tab admin control panel
        │   ├── AdminProfile.js   ← Admin profile + photo + password
        │   ├── AdminReviews.js   ← Approve / reject reviews
        │   ├── Dashboard.js      ← Role-aware home page
        │   ├── FacultyDirectory.js  ← Grid + table faculty list
        │   ├── FacultyForm.js    ← Create + Edit faculty (same form)
        │   ├── FacultyMyProfile.js  ← Faculty manages own profile
        │   ├── LoginPage.js
        │   ├── PhotoUpload.js    ← Dedicated drag & drop photo upload
        │   ├── ReportsPage.js    ← 4-tab performance reports
        │   ├── ReviewsPage.js    ← View approved reviews per faculty
        │   ├── SearchFaculty.js  ← Advanced faculty search
        │   ├── SignupPage.js     ← 3-step registration
        │   ├── StudentProfile.js ← Student profile + photo + password
        │   └── SubmitReview.js   ← Review submission with star ratings
        │
        └── utils/
            └── api.js            ← All Axios API calls in one place
```

---

## 🚀 How to Run the Project Locally

### Step 1 — Check Prerequisites

| Tool | Check if installed | Download link |
|------|-------------------|---------------|
| Node.js (v18+) | Run `node -v` in terminal | [nodejs.org](https://nodejs.org/) |
| Git | Run `git --version` | [git-scm.com](https://git-scm.com/) |

> A local MongoDB install is optional — this project now runs on **MongoDB Atlas** (cloud), so you can use a free Atlas cluster instead of installing MongoDB locally.

---

### Step 2 — Clone the Repository

```bash
git clone https://github.com/TamalNath963/FacultyHub.git
cd FacultyHub
```

---

### Step 3 — Install Dependencies

You need to install packages in **3 places** — root, backend, and frontend.

```bash
# 1. Root folder (installs concurrently)
npm install

# 2. Backend
cd backend
npm install
cd ..

# 3. Frontend
cd frontend
npm install
cd ..
```

---

### Step 4 — Set Up Environment Variables

```bash
# Copy the example file
cp backend/.env.example backend/.env
```

Now open `backend/.env` and fill in your values:

```env
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=write_any_long_random_text_here_minimum_32_chars
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

- **MongoDB Atlas**: Create a free cluster at [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas), whitelist your IP, and copy the connection string.
- **Cloudinary**: Create a free account at [cloudinary.com](https://cloudinary.com), grab your Cloud Name, API Key, and API Secret from the dashboard.

---

### Step 5 — Run the Project

Go back to the **root folder** and run:

```bash
npm run both
```

| What | URL |
|------|-----|
| 🌐 Frontend (React app) | http://localhost:3000 |
| 🖥️ Backend (API server) | http://localhost:5000 |

---

### Step 6 — Create Your First Account

1. Go to `http://localhost:3000`
2. Click **"Create Account"**
3. Fill in your name and email
4. Set a password (min 6 characters)
5. **Choose your role** — Admin, Faculty, or Student
6. You're in!

> 💡 **Tip:** Create one account for each role (Admin, Faculty, Student) to test all features.

---

## ☁️ Deploying Your Own Copy

This project is set up to deploy as two separate services:

### Backend → Render
1. Create a **Web Service** on [Render](https://render.com), connect this GitHub repo
2. **Root Directory**: `backend`
3. **Build Command**: `npm install`
4. **Start Command**: `node server.js`
5. Add environment variables: `MONGO_URI`, `JWT_SECRET`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
6. In MongoDB Atlas → **Network Access**, allow `0.0.0.0/0` since Render uses dynamic IPs

### Frontend → Vercel
1. Create a new project on [Vercel](https://vercel.com), import this GitHub repo
2. **Root Directory**: `frontend`
3. **Framework Preset**: Create React App
4. **Build Command**: `npm run build`
5. **Output Directory**: `build`
6. Add environment variable `CI=false` (prevents ESLint warnings from failing the build)
7. Update `frontend/src/utils/api.js` with your deployed Render backend URL

---

### Common Issues & Fixes

| Problem | Fix |
|---------|-----|
| `EADDRINUSE: port 5000` | Run `npx kill-port 5000` then start again |
| `querySrv ECONNREFUSED` (MongoDB Atlas) | DNS SRV lookup issue — add `dns.setServers(['8.8.8.8','1.1.1.1'])` at the top of `server.js` |
| `MongoDB connection failed` | Double-check your Atlas `MONGO_URI`, database user password, and IP whitelist |
| `Cannot find module` | Run `npm install` inside the folder showing the error |
| Blank white screen | Check browser console (F12) for errors |
| Photos not showing | Confirm `CLOUDINARY_*` env vars are set correctly and `profilePhoto` is used directly as the image `src` (it's already a full URL) |
| CRA build fails on Vercel with ESLint warnings | Add `CI=false` as an environment variable in your Vercel project settings |

---

## 👥 Role-Based Access

| Feature | 🛡️ Admin | 👨‍🏫 Faculty | 🎓 Student |
|---------|:--------:|:-----------:|:---------:|
| View faculty directory | ✅ | ✅ | ✅ |
| Search faculty | ✅ | ✅ | ✅ |
| View performance reports | ✅ | ✅ | ✅ |
| View approved reviews | ✅ | ✅ | ✅ |
| Submit reviews | ✅ | ❌ | ✅ |
| Manage own profile + photo | ✅ | ✅ | ✅ |
| Create faculty profiles | ✅ | ❌ | ❌ |
| Edit / delete any faculty | ✅ | ❌ | ❌ |
| Approve / reject reviews | ✅ | ❌ | ❌ |
| Admin dashboard | ✅ | ❌ | ❌ |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**🎓 FacultyHub — Built with the MERN Stack**

MongoDB Atlas • Express.js • React • Node.js • Cloudinary • Render • Vercel

<br/>

⭐ **Star this repo if you found it helpful!** ⭐

[🔗 Live Demo](https://faculty-hub-two.vercel.app/) · [🐛 Report Bug](https://github.com/TamalNath963/FacultyHub/issues) · [🍴 Fork Project](https://github.com/TamalNath963/FacultyHub/fork)

</div>
