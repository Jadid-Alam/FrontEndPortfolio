# Portfolio

## Overview
Personal portfolio website showcasing projects, skills, and experience. Built with React + Vite and Material-UI, featuring dark/light mode and smooth animations.

## Features
- **Project Showcase** — expandable cards with tech stack icons, images, and detail paragraphs
- **Experience Timeline** — animated timeline of professional roles
- **Dark / Light Mode** — persisted across the session
- **Scramble Mini-Game** — real-time multiplayer word scramble over WebSockets
- **Trading Dashboard** — hidden analytics dashboard (password-gated)

## Technology Stack
- **Frontend:** React 19, Vite 6, Material-UI, Framer Motion, Tailwind CSS
- **Backend:** Rust (WebSocket game server hosted on VPS)
- **Hosting:** Vercel (frontend) / VPS with NGINX (game backend)

## Commands

| Command | Description |
|---|---|
| `npm install` | Install dependencies |
| `npm start` | Start dev server at `http://localhost:5173` |
| `npm run build` | Build for production (output → `dist/`) |
| `./deploy.sh` | Build and deploy to `/var/www/jadid-alam.com` with correct NGINX permissions |
| `npm run preview` | Preview the production build locally |
| `npm test` | Run tests with Vitest |

## Content Management

Project and experience data is stored in JSON files under `public/data/`:

```
public/
  data/
    projects.json      ← project cards
    experiences.json   ← experience timeline
  images/
    icons/             ← tech stack icons (svg/png)
    photos/            ← project screenshots & gifs
```

To update content, edit the JSON files and redeploy.

To add new images or icons, add the file to `public/images/icons/` or `public/images/photos/` and reference it by path (e.g. `/images/icons/typescript.svg`).

## Project Structure

```
src/
  Pages/
    Home.jsx
    Projects.jsx        ← loads from public/data/projects.json
    Experience.jsx      ← loads from public/data/experiences.json
    ContactMe.jsx
    Scrabble.jsx
    TradingDashboard.jsx
  Components/
    TopPanel.jsx
    FooterPanel.jsx     ← hidden nav buttons in copyright row
    ProjectButton.jsx
    ExperienceSection.jsx
    BackgroundEffect.jsx
  theme.js
```

## License
Personal project — not open-source licensed.
