# 🏆 Champion's Journey

Developed by Azamat Armanuly and Kuanysh Magauin.

A gamified pupil‑tracking and learning‑path app for robotics schools — built mobile‑first as an installable PWA. Coaches manage attendance and payments, pupils follow a Duolingo‑style robotics path.

**Live demo:** https://championsjourney.netlify.app/

> Built for Kazakhstani robotics programs (FIRST · WRO · STEM). Interface in Russian, Kazakh and English.

---

## ✨ Features

- **Gamified learning path** — progression‑locked robotics lessons with Canva materials
- **Placement survey** — onboarding quiz unlocks the Olympiad track for advanced pupils
- **Weekly timetable** — calendar with recurring class slots
- **Coach CRM** — pupils, groups, sessions, payments, reports
- **Multi‑language** — Russian / Kazakh / English
- **Installable PWA** — service worker + web app manifest
- **Firebase backend** — optional email/password auth and Firestore sync

---

## 🧱 Tech stack

| Area | Technology |
|------|------------|
| Language | **TypeScript** |
| Build | **Vite 6** (multi‑page app) |
| Styling | **CSS3** (`styles/main.css`, `styles/crm.css`) |
| Backend | **Firebase** — Auth + Firestore |
| Hosting | **Netlify** (`dist/`) |

Each screen is a **separate HTML page** (not a single monolithic `index.html`), which keeps bundles scoped and avoids inline script in markup.

---

## 📁 Project structure

```
champions-journey/
├── index.html              # landing (Vite entry)
├── pages/login.html        # role picker
├── pages/auth.html         # Firebase sign‑in / sign‑up
├── app/*.html              # main app screens (home, journey, CRM, …)
├── src/
│   ├── core/               # nav, firebase, types, theme
│   ├── pages/              # thin TS entry points per HTML page
│   ├── app/app-engine.ts   # generated from legacy logic
│   └── crm/                # teacher CRM module
├── styles/                 # shared CSS
├── scripts/
│   ├── build-app-engine.mjs
│   ├── generate-html-pages.mjs
│   └── seed-test-accounts.mjs
├── legacy/index.monolith.html   # original single‑file backup
└── public/sw.js            # service worker
```

---

## 🚀 Development

```bash
npm install
npm run dev          # http://localhost:5173
npm run build        # output → dist/
npm run preview      # preview production build
```

Regenerate HTML shells after changing page list:

```bash
node scripts/generate-html-pages.mjs
```

Regenerate app engine after editing `src/app/_raw.js`:

```bash
node scripts/build-app-engine.mjs
```

### Test accounts (Firebase)

```bash
node scripts/seed-test-accounts.mjs
```

Password: `TestCJ2026!` — emails: `student@`, `teacher@`, `parent@`, `admin@` + `championsjourney.test`

---

## 🔌 Firebase

Config lives in `src/core/firebase.ts`. Firestore rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

---

## 📄 License

MIT — see [LICENSE](LICENSE).

Made in Astana, Kazakhstan 🇰🇿
