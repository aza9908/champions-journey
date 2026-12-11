# AGENTS.md

## What this is
Champion's Journey: a mobile-first PWA for robotics schools in Kazakhstan. Pupils follow a gamified learning path; coaches use a CRM for students, groups, attendance and payments. UI in Russian, Kazakh and English. Live on Netlify.

## Stack and layout
- TypeScript, Vite 6 multi-page app (each screen is its own HTML page), Firebase Auth + Firestore (`firebase` v11).
- `index.html` landing, `pages/` login and auth, `app/*.html` app screens. Page list lives in `vite.config.ts`.
- `src/core/` firebase config, nav, theme, types. `src/pages/` thin entry point per HTML page. `src/crm/` teacher CRM. `src/app/_raw.js` app logic (source of truth), `src/app/app-engine.ts` generated from it.
- `styles/` shared CSS, `public/sw.js` service worker, `docs/crm/ARCHITECTURE.md`, `legacy/` old monolith (reference only).
- `scripts/` build helpers and a Firebase seeding script.

## Commands
```bash
npm install
npm run dev          # http://localhost:5173
npm run build        # node scripts/build-app-engine.mjs && vite build -> dist/
npm run preview
npm run typecheck    # tsc -b --noEmit
```
There are no automated tests. Run `npm run typecheck` and `npm run build` before committing.

## Conventions
- Edit app logic in `src/app/_raw.js`, then run `node scripts/build-app-engine.mjs`. Do not hand-edit `src/app/app-engine.ts`.
- After changing the page list, run `node scripts/generate-html-pages.mjs` and keep `vite.config.ts` inputs in step. That script overwrites the HTML shells.
- `tsconfig.json` only covers `src/core` and `src/pages`; `src/crm` and the generated engine are excluded from typecheck.
- All state syncs to Firestore at `users/{uid}`; saves go through a JSON round-trip so Firestore never gets `undefined`.

## Do not
- Do not run `node scripts/seed-test-accounts.mjs`: it creates or overwrites users in the live Firebase project.
- Do not change the Firebase project config in `src/core/firebase.ts` or Firestore rules without the owner.
- Do not trigger Netlify deploys. `netlify.toml` runs `npm run build` and publishes `dist/` for the live site.
- Do not commit `.env`, `dist/`, `node_modules/` or `.netlify/`.
