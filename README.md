# 🚀 TalentFlow v2.0 — Global AI-Powered Talent Marketplace

## 📁 Loyiha tuzilmasi
```
talentflow/
├── backend/          ← Node.js + Express server
│   ├── src/
│   │   ├── server.js          (asosiy server)
│   │   ├── routes/            (API yo'nalishlari)
│   │   │   ├── auth.js        (login, signup, google, apple)
│   │   │   ├── workers.js     (xodimlar boshqaruvi — YANGI)
│   │   │   ├── ai.js          (AI matching, chat, tarjima)
│   │   │   ├── professionals.js
│   │   │   ├── messages.js
│   │   │   ├── payments.js
│   │   │   ├── contracts.js
│   │   │   ├── notifications.js
│   │   │   └── ...
│   │   ├── models/db.js       (in-memory ma'lumotlar bazasi)
│   │   ├── middleware/auth.js (JWT autentifikatsiya)
│   │   └── socket/            (real-vaqt xabarlar)
│   ├── package.json
│   └── .env.example
│
└── frontend/         ← React ilovasi
    ├── src/
    │   ├── App.js
    │   ├── index.css          (yaxshilangan CSS — YANGI)
    │   ├── pages/
    │   │   ├── LandingPage.js (real rasmlar bilan — YANGI)
    │   │   ├── AuthPages.js   (Google OAuth — YANGI)
    │   │   ├── WorkersPage.js (to'liq xodimlar tizimi — YANGI)
    │   │   ├── HomePage.js
    │   │   ├── SearchPage.js
    │   │   └── ...
    │   ├── components/
    │   │   ├── Sidebar.js     (Xodimlar linki bilan — YANGI)
    │   │   ├── Header.js      (yaxshilangan — YANGI)
    │   │   └── UI.js
    │   ├── contexts/AuthContext.js  (Google OAuth — YANGI)
    │   └── services/api.js
    ├── package.json
    └── .env.example
```

## ⚡ Ishga tushirish

### 1. Backend
```bash
cd backend
cp .env.example .env
npm install
npm run dev
# Server: http://localhost:5000
```

### 2. Frontend (yangi terminal)
```bash
cd frontend
cp .env.example .env
npm install
npm start
# App: http://localhost:3000
```

## 🔑 Demo kirish
- **Email:** istalgan email yozing
- **Parol:** istalgan parol yozing
- **Admin:** admin@talentflow.com
- **Google:** "Google orqali kirish" tugmasini bosing

## 🌟 Yangi funksiyalar (v2.0)

### 👥 Xodimlar boshqaruvi (`/workers`)
1. **Arizachilar** — Ro'yxatdan kelib tushgan arizalar
2. **Intervyu** — Har bir arizachi ustiga bosib intervyu o'tkazing (5 savol)
3. **Qabul/Rad** — Intervyu natijasiga qarab qaror qabul qiling
4. **Vazifa yuborish** — Yo'riqnoma yozing va link yuboring
5. **Ishchi oynasi** — Ishchi link ochadi va "Bajardim" bosar
6. **To'lov** — Nechi so'm o'tkazishni kiritib to'lov qiling

### 🎨 CSS yaxshilandi
- Inter + Plus Jakarta Sans shriftlari
- Dark/Light mode toggle
- Glass morphism effektlar
- Animatsiyalar va micro-interactions

### 🔐 Google OAuth
- API: `free_user_3FiPNLMY74FX563Jy2H3XxedDiG`
- Haqiqiy Google One Tap modal
- Apple Sign In ham qo'llab-quvvatlanadi

### 📸 Rasmlar
- Sticker o'rniga reqres.in dan haqiqiy foydalanuvchi rasmlari
- Landing page hero da overlap avatarlar
- Testimoniallarda real fotolar

## 🔌 API Endpointlar

| Method | URL | Tavsif |
|--------|-----|--------|
| POST | /api/auth/signup | Ro'yxatdan o'tish |
| POST | /api/auth/login | Kirish |
| POST | /api/auth/google | Google OAuth |
| GET | /api/workers/applicants | Arizachilar ro'yxati |
| PUT | /api/workers/:id/status | Qabul/rad etish |
| POST | /api/workers/:id/task | Vazifa yuborish |
| PUT | /api/workers/task/:id/done | Bajardim |
| POST | /api/workers/:id/pay | To'lov o'tkazish |
| POST | /api/ai/match | AI matching |
| POST | /api/ai/chat | AI chat |
| GET | /api/professionals | Mutaxassislar |
| GET | /api/health | Server holati |
