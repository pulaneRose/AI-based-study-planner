# 🎓 StudyP — AI-Powered Gamified Study Planner

A full-stack MERN application with AI integration for creating notes, quizzes, and tests from uploaded syllabi. Features gamification with XP, levels, badges, and leaderboards.

---

## 🚀 Features

- **📤 Multi-format Upload** — PDF, Word (.docx), Excel (.xlsx), plain text
- **🧠 AI-Generated Notes** — Structured study notes powered by Claude AI
- **⚡ Instant Quizzes** — 10-question multiple choice quizzes
- **📝 Mock Tests** — 20-question timed exams with countdown timer
- **🏆 Leaderboards** — Global rankings + per-syllabus rankings
- **🎮 Gamification** — XP, Levels (1–10), Ranks, Badges, Streaks
- **🗓️ Study Plans** — AI-generated 7-day study schedules
- **🔐 Auth** — JWT-based login/register

---

## 🛠️ Tech Stack

| Layer | Tech |
|---|---|
| Frontend | React 18, React Router, Tailwind CSS, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB + Mongoose |
| AI | Anthropic Claude (claude-opus-4-5) |
| File Parsing | pdf-parse, mammoth, xlsx |
| Auth | JWT + bcryptjs |

---

## ⚙️ Setup Instructions

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas)
- Anthropic API key → [console.anthropic.com](https://console.anthropic.com)

---

### 1. Clone / Extract the project

```bash
cd StudyP
```

---

### 2. Backend Setup

```bash
cd backend
npm install
```

Edit `.env`:
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/studyplanner
JWT_SECRET=your_super_secret_key_here
ANTHROPIC_API_KEY=sk-ant-your-key-here
NODE_ENV=development
```

Start backend:
```bash
npm run dev
# or
node server.js
```

---

### 3. Frontend Setup

```bash
cd ../frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

---

## 🎮 Gamification System

### XP Rewards
| Action | XP |
|---|---|
| Upload syllabus | +50 |
| Generate notes | +30 |
| Complete quiz | +20–100 |
| Complete test | +40–200 |
| Perfect quiz (100%) | +100 |
| Perfect test (100%) | +200 |

### Rank Tiers
| Level | Rank | XP Required |
|---|---|---|
| 1 | Novice | 0 |
| 2 | Apprentice | 100 |
| 3 | Scholar | 250 |
| 4 | Adept | 500 |
| 5 | Expert | 1,000 |
| 6 | Master | 2,000 |
| 7 | Grandmaster | 3,500 |
| 8 | Sage | 5,000 |
| 9 | Legend | 7,500 |
| 10 | Deity | 10,000 |

### Badges
- 📚 **First Upload** — Upload your first syllabus
- 🎯 **Quiz Master** — Score 100% on a quiz
- 🏆 **Test Ace** — Score 100% on a test
- 🔥 **Week Warrior** — 7-day streak
- ⭐ **Mid Scholar** — Reach Level 5
- 👑 **Deity Scholar** — Reach Level 10

---

## 📁 Project Structure

```
StudyP/
├── backend/
│   ├── server.js          # Express app entry
│   ├── db.js              # MongoDB connection
│   ├── authRoutes.js      # Login/Register/Me routes
│   ├── syllabusRoutes.js  # Upload, generate, submit routes
│   ├── leaderboardRoutes.js
│   ├── generator.js       # Anthropic AI calls
│   ├── User.js            # User mongoose model
│   ├── Syllabus.js        # Syllabus mongoose model
│   ├── xp.js              # XP + badge logic
│   └── .env               # Environment variables
│
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── main.jsx
    │   ├── context.jsx     # Auth context + axios
    │   ├── styles.css      # Global styles
    │   └── components/
    │       ├── Navbar.jsx
    │       └── pages/
    │           ├── Home.jsx
    │           ├── Login.jsx
    │           ├── Register.jsx
    │           ├── Dashboard.jsx
    │           ├── Upload.jsx
    │           ├── SyllabusDetail.jsx
    │           ├── Notes.jsx
    │           ├── Quiz.jsx
    │           ├── Test.jsx
    │           ├── Leaderboard.jsx
    │           └── Profile.jsx
    ├── index.html
    ├── tailwind.config.js
    ├── vite.config.js
    └── package.json
```

---

## 🔑 API Endpoints

### Auth
- `POST /api/auth/register` — Create account
- `POST /api/auth/login` — Login
- `GET /api/auth/me` — Get current user

### Syllabus
- `POST /api/syllabus/upload` — Upload file (multipart)
- `POST /api/syllabus/:id/generate-notes` — Generate AI notes
- `POST /api/syllabus/:id/generate-quiz` — Generate quiz
- `POST /api/syllabus/:id/generate-test` — Generate test
- `POST /api/syllabus/:id/submit-quiz` — Submit quiz answers
- `POST /api/syllabus/:id/submit-test` — Submit test answers
- `GET /api/syllabus` — List user's syllabi
- `GET /api/syllabus/:id` — Get single syllabus
- `DELETE /api/syllabus/:id` — Delete syllabus

### Leaderboard
- `GET /api/leaderboard/global` — Global rankings
- `GET /api/leaderboard/syllabus/:id` — Syllabus-specific rankings
- `GET /api/leaderboard/my-rank` — Current user's rank

---

## 🎨 Design

- **Theme**: Cosmic dark — deep space aesthetic with neon accents
- **Fonts**: Syne (display), DM Sans (body), JetBrains Mono (code/numbers)
- **Colors**: Cosmic purple `#6060ff`, Neon green `#00ff88`, Electric blue `#00b4ff`, Hot pink `#ff006e`
- **Effects**: Glassmorphism cards, gradient meshes, floating particles, glowing XP bars

---

## 📝 Notes

- The AI generation can take 15–30 seconds depending on syllabus length
- File uploads are parsed in memory and not permanently stored
- MongoDB must be running before starting the backend
- For production, update CORS origins in `server.js`
