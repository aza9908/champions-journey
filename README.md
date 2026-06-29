# 🏆 Champion's Journey

Developed by Azamat Armanuly and Kuanysh Magauin.

A gamified pupil‑tracking and learning‑path app for robotics schools — built mobile‑first as an installable PWA. Coaches manage attendance and payments, pupils follow a Duolingo‑style robotics path, and the whole thing runs from a single HTML file.

**Live demo:** https://championsjourney.netlify.app/

> Built for Kazakhstani robotics programs (FIRST · WRO · STEM). Interface in Russian, Kazakh and English.

---

## ✨ Features

- **Gamified learning path** — a progression‑locked "journey" of robotics lessons (Intro → Building → Movements → competitions). Each lesson links to its Canva material and unlocks the next once completed.
- **Placement survey** — a short onboarding quiz on the landing screen estimates a pupil's level; those who already know the fundamentals are recommended and unlocked into the **Olympiad** track.
- **Weekly timetable** — recurring Sunday classes in two group slots (13:00 / 15:00), with a calendar view. Schedule is presented as flexible (date, time and track chosen at registration).
- **Coach CRM** — pupil journal with attendance, lessons covered, per‑pupil **school**, and payment tracking (paid / unpaid, totals, debtors).
- **Multi‑language** — full Russian / Kazakh / English UI, switchable at runtime.
- **Installable PWA** — add to home screen, custom icon, offline support via a service worker, web app manifest.
- **Optional cloud backend** — drop‑in Firebase Authentication + Firestore for real accounts and cross‑device sync (off by default; see below).
- **No build step** — everything is one self‑contained `index.html`.

---

## 🧱 Tech stack

| Area | Technology |
|------|------------|
| Markup | **HTML5** (single‑file SPA) |
| Styling | **CSS3** (custom properties, no framework) |
| Logic | **JavaScript** (vanilla ES6+, no dependencies, no bundler) |
| App shell | **PWA** — service worker (`sw.js`) + embedded web app manifest |
| Optional backend | **Firebase** — Authentication (email/password) + Cloud Firestore |
| Hosting | **Netlify** (also works on GitHub Pages, Vercel, Cloudflare Pages) |

The app is intentionally dependency‑free and framework‑free: the entire client is hand‑written HTML/CSS/JS so it can be deployed by dropping two files on any static host.

---

## 📁 Project structure

```
champions-journey/
├── index.html   # the entire app — markup, styles, logic, i18n, seed data
├── sw.js        # service worker (offline cache + installability)
└── README.md
```

---

## 🚀 Run / deploy

**Locally** — it's static, so any static server works:

```bash
# from the project folder
python3 -m http.server 8080
# open http://localhost:8080
```

**Netlify** — drag the folder onto https://app.netlify.com/drop, or connect this repo.

**GitHub Pages** — Settings → Pages → deploy from `main` branch (root).

To feel like a native app, open the live URL on a phone → **Add to Home Screen** (iOS Safari) or **Install app** (Android Chrome).

---

## 🔌 Optional: enable the Firebase backend

By default the app stores data per‑device in `localStorage`. To switch on real accounts and cloud sync:

1. Create a project at https://console.firebase.google.com
2. **Authentication → Email/Password → Enable**
3. **Firestore Database → Create** (start in test mode, then lock down with the rules below)
4. **Project settings → Your apps → Web** → copy the `firebaseConfig`
5. Paste it into the `firebaseConfig` block near the top of `index.html`
6. **Authentication → Settings → Authorized domains** → add your deploy domain
7. Set Firestore security rules:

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

Once a valid config is present, the app shows an email/password sign‑in and stores each user's data at `users/{uid}` in Firestore. Leave the config as the placeholder to keep running purely on local storage.

---

## 🗺️ Roadmap

- Per‑school workspaces and coach/parent/pupil account separation
- Real payment integration
- Coach dashboards and exportable attendance reports
- Richer Olympiad‑track content (FLL, FTC, VEX, drones)

---

## 📄 License

Released under the MIT License — see [LICENSE](LICENSE).

---

Made in Astana, Kazakhstan 🇰🇿
