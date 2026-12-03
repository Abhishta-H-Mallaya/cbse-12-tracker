# CBSE Class 12 Tracker

A mobile-friendly study planner for organizing CBSE Class 12 syllabus progress, questions, exams, and daily study targets.

## Features

- Track chapters, exercises, examples, and questions across Mathematics, Physics, Chemistry, Biology, and English.
- View study progress from a dashboard and keep track of upcoming exams.
- Generate daily and weekly study targets from the remaining workload and target completion date; adjust targets when needed.
- Log solved questions and review recent study activity.
- Create separate student profiles on the same device.
- Export and restore planner data as JSON, or transfer progress between devices using QR-based sync.
- Install the app as a Progressive Web App (PWA) on supported browsers.

## Tech stack

- React 18 and TypeScript
- Vite
- Tailwind CSS
- Browser `localStorage` for profile and planner data
- `qrcode.react` and `jsqr` for QR generation and scanning
- `lz-string` for compact sync payloads

## Getting started

### Requirements

- Node.js 18 or newer
- npm

### Install and run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite in your browser.

### Production build

```bash
npm run build
npm run preview
```

The production files are generated in `dist/`. Vercel and Netlify configuration files are included in the repository. See the [deployment guide](DEPLOYMENT_GUIDE.md) for deployment steps.

## Data and privacy

Planner data is stored in the browser's `localStorage` for the current site and device; the project does not use a hosted database or automatic cloud account sync. Use the app's JSON backup/restore or QR sync features to move data between devices. Export a backup before clearing browser site data, which can remove locally stored progress.

## Project structure

- `src/components/` - dashboard, subject trackers, exam countdown, study planner, profiles, and sync interfaces
- `src/context/PlannerContext.tsx` - profile and planner state management
- `src/data/` - initial syllabus and exam data
- `src/utils/` - calculations and QR sync helpers
- `public/` - PWA manifest, service worker, and app icon
