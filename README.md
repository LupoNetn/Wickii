# Wickii

**Wickii — "Learn in Bits"**: a React + Vite frontend prototype for a bite-sized educational video platform, with a landing page, a video feed, a video detail player, a create/upload form, and a profile page.

> **Current status:** a frontend prototype. The feed and detail pages fetch real stock videos from the Pexels API, but accounts, uploads, likes/saves, comments, and profile data are mocked or local-only. There is no Wickii backend in this repository.

> **Repository note:** `Wickii` and `Wickii.io` contain the same application code. The only differences are deployment settings — this repository uses the Vite base `/Wickii/` and the GitHub Pages homepage for `Wickii`, while `Wickii.io` uses `/Wickii.io/`. This repository also has a committed `.env` file; it should be removed from version control and any credentials in it rotated, since committed secrets must be treated as public. Consider keeping one canonical repository to avoid the copies drifting apart.


## Overview

The idea is a community learning feed: short educational videos you can browse, watch, like, save, and eventually publish yourself. The implemented slice is the browsing experience — a grid of Pexels videos filtered to learning-related topics, a detail player, and the surrounding app chrome (sidebar on desktop, bottom bar on mobile). The create and profile screens exist as UI with mock data.

## Features (implemented)

- **Landing page** (`/`) — hero with feature cards and a testimonial carousel that auto-advances every five seconds (testimonials are static placeholder content).
- **Video feed** (`/feed`) — fetches 9 videos from the Pexels Videos API using a randomly chosen topic from `education`, `technology`, `science`, `learning`, and `students`; shows skeleton cards while loading.
- **Video cards** — inline play/pause with a progress bar and time display, plus like, save, and comment toggles held in local component state. Clicking the video area navigates to the detail page.
- **Video detail** (`/feed/:id`) — fetches that video from Pexels by ID and plays it with native controls and autoplay, with loading and error states and the same local like/save/comment toggles.
- **Create page** (`/create`) — pick a video file and preview it locally via an object URL; title, description, and category (Technology, Education, Science, Programming, Design, Business) fields with the submit button disabled until a file and title are present. Submission is simulated with a timer — nothing is uploaded.
- **Profile page** (`/profile`) — mock user, stats, and video/saved tabs with placeholder cards.
- **Sign-up / log-in screens** (`/signup`, `/login`) — form UI with basic client-side validation on sign-up (required fields, password and username minimum lengths).
- **Responsive app shell** — feed/create/profile share a layout with a desktop sidebar and a mobile bottom navigation bar; the landing and auth pages sit under a navbar/footer layout.
- **GitHub Pages deployment** — a GitHub Actions workflow (`.github/workflows/deploy.yml`) installs with `npm ci`, builds, and publishes `dist` to the `gh-pages` branch on pushes to `main`. Routing uses `HashRouter`, and the Vite `base` is set to `/Wickii/` to match this repository name. The `homepage` field in `package.json` is `https://luponetn.github.io/Wickii`.

## Routes

| Route | Page | Notes |
| --- | --- | --- |
| `/` | Home (hero + testimonials) | Public |
| `/signup` | Sign-up form | Validation only; navigates to `/feed` |
| `/login` | Log-in form | Submit handler is a stub |
| `/feed` | Pexels video feed | Wrapped in `FeedProtected`, which currently always allows access |
| `/feed/:id` | Video detail player | Fetches from Pexels by ID |
| `/create` | Create/upload form | Local preview; simulated upload |
| `/profile` | Profile | Mock data |

## How it fits together

```mermaid
flowchart TD
    Main["src/main.tsx"] --> App["src/App.tsx<br/>HashRouter + Routes"]
    App --> Shell["AuthorizedLayout<br/>Navbar + Footer"]
    Shell --> Home["Home<br/>Header + UserStats"]
    Shell --> Auth["SignUp / LogIn forms"]
    Shell --> AppLayout["AppLayout<br/>FeedSideBar / FeedBottomBar"]
    AppLayout --> Feed["FeedPage<br/>random topic, 9 videos"]
    AppLayout --> Detail["VideoDetail<br/>/feed/:id"]
    AppLayout --> Create["Create<br/>local file preview"]
    AppLayout --> Profile["Profile<br/>mock data"]
    Feed --> Card["VideoCard<br/>play/pause, like/save toggles"]
    Card -->|click| Detail
    Feed -->|GET videos/search| Pexels["Pexels Videos API"]
    Detail -->|GET videos/videos/:id| Pexels
    Guard["FeedProtected<br/>Supabase auth listener,<br/>always renders children"] -.-> Feed
    Supabase["Supabase client<br/>(src/supabase-client.ts)"] -.-> Guard
```

