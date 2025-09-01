# Stonewolf Golf (Course-locked)

A polished 4-player scoring app with GPS-to-pin yardage for **Stonewolf Golf Club (IL)**. Built with Vite + React + Tailwind.

## Dev
```bash
npm i
npm run dev
```
Visit http://localhost:5173

## Deploy to GitHub Pages
- Edit `vite.config.ts` and set `base: '/<your-repo>/'`
- Run:
```bash
npm run deploy
```
Enable Pages in repo settings to serve `gh-pages` branch.

## Notes
- Replace `public/icons/icon-192.png` and `icon-512.png` with your logo.
- Optional realtime sync: in `src/App.tsx`, set `ENABLE_FIREBASE = true` and paste your Firebase web app config (Realtime Database).
