# HypeX

HypeX (this repository is named HyperX) is a second-screen web app for cricket fans: it shows a match scoreboard, uses the Google Gemini API to turn a match moment into commentary, a meme caption and a reel caption, and adds simple fan interactions such as reactions, a prediction poll and a cheer battle.

![Next.js](https://img.shields.io/badge/Next.js-16.2.6-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19.2.4-61DAFB?style=flat&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20Firestore-FFCA28?style=flat&logo=firebase&logoColor=black)
![Google Gemini API](https://img.shields.io/badge/Google%20Gemini%20API-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-orange?style=flat)

## Overview

HypeX is a client-side Next.js (App Router) prototype. Match data comes from a built-in simulator that stores three seeded matches in `localStorage` (with an optional RapidAPI cricket-scores fetch). You can trigger events such as a six, four, wicket or last over, and the scoreboard, timeline and an animated SVG pitch update. The AI features call the Gemini REST API directly from the browser. Fan interactions are stored in Firebase Firestore when Firebase is configured, and in `localStorage` otherwise, so the whole app runs with no backend.

**Problem it solves:** fans who post about a match while watching it have to write their own captions and jump between apps for the score and the conversation. HypeX puts the scoreboard, AI-written captions in three tones and lightweight fan polls on one screen.

## Features

**Match data**
- Three seeded matches (IND vs PAK, AUS vs ENG, IND vs AUS) kept in `localStorage`, re-read every 10 seconds.
- Event simulator buttons (Wicket, Six, Four, Last Over) that update score, overs, batter and bowler figures and a 6-item event timeline (`src/lib/rapidapi.js`).
- Optional fetch of live matches from a RapidAPI cricket endpoint when `NEXT_PUBLIC_RAPIDAPI_KEY` is set. Only teams, score, overs, status and venue are mapped; batter and bowler figures for fetched matches are placeholders.
- Animated SVG cricket pitch showing a ball path for each event type (`src/components/CricketPitch.js`).

**AI features (Google Gemini API)**
- Hype composer: sends a match moment to Gemini with one of three prompt styles (casual, hardcore commentator, meme) and parses the reply into Commentary, Meme and Reel Caption sections, each with a copy button.
- Auto-hype toggle on the home page that generates content whenever a simulated event fires.
- Match assistant chat that includes the current score, batters, bowler and recent events in the prompt.
- AI Lab page that keeps the last 10 generations in `localStorage`. Generations from the AI Lab and the match centre are also posted to the shared highlights feed.

**Fan interaction**
- Emoji reactions, a one-vote-per-browser prediction poll and a two-team cheer battle.
- Highlights feed, newest first (Firestore query limited to 30), with one upvote per browser.
- Synced through Firestore documents (`hypex/reactions`, `hypex/predictions`, `hypex/cheers`) and a `highlights` collection when Firebase is configured; otherwise stored in `localStorage` and synced between tabs of the same browser.

**UI**
- Dark and light themes with the choice saved in `localStorage`.
- Pages: `/` (tabbed match cockpit), `/dashboard`, `/match/[id]`, `/ai-studio`, `/fan-arena`, `/highlights`.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, React Compiler enabled), React 19 |
| Language | JavaScript |
| Styling | Tailwind CSS 4, custom CSS variables in `src/app/globals.css`, Google Fonts (Inter, Outfit) |
| AI | Google Gemini API (REST `generateContent`, model `gemini-pro`), called from the browser |
| Realtime data | Firebase Firestore (optional) with `localStorage` fallback |
| Match data | Local simulator; optional RapidAPI cricket endpoint |
| Tooling | ESLint 9 (`eslint-config-next`) |

## Architecture

Everything runs in the browser. There are no API routes or server code in this repository.

```mermaid
flowchart LR
    UI["Pages<br/>/, /dashboard, /match/[id],<br/>/ai-studio, /fan-arena, /highlights"]
    G["lib/gemini.js"]
    F["lib/firebase.js"]
    R["lib/rapidapi.js"]
    GA["Google Gemini API"]
    FS["Firebase Firestore"]
    RA["RapidAPI cricket scores"]
    LS[("Browser localStorage")]

    UI --> G
    UI --> F
    UI --> R
    G -->|"fetch generateContent"| GA
    G -.->|"on error: canned text"| UI
    F -->|"if Firebase configured"| FS
    F -->|"otherwise"| LS
    R -->|"if RapidAPI key set"| RA
    R --> LS
```

## Project Structure

```text
HyperX/
├── src/
│   ├── app/
│   │   ├── layout.js             # Root layout, page metadata, Navbar
│   │   ├── page.js               # Home: tabbed cockpit (live play, AI composer, fan arena, assistant)
│   │   ├── dashboard/page.js     # Match list with simulator reset
│   │   ├── match/[id]/page.js    # Match centre for one match
│   │   ├── ai-studio/page.js     # AI Lab: hype generator with local history
│   │   ├── fan-arena/page.js     # Reactions, prediction poll, cheer battle
│   │   ├── highlights/page.js    # Highlights feed with upvotes
│   │   └── globals.css           # Theme tokens and animations
│   ├── components/
│   │   ├── Navbar.js             # Navigation, theme toggle, Firebase status
│   │   └── CricketPitch.js       # SVG pitch with animated ball paths
│   └── lib/
│       ├── gemini.js             # Gemini calls, prompt styles, output parser, offline fallbacks
│       ├── firebase.js           # Firestore sync with localStorage fallback
│       └── rapidapi.js           # Optional RapidAPI fetch and localStorage match simulator
├── public/                       # Default Next.js SVG assets
├── .env.example                  # Environment variable template
├── next.config.mjs               # Enables the React Compiler
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 20.9 or newer (required by Next.js 16)
- npm
- A Google Gemini API key for real AI output (from Google AI Studio)
- Optional: a Firebase project with Firestore enabled, and a RapidAPI key for a cricket-scores API

### Installation

```bash
git clone https://github.com/parthu0030/HyperX.git
cd HyperX
npm install
cp .env.example .env.local
```

### Environment Variables

Set these in `.env.local`. All of them use the `NEXT_PUBLIC_` prefix, so Next.js includes their values in the JavaScript sent to the browser. Restrict each key in its provider's console (allowed referrers, API restrictions, quotas).

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_GEMINI_API_KEY` | Yes, for AI output | Google Gemini API key. If it is missing or invalid, every request fails and the app shows canned fallback text instead of AI output. |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | No | Firebase web API key. When empty, all fan data uses `localStorage`. |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | No | Firebase auth domain. |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | No | Firebase project ID (code falls back to `hypex-fan-dashboard`). |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | No | Firebase storage bucket. |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | No | Firebase messaging sender ID. |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | No | Firebase app ID. |
| `NEXT_PUBLIC_RAPIDAPI_KEY` | No | RapidAPI key. When empty, only the local simulator is used. |
| `NEXT_PUBLIC_RAPIDAPI_HOST` | No | RapidAPI host (default `cricbuzz-cricket-official-apis.p.rapidapi.com`). |

### Run locally

```bash
npm run dev      # development server on http://localhost:3000
npm run build    # production build
npm run start    # serve the production build on http://localhost:3000
npm run lint     # ESLint
```

## Testing

No automated tests yet.

`npm run build` completes. `npm run lint` currently reports 41 errors and 2 warnings, mostly unescaped quotes in JSX (`react/no-unescaped-entities`) and React Hooks rules (`set-state-in-effect`, `immutability`, `exhaustive-deps`).

## Screenshots

Screenshots to be added:

- [ ] Home cockpit, Live Play tab with the scoreboard, pitch animation and simulator buttons: `docs/screenshots/home-live.png`
- [ ] AI Hype Composer showing Commentary, Meme and Reel Caption output: `docs/screenshots/ai-composer.png`
- [ ] AI Match Assistant chat answering a score question: `docs/screenshots/match-assistant.png`
- [ ] Fan Arena with reactions, prediction poll and cheer battle: `docs/screenshots/fan-arena.png`
- [ ] Highlights feed with upvotes: `docs/screenshots/highlights.png`
- [ ] Matches dashboard: `docs/screenshots/dashboard.png`

## Limitations / Known Issues

- **API keys are exposed to the browser.** Gemini (sent as a `?key=` query parameter), Firebase and RapidAPI keys are all `NEXT_PUBLIC_` values. A server-side route would be needed to keep the Gemini key private.
- **Fallback output is not labelled.** When a Gemini call fails, `generateHypeContent` in `src/lib/gemini.js` returns pre-written text with no indication in the UI, and that text is still posted to the highlights feed.
- **Model ID may be outdated.** The code calls `gemini-pro` on the `v1beta` endpoint. If Google no longer serves that model, every request falls back to the canned text.
- **No authentication.** Firestore is written directly from the browser, so the Firestore security rules decide who can write. No rules file is included in this repository.
- **Match data is mostly simulated.** The home page always focuses the seeded IND vs PAK match, `/match/[id]` reads only from `localStorage`, and RapidAPI matches use placeholder player figures.
- **Simulator bug:** `triggerSimulatedEvent` sets the bowler's overs to the innings total (`src/lib/rapidapi.js:277`), which also skews the bowler's economy.
- The "Share" button in the AI Lab only shows a confirmation; posting to highlights already happens on every generation (`src/app/ai-studio/page.js:62`, `src/app/match/[id]/page.js:127`).
- `npm run lint` fails (see Testing).

## Roadmap

- Move Gemini calls into a Next.js Route Handler so the key stays on the server, and update the model ID.
- Show when output comes from the fallback instead of Gemini.
- Add Firestore security rules and anonymous Firebase Authentication.
- Map batter and bowler data from the live API, and let the home page follow a selected match.
- Fix the lint errors and add unit tests for `parseHypeOutput` and the simulator.

## Contributing

Fork the repository, create a feature branch, and open a pull request describing the change. Please run `npm run lint` and `npm run build` before submitting.

## License

No license has been selected yet, so all rights are reserved by the author. Please open an issue before reusing this code.

---
Built by **Parth Panchal** · [GitHub](https://github.com/parthu0030) · [LinkedIn](https://www.linkedin.com/in/panchal-parth-5414b6320)
