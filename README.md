<div align="center">

<h1>Swipe</h1>

<h3>Find your next night out, one swipe at a time.</h3>

<p>
A mobile app for discovering live events in Tbilisi, saving the ones you like,<br>
and seeing what your friends are into.
</p>

<img alt="Expo" src="https://img.shields.io/badge/Expo-111111?style=flat-square&logo=expo&logoColor=white">
<img alt="React Native" src="https://img.shields.io/badge/React_Native-111111?style=flat-square&logo=react&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=white">
<img alt="InstantDB" src="https://img.shields.io/badge/InstantDB-111111?style=flat-square">
<img alt="Claude" src="https://img.shields.io/badge/Claude-111111?style=flat-square">

</div>

---

## Meet Swipe

Swipe is an Expo / React Native app (`app.json` name "Swipe"). Events appear as cards: swipe to pass, like, or open details. Liked events are collected in your list, and friends can see each other's likes. An optional backend uses Claude to tag and analyze events.

## Features

| Feature | What it does |
|:---|:---|
| **Event cards** | A swipeable deck (left, right, up gestures) built with `react-native-gesture-handler` and Reanimated, with events loaded live from InstantDB. On the latest `origin/main`, an `EventsProvider` (`src/lib/EventsContext.tsx`) loads them once per session and keeps your place in the deck across navigation |
| **Likes** | Swiping right saves the event to your liked list (`likedEvents` screen) |
| **Genres** | Pick the genres you care about during onboarding (`intro`, `chooseGenre`); they are stored on your profile |
| **Friends** | Send and accept friend requests between profiles, and see friends' likes on events |
| **Sign-in** | Passwordless email magic code via InstantDB auth; a profile is created automatically on first login |
| **AI analysis** | A small API server asks Claude to detect an event's genre and analyze it |

## Data model

Defined in `src/instant.schema.ts`: `profiles` (nickname, email, genres), `events` (title, date and times, venue, city, country, artists, image, RA and ticket URLs, description), and `likes`, plus a many-to-many `friends` link between profiles. Permission rules are in `instant.perms.ts`; review them before running against real users.

## Getting started

**Requirements:** Node.js and npm, plus Xcode or Android Studio for native builds.

```sh
npm install
npx expo start      # start the dev server
npm run ios         # expo run:ios
npm run android     # expo run:android
npm run web         # expo start --web
```

### Configuration

- **InstantDB app ID:** set in `src/app/db.ts`. For your own backend, create an app at [instantdb.com](https://www.instantdb.com), use `<YOUR_INSTANT_APP_ID>`, and push `src/instant.schema.ts` and `instant.perms.ts` with the Instant CLI.
- **API server URL:** the app reads `extra.apiUrl` from `app.json`. Point it at your own deployment of `server/`.
- **Bundle identifiers and EAS project ID** in `app.json` belong to the original author; replace them before building under your own account.

## Loading events

Events are rows in the `events` entity. `scripts/upload-events.js` uploads a scraped JSON file with the InstantDB admin SDK. It needs an admin token from your Instant dashboard, passed through the environment:

```sh
export INSTANT_ADMIN_TOKEN="<your-instant-admin-token>"
node scripts/upload-events.js
```

The `ra-scraper/` folder contains the exploratory scripts used to collect Tbilisi events from Resident Advisor and TKT.ge, plus their output. `ra-scraper/SCRAPING_SUMMARY.md` records what worked and what did not. Respect each site's terms of use before scraping.

## API server

`server/` is a small Express app that calls the Anthropic API.

| Endpoint | Purpose |
|:---|:---|
| `GET /health` | Health check |
| `POST /api/detect-genre` | Returns a one-to-two word genre for an event (uses a fast, inexpensive Claude model) |
| `POST /api/analyze-event` | Returns an AI analysis of an event |

```sh
cd server
npm install
export ANTHROPIC_API_KEY="<your-anthropic-api-key>"
npm run dev        # node --watch server.js, port from PORT (default 3001)
```

Never commit the key. `server/README.md` describes deployment on Render with `server` as the root directory.

## Project structure

```
src/
  app/                  Expo Router entry and InstantDB client (db.ts)
  components/screens/   login, intro, chooseGenre, homescreen, likedEvents, friends, settings
  lib/                  useEnsureProfile; EventsContext (on origin/main)
  instant.schema.ts
instant.perms.ts        Permission rules
server/                 Express + Claude API
scripts/                Event upload script
ra-scraper/             Event scraping experiments and data
ios/                    Native iOS project
```

## Built with

Expo 54 · Expo Router 6 · React 19 · React Native 0.81 · NativeWind 4 · Reanimated 4 · InstantDB · Express · Anthropic SDK

## License

No license file is included at the repository root (`server/package.json` declares MIT).