The only live data source is the Pexels API. A Supabase client is configured and an auth-state listener is subscribed in `FeedProtected`, but access is deliberately not enforced and no Supabase query or auth call is made anywhere in the app.

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | React 18.2, TypeScript ~5.7, Vite 6 |
| Routing | React Router DOM 6 (`HashRouter`) |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`), PostCSS, Autoprefixer |
| Icons | React Icons |
| External services | Pexels Videos API (feed/detail), Supabase JS client (configured, effectively unused) |
| Deployment | GitHub Actions → GitHub Pages (`gh-pages`) |

## Project structure

```text
src/
  main.tsx               Entry point
  App.tsx                HashRouter route definitions
  supabase-client.ts     Supabase client creation
  pages/
    Home.tsx             Landing page
    Create.tsx           Upload form (simulated submit)
    Profile.tsx          Mock profile
  components/
    AuthorizedLayout.tsx Navbar/footer shell
    AppLayout.tsx        Sidebar + mobile bottom-bar shell
    FeedPage.tsx         Pexels feed grid
    VideoCard.tsx        Feed card with inline player
    VideoDetail.tsx      Detail player
    FeedProtected.tsx    Route guard (currently permissive)
    SignUp.tsx  LogIn.tsx
    Header.tsx  UserStats.tsx  Navbar.tsx  Footer.tsx
    FeedSideBar.tsx  FeedBottomBar.tsx  BottomBar.tsx  FeedGrid.tsx
  context/ThemeContext.tsx  Theme provider (defined, not mounted)
  hooks/useThemeStyles.ts
.github/workflows/deploy.yml  GitHub Pages deployment
```

## Getting started

```bash
npm install
npm run dev
```

Other scripts from `package.json`:

```bash
npm run build     # tsc && vite build
npm run preview   # preview the production build
npm run deploy    # predeploy builds, then gh-pages -d dist
```

Note that `npm run dev` serves the app under the configured Vite `base` path (`/Wickii/`), which is set for GitHub Pages hosting under this repository's name.

## Configuration and credentials

The code reads **no environment variables**. The Pexels API key and the Supabase project URL and anon key are hard-coded in the source (`src/components/FeedPage.tsx`, `src/components/VideoDetail.tsx`, and `src/supabase-client.ts`). Before building on this project:

- move those values into environment variables (for example `VITE_`-prefixed names read via `import.meta.env`),
- rotate/revoke the exposed keys, since anything committed to a public repository should be treated as public, and
- remember that a browser-shipped key is visible to visitors regardless, so provider-side restrictions and row-level security matter.

## Testing

There are no automated tests and no test script in `package.json`. ESLint is configured (`eslint.config.js`) but there is no `lint` script; run it via `npx eslint .` if needed.

## Design notes and trade-offs

- **Pexels as a stand-in catalogue** makes the feed feel real without a backend or user uploads, but the content is generic stock video, not community lessons, and each load picks a random topic.
- **`HashRouter` + Vite `base`** is a pragmatic fit for GitHub Pages, where there is no server rewrite for SPA routes; the trade-off is hash-based URLs.
- **Permissive route guard:** `FeedProtected` keeps the Supabase auth subscription in place for a future implementation while always rendering the feed, so the demo is never blocked by auth — but it also means nothing is actually protected.
- **Local-only interactions** (likes, saves, comments, upload, profile) keep the prototype self-contained; none of them persist across reloads or users.

## Limitations

- No real accounts: sign-up validates input and navigates to the feed without creating a user (the Supabase sign-up call was removed/commented out), and log-in does nothing on submit.
- No upload or storage: the create form only previews the selected file locally and simulates uploading.
- Profile, stats, testimonials, and engagement counts (for example "2.5k learned") are mock/placeholder content.
- Likes, saves, and comments are local state only and reset on navigation or reload.
- `ThemeContext` and a few components (`BottomBar`, `FeedGrid`) are defined but not used by the routed app.
- Hard-coded API credentials in source (see above).
- No tests, and no license file in the repository.

## Next steps (suggested)

1. Move credentials to environment variables and rotate the exposed keys.
2. Wire Supabase Auth for real sign-up/log-in and make `FeedProtected` enforce a session.
3. Implement uploads (storage + metadata table) so the feed can show user content instead of only Pexels results.
4. Persist likes/saves/comments and replace the mock profile with real user data.
