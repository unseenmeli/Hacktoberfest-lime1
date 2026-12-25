<div align="center">

<img src="assets/icon.png" alt="Swipe logo: a light letter S with a sound wave on a dark background" width="140">

<h1>Swipe</h1>

<h3>Find your next night out, one swipe at a time.</h3>

<p>
A mobile app for discovering live events in Tbilisi, saving the ones you like,<br>
and seeing which of your friends are into them too.
</p>

<p>
<a href="#what-makes-swipe-good">Why it's good</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#technical-choices-that-matter">Technical choices</a> &nbsp;·&nbsp;
<a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
<a href="#api-server">API server</a>
</p>

<img alt="Expo" src="https://img.shields.io/badge/Expo_54-111111?style=flat-square&logo=expo&logoColor=white">
<img alt="React Native" src="https://img.shields.io/badge/React_Native-111111?style=flat-square&logo=react&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=white">
<img alt="InstantDB" src="https://img.shields.io/badge/InstantDB-111111?style=flat-square">
<img alt="Claude" src="https://img.shields.io/badge/Claude-111111?style=flat-square">

</div>

<br>

<img src="docs/images/hero.svg" alt="Conceptual illustration: a stack of abstract event cards with three gestures, swipe left to pass, right to like and up for details. Small circles on the top card stand for friends who liked it. Not a screenshot." width="100%">

---

## Meet Swipe

Swipe is an Expo / React Native app (`app.json` name "Swipe"). Events appear as cards: swipe to pass, like, or open details. Liked events are collected in your list, and each card shows which of your friends liked it. An optional backend uses Claude to tag and explain events.

<br>

## What makes Swipe good

<table>
<tr>
<td width="50%" valign="top">

<h3>Discovery in one gesture</h3>
<p>Left passes, right likes and up opens details. Choosing becomes a reflex, and every right swipe is saved as a real record linking you to the event.</p>

</td>
<td width="50%" valign="top">

<h3>Friends make it social</h3>
<p>Each card surfaces which of your friends liked the event. It comes straight from the data graph, with no separate "activity" system to maintain.</p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>AI where it earns its keep</h3>
<p>A fast, inexpensive Claude model tags each event with a genre, and a stronger one writes a short attendee guide. The API key never ships in the app.</p>

</td>
<td width="50%" valign="top">

<h3>A real local event feed</h3>
<p>Events come from Resident Advisor and TKT.ge, normalised into one schema and uploaded in bulk, so the deck is full of actual Tbilisi listings.</p>

</td>
</tr>
</table>

<br>

## Features

| Feature | What it does |
|:---|:---|
| **Event cards** | A swipeable deck (left, right, up gestures) built with `react-native-gesture-handler` and Reanimated, with events loaded live from InstantDB. An `EventsProvider` (`src/lib/EventsContext.tsx`) loads them once per session and keeps your place in the deck while you move around the app |
| **Likes** | Swiping right saves the event to your liked list (`likedEvents` screen) |
| **Genres** | Pick the genres you care about during onboarding (`intro`, `chooseGenre`); they are stored on your profile. Each card also gets a genre tag from the API |
| **Friends** | Send and accept friend requests between profiles, and see friends' likes on events |
| **Sign-in** | Passwordless email magic code via InstantDB auth; a profile is created automatically on first login |
| **AI guide** | The details view can request an AI-written guide for the event (what to expect, tips, how to get there) |

<br>

## Technical choices that matter

### A like is a record, and the social layer is a query

<img src="docs/images/social-graph.svg" alt="Diagram: two profiles linked as friends. A swipe right creates a like record linking a profile to an event. On a card, the app follows event to likes to profiles and keeps the profiles in your friends list." width="100%">

The schema in `src/instant.schema.ts` models `profiles`, `events` and `likes` with links between them. One live query loads each event together with its likes and the profile behind each like; the home screen then keeps the likes whose profile is in your friends list.

**Why it matters:** "your friends liked this" costs no extra backend. Adding a new signal, such as a friend's note, is one more entity and link rather than a new system.

### Friend requests without a status field

Friendship is a pair of directional links (`friends` and `friendsOf`) between profiles. The friends screen derives pending requests as people who have linked to you but whom you have not linked back.

**Why it matters:** there is no request state to keep in sync or clean up. Accepting is simply creating the missing link.

### Cheap model for tags, strong model for prose

<img src="docs/images/pipeline.svg" alt="Architecture diagram: events from RA.co and TKT.ge are combined, uploaded to InstantDB with the admin SDK and shown in the Swipe app. The app calls a small Express API server that asks Claude for a genre tag with a fast model and an attendee guide with a stronger model. The API key stays on the server." width="100%">

`server/server.js` exposes two endpoints:

- `/api/detect-genre` sends the lineup, venue and description to a Haiku model with a 20-token limit and returns one or two words. If the call fails, it falls back to a generic "Music" tag so the card still renders.
- `/api/analyze-event` asks a Sonnet model for a guide under about 400 words, tailored to the genre (what to wear, when to arrive, how to get home). The prompt forbids links and generic advice, and the server adds a Google Maps search URL for the venue.

**Why it matters:** the small, frequent call is fast and cheap, and the larger call runs only when a person asks for details. Because the key lives on the server, the mobile bundle contains no secret.

### Getting real data in

Resident Advisor's listing page sits behind bot protection, so `ra-scraper/` uses a browser (Playwright) only to collect event ids, then fetches full details from the site's GraphQL endpoint. TKT.ge exposes a JSON API. `combine-events.js` merges the results into one file, and `scripts/upload-events.js` writes them to InstantDB with the admin SDK, keyed by a unique `eventId` so events are identified consistently.

**Why it matters:** a swipe app is only as good as its deck. Normalising two sources into one `events` shape lets the app stay simple.

### Fetch once, keep your place

`EventsProvider` wraps the app in `src/app/_layout.tsx` and holds both the events list and the current card index.

**Why it matters:** switching between Home, Friends and Settings does not reload the deck or reset your position.

<br>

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
- **API server URL:** the home screen reads `EXPO_PUBLIC_API_URL` (an Expo public environment variable, read when the app is bundled) and falls back to a local-network address meant for development. Set it to your deployment of `server/`. The `extra.apiUrl` field in `app.json` is not used by the current source.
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
  app/                  Expo Router entry, layout (EventsProvider) and InstantDB client (db.ts)
  components/screens/   login, intro, chooseGenre, homescreen, likedEvents, friends, settings
  lib/                  useEnsureProfile, EventsContext
  instant.schema.ts
instant.perms.ts        Permission rules
server/                 Express + Claude API
scripts/                Event upload script
ra-scraper/             Event scraping experiments and data
docs/images/            Conceptual illustration and diagrams used in this README
ios/                    Native iOS project
```

## Notes

- Images in this README are conceptual illustrations, not screenshots.
- The scraping scripts are exploratory and some depend on third-party pages that can change.

## Built with

Expo 54 · Expo Router 6 · React 19 · React Native 0.81 · NativeWind 4 · Reanimated 4 · InstantDB · Express · Anthropic SDK

## License

No license file is included at the repository root (`server/package.json` declares MIT).
