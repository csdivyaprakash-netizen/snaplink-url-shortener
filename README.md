# SnapLink — URL Shortener with Analytics

> This project is a part of a hackathon run by https://katomaran.com

A full-stack URL shortener with real-time analytics, custom aliases, QR codes, and more. Built for the **Katomaran Hackathon (May 2026)**.

---

## 🎥 Demo Video

[![SnapLink Demo](https://img.youtube.com/vi/q86kn1i2kJY/0.jpg)](https://youtu.be/q86kn1i2kJY)

▶️ **https://youtu.be/q86kn1i2kJY**

---

## 📸 Screenshots

### Landing Page
![Landing Page](./screenshots/landing.png)

### Dashboard
![Dashboard](./screenshots/dashboard.png)

### Analytics
![Analytics](./screenshots/analytics.png)

### QR Code
![QR Code](./screenshots/qrcode.png)

---

## 🗄️ Database Entries (MongoDB Atlas)

### Users Collection
![Users DB](./screenshots/db-users.png)

### URLs Collection
![URLs DB](./screenshots/db-urls.png)

### Visits Collection
![Visits DB](./screenshots/db-visits.png)

---

## 🏗️ Architecture Diagram

```
┌─────────────────────────────────────────────┐
│                  BROWSER                     │
│  React (Vite) SPA                           │
│  ─ Auth pages (Login / Signup)              │
│  ─ Dashboard (manage short URLs)            │
│  ─ Analytics page (charts + visit log)      │
│  ─ Public Stats page (no auth)              │
└──────────────┬──────────────────────────────┘
               │ REST API (Axios + JWT)
               ▼
┌─────────────────────────────────────────────┐
│         Node.js + Express Server            │
│                                             │
│  POST  /api/auth/register                   │
│  POST  /api/auth/login                      │
│  GET   /api/auth/me                         │
│  POST  /api/urls          (create)          │
│  GET   /api/urls          (list own URLs)   │
│  DELETE /api/urls/:id                       │
│  PATCH  /api/urls/:id     (edit dest)       │
│  GET   /api/urls/:id/analytics              │
│  GET   /api/urls/:code/public-stats         │
│  GET   /:shortCode        (redirect + log)  │
│                                             │
│  Middleware: JWT auth, rate limiting,       │
│  Helmet, CORS, error handler                │
└──────────────┬──────────────────────────────┘
               │ Mongoose ODM
               ▼
┌─────────────────────────────────────────────┐
│                 MongoDB Atlas                │
│  users   — auth credentials (bcrypt hashed)│
│  urls    — short URLs, click count, expiry  │
│  visits  — per-click analytics records      │
└─────────────────────────────────────────────┘
```

---

## ✅ Features

### Mandatory
- ✅ User signup and login (bcrypt + JWT)
- ✅ Protected dashboard routes
- ✅ Each user manages only their own URLs
- ✅ URL shortening with unique 7-char codes (nanoid)
- ✅ Server-side 302 redirect
- ✅ URL validation before shortening
- ✅ Dashboard: view all URLs with original/short/date/clicks
- ✅ Delete URLs
- ✅ Copy short URL to clipboard
- ✅ Click count tracking
- ✅ Visit timestamps recorded
- ✅ Analytics page: total clicks, last visited, recent visit history

### Bonus
- ✅ Custom aliases for short URLs
- ✅ QR code generation (downloadable PNG)
- ✅ Expiry date for links
- ✅ Daily click trend chart (Recharts BarChart — last 30 days)
- ✅ Edit destination URL
- ✅ Public stats page (`/stats/:shortCode`) — no login required
- ✅ Geolocation analytics (country/city via ip-api.com)
- ✅ Country breakdown pie chart

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite |
| Styling | Vanilla CSS (custom dark mode design system) |
| Backend | Node.js + Express |
| Database | MongoDB Atlas + Mongoose |
| Auth | JWT + bcryptjs |
| Short codes | nanoid |
| URL validation | validator.js |
| Charts | recharts |
| QR codes | qrcode.react |
| HTTP client | Axios |
| Icons | lucide-react |
| Dates | date-fns |

---

## ⚙️ Setup Instructions

### Prerequisites
- Node.js 18+
- MongoDB Atlas account (free tier works)

### 1. Clone the repo
```bash
git clone https://github.com/csdivyaprakash-netizen/snaplink-url-shortener.git
cd snaplink-url-shortener
```

### 2. Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret
npm run dev
```

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:5000`

---

## 📋 Environment Variables

### Backend `.env`
```
PORT=5000
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/urlshortener
JWT_SECRET=your_super_secret_jwt_key
BASE_URL=http://localhost:5000
CLIENT_URL=http://localhost:5173
```

### Frontend `.env`
```
VITE_API_URL=http://localhost:5000
VITE_BASE_URL=http://localhost:5000
```

## 🚀 Deploy (Render + Vercel)

This project can be deployed with the backend on Render, the frontend on Vercel, and MongoDB Atlas as the database.

### 1. Deploy the backend to Render

1. In Render, create a **Web Service** and connect this repository.
2. Set **Root Directory** to `backend`, **Build Command** to `npm install`, and **Start Command** to `npm start`.
3. Add these environment variables in the Render service settings:

   | Name | Value |
   |---|---|
   | `MONGO_URI` | Your MongoDB Atlas connection string, with a database name such as `urlshortener` |
   | `JWT_SECRET` | A long, randomly generated secret |
   | `BASE_URL` | The Render service URL, e.g. `https://your-service.onrender.com` |
   | `CLIENT_URL` | Your Vercel site URL; set this after deploying the frontend |

   Render provides `PORT` automatically. Do not set `BASE_URL` to include `/api`.
4. Deploy the service and verify `https://your-service.onrender.com/api/health` returns a JSON status.

### 2. Deploy the frontend to Vercel

1. Import the same repository into Vercel and set **Root Directory** to `frontend`.
2. Use the Vite defaults: build command `npm run build`, output directory `dist`.
3. Set these environment variables in Vercel:

   | Name | Value |
   |---|---|
   | `VITE_API_URL` | The Render service URL, e.g. `https://your-service.onrender.com` |
   | `VITE_BASE_URL` | The same Render service URL |

4. Deploy the frontend, then set the deployed Vercel site URL as the Render `CLIENT_URL` and redeploy/restart the backend.

The `frontend/vercel.json` rewrite supports direct navigation to client-side routes such as `/login` and `/stats/:shortCode`. Keep MongoDB credentials and `JWT_SECRET` only in Render's environment settings; never put them in Vercel variables or commit them to the repository.

---

## 🤔 Assumptions Made

1. Short URLs use the **backend server** as the base URL (e.g., `http://localhost:5000/abc1234`) since the redirect must be server-side.
2. Geolocation is done via the free `ip-api.com` API — best effort, failures are silently ignored.
3. Passwords must be ≥ 6 characters. No password recovery flow (out of scope).
4. Analytics data is stored indefinitely (no auto-purge).
5. `nanoid` v3 is used for CommonJS compatibility with `require()`.




## 📁 Project Structure

```
url-shortener/
├── backend/
│   └── src/
│       ├── config/       → db.js
│       ├── models/       → User.js, Url.js, Visit.js
│       ├── controllers/  → authController.js, urlController.js
│       ├── routes/       → auth.js, urls.js, redirect.js
│       ├── middleware/   → auth.js, errorHandler.js
│       └── index.js      → Express entry point
├── frontend/
│   └── src/
│       ├── api/          → axios.js, auth.js, urls.js
│       ├── components/   → Navbar, UrlCard, QRModal
│       ├── context/      → AuthContext.jsx
│       ├── pages/        → Landing, Login, Signup, Dashboard, Analytics, PublicStats
│       └── index.css     → Full design system
├── screenshots/          → App & DB screenshots
└── README.md
```

---

> This project is a part of a hackathon run by https://katomaran.com
