# 🚀 Dhanaveni Madhu — MERN Stack Portfolio

A full-stack portfolio website built with MongoDB, Express.js, React.js, and Node.js.

---

## 📁 Project Structure

```
portfolio/
├── backend/          # Node.js + Express API
│   ├── models/       # Mongoose schemas
│   ├── routes/       # API routes
│   ├── middleware/   # JWT auth
│   └── server.js     # Entry point
└── frontend/         # React + Vite
    └── src/
        ├── components/  # Reusable UI components
        ├── pages/        # Route pages
        └── api.js        # Axios API calls
```

---

## ⚡ Quick Start

### 1. Backend Setup

```bash
cd backend
npm install

# Copy and configure env
cp .env.example .env
# Edit .env with your MongoDB URI and credentials
```

Edit `.env`:
```
MONGO_URI=mongodb://localhost:27017/portfolio
JWT_SECRET=your_secret_key_here
ADMIN_EMAIL=dhanavenimanuXX@gmail.com
ADMIN_PASSWORD=your_password_here
```

Start backend:
```bash
npm run dev    # development
npm start      # production
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev    # runs on http://localhost:3000
```

---

## 🌱 Seed Database

After starting the backend, log in to the admin panel and click **"Seed Database"** to populate all projects, skills, and experience automatically.

Or via API:
```bash
# Get token first
curl -X POST http://localhost:5000/api/admin/login \
  -H "Content-Type: application/json" \
  -d '{"email":"your@email.com","password":"yourpass"}'

# Then seed
curl -X POST http://localhost:5000/api/admin/seed \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## 📡 API Endpoints

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | /api/projects | ❌ | Get all projects |
| POST | /api/projects | ✅ | Create project |
| PUT | /api/projects/:id | ✅ | Update project |
| DELETE | /api/projects/:id | ✅ | Delete project |
| GET | /api/skills | ❌ | Get all skills |
| POST | /api/skills | ✅ | Add skill |
| GET | /api/experience | ❌ | Get experience |
| POST | /api/contact | ❌ | Send message |
| GET | /api/contact | ✅ | Get messages |
| POST | /api/admin/login | ❌ | Admin login |
| POST | /api/admin/seed | ✅ | Seed DB |
| GET | /api/health | ❌ | Health check |

---

## 🔐 Admin Panel

Visit `/admin/login` and use the credentials from your `.env` file.

**Features:**
- Add / delete projects
- View contact messages, mark as read
- Seed database with one click

---

## 🚀 Deploy

### Backend (Railway / Render)
1. Push to GitHub
2. Connect to Railway or Render
3. Set environment variables
4. Deploy!

### Frontend (Vercel)
```bash
cd frontend
npm run build
# Upload dist/ to Vercel or Netlify
```

Or use Vercel CLI:
```bash
npx vercel --prod
```

---

## 🛠️ Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, Vite, Framer Motion |
| Styling | CSS Variables, custom design system |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Auth | JWT (jsonwebtoken) |
| Email | Nodemailer (Gmail) |
| Deploy | Vercel (FE) + Railway (BE) |

---

## ✏️ Customize

1. Update your details in `backend/routes/admin.js` (seed data)
2. Add your real GitHub/LinkedIn URLs in `frontend/src/components/Contact.jsx`
3. Add your resume PDF to `frontend/public/Dhanaveni_Madhu_Resume.pdf`
4. Update the LinkedIn/GitHub hrefs in `frontend/src/components/Hero.jsx`

---

Built with ❤️ by Dhanaveni Madhu
