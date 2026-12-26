# Car Studio

**Your drive. Connected.** A premium, installable in-car dashboard PWA for video, maps, music and the web — built with React, Vite and plain JavaScript.

Car Studio runs in any modern browser and installs to an iPhone or Android home screen as a standalone, full-screen web app. It is a web app, **not** a native iOS app: there is no IPA to sideload, and it does not claim Apple CarPlay, Android Auto or built-in car-screen mirroring.

---

## Highlights

| Module | What it does |
| --- | --- |
| **Dashboard** | Hero clock gauge, greeting, live weather (with labelled sample fallback), battery level where the browser supports it, online status, and large shortcuts to every module. Fits portrait and landscape without scrolling. |
| **YouTube** | Video and channel search, thumbnails, titles, channels and durations, playback through the official YouTube IFrame Player API, related videos, search history, recently watched, favourites, and a reassuring error state for videos whose owner blocks embedding. |
| **Maps** | Leaflet + OpenStreetMap with place search, location permission, pins and accuracy ring, zoom, OSRM driving routes with distance, time and turn-by-turn steps, and one-tap hand-off to Apple Maps or Google Maps. |
| **Music** | HTML5 audio player with sample streams and local audio import (MP3, M4A, WAV, OGG, FLAC…), play/pause, previous/next, seek, volume, generated cover art, playlist, recently played and lock-screen controls through the Media Session API. |
| **Browser** | Address bar with Google search fallback, tab history, back/forward/refresh/home, bookmarks, history, progress indicator, and a safe external-tab card for sites that refuse to be embedded. |
| **Settings** | Dark/light theme, YouTube API key and SafeSearch, privacy toggles, clear history/favourites/cache, install instructions, update prompt, app info and offline status. |

Design: a calm night-drive cockpit — asphalt blacks, a blue-to-violet ambient glow, one hero instrument, and the Syne + Manrope type pairing. Large touch targets and safe-area support throughout.

---

## Tech stack

- **React 18** + **Vite 5** (JavaScript, JSX)
- **CSS3** with custom properties and a dark/light theme
- **PWA**: Web App Manifest, Service Worker, offline fallback page, PNG icons and iOS launch images
- **Leaflet 1.9** with OpenStreetMap tiles
- **lucide-react** icons; **@fontsource** self-hosted variable fonts (no font CDN)
- **LocalStorage** for settings and history; no backend, no accounts, no analytics

No API keys are bundled. `npm install` is the only setup step needed to run the app.

---

## Requirements

- **Node.js 18 or newer** (Node 20 LTS recommended) with npm — [nodejs.org](https://nodejs.org)
- A modern browser: Safari on iPhone/iPad, or Chrome/Edge/Firefox on desktop and Android
- For installation and location features on a phone: the app must be served over **HTTPS** (see [Deploying over HTTPS](#deploying-over-https))

---

## Quick start on Windows

1. Install Node.js 18+ from [nodejs.org](https://nodejs.org) (the LTS installer is fine).
2. Put the project folder wherever you like, then open **PowerShell** or **Command Prompt** in that folder.
3. Install dependencies and start the dev server:

   ```powershell
   npm install
   npm run dev
   ```

4. Open **http://localhost:5173** in your browser.

The dev server prints a **Network** address (for example `http://192.168.1.20:5173`). You can open that on a phone on the same Wi-Fi to preview the layout, but plain `http://` on a LAN address is **not** a secure context: service-worker installation, Add to Home Screen offline support and geolocation need HTTPS (or `localhost`).

To test the production build locally, including the service worker:

```powershell
npm run build
npm run preview
```

Then open **http://localhost:4173**.

> **Tip:** if PowerShell blocks `npm` with a script-execution error, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or use Command Prompt instead.

### Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite dev server with hot reload (`http://localhost:5173`) |
| `npm run build` | Create the production build in `dist/` |
| `npm run preview` | Serve the production build locally (`http://localhost:4173`) |

---

## Configuration

### YouTube API key (optional, for live search)

Without a key, YouTube runs on a small **curated starter catalogue** of publicly embeddable videos: browsing, playback, favourites and history all work, and the UI labels the content as starter/demo data. Live video and channel search needs your own **YouTube Data API v3** key.

**Get a key**

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and create (or pick) a project.
2. Go to **APIs & Services → Library**, search for **YouTube Data API v3** and enable it.
3. Go to **APIs & Services → Credentials → Create credentials → API key**.
4. Restrict the key (recommended): under **API restrictions**, allow only *YouTube Data API v3*. Browser-based calls cannot hide a key, so also set a sensible quota in the Cloud Console.

**Add it to Car Studio — choose one**

- **In the app:** open **Settings → YouTube**, paste the key and press **Save key**. It is stored only in this browser and sent only to `googleapis.com`. Use **Remove** to delete it.
- **At build time:** create a file named `.env.local` in the project root:

  ```env
  VITE_YOUTUBE_API_KEY=your_key_here
  ```

  Restart `npm run dev`, or rebuild before deploying. `.env.local` is listed in `.gitignore` — never commit it. On a hosting provider, add `VITE_YOUTUBE_API_KEY` as a build-time environment variable instead.

Settings → YouTube also offers a **SafeSearch** filter (Moderate, Strict or Off) for live searches.

### Services and data sources

Car Studio talks directly to these public services from your browser:

| Purpose | Service | Notes |
| --- | --- | --- |
| YouTube playback | `youtube.com/iframe_api`, `youtube.com/embed/…` | Official IFrame Player only. No scraping, no bypassing restrictions. |
| YouTube search and metadata | `googleapis.com/youtube/v3` | Only with your API key (quota applies). |
| Map tiles | `tile.openstreetmap.org` | © OpenStreetMap contributors. Dark mode is a CSS filter over the standard tiles. |
| Place search / reverse geocoding | `nominatim.openstreetmap.org` | Falls back to clearly labelled starter places when offline or unreachable. |
| Driving routes | `router.project-osrm.org` | Distance, time and steps; no live traffic. |
| Weather | `api.open-meteo.com` | Default location is Central London until you allow location access. Cached for 10 minutes. |
| Sample music | `soundhelix.com` | Public royalty-free sample MP3 streams, labelled **Sample stream**. |
| Turn-by-turn hand-off | `maps.apple.com`, `google.com/maps` | Opens in a new tab; Car Studio does not control those pages. |

These are best-effort community/public endpoints with usage policies and rate limits. They are fine for personal use; for a high-traffic public deployment you should use your own tile/geocoding/routing/weather provider under its terms.

---

## PWA, offline behaviour and icons

- `public/manifest.json` — name/short name **Car Studio**, `display: standalone`, `orientation: any`, `start_url: /`, theme `#05060a`, icons and app shortcuts (YouTube, Maps, Music).
- `public/service-worker.js` — precaches the app shell, `offline.html`, manifest and icons. App-shell files use stale-while-revalidate; remote images and map tiles use bounded runtime caches; API calls and audio streams are never cached. Navigations fall back to the cached app shell, then to `offline.html`.
- **The service worker only registers in the production build** (`npm run build` / `npm run preview` or a hosted HTTPS site) and only in a secure context. In `npm run dev` it is skipped by design.
- When a new service worker is waiting, **Settings → Install as an app** shows **Update to the new version**.
- When you are offline, the installed shell still opens; Dashboard, Settings and saved local data work, YouTube/Maps/Music show clear offline or error states, and the Browser module offers its offline fallback.

**Regenerating icons and splash screens** (only needed if you change `public/icons/icon.svg`):

```powershell
npm install --no-save sharp
node scripts/generate-pwa-assets.mjs
```

This rewrites the PNG icons (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, Apple touch icons) and the iPhone launch images in `public/icons/`.

---

## Installing on iPhone

1. **Host the production build over HTTPS** (Vercel, Netlify, Cloudflare Pages, GitHub Pages, or any HTTPS static host — see the next section). `http://` addresses and plain LAN IPs will not install.
2. On the iPhone, open the site in **Safari** (not Chrome or an in-app browser).
3. Tap the **Share** button, scroll down and choose **Add to Home Screen**.
4. Confirm the name **Car Studio** and tap **Add**.
5. Launch it from the home screen. It opens full-screen in standalone mode with its own splash screen and respects the notch and home indicator via safe-area insets.

Notes for iPhone users:

- Open the installed app once while online so the service worker can cache the app shell for offline launches.
- On Android/desktop Chrome or Edge, use the **Install Car Studio** button in Settings (or the browser's *Install app* menu item) when offered.
- Location and weather "use my location" ask for permission the first time; allow it for the best Maps and weather experience.
- Third-party content (YouTube videos, map tiles, live routes, sample audio) always needs an internet connection and stays subject to each provider's availability.

---

## Deploying over HTTPS

Build the app, then publish the `dist/` folder (or let the host build it for you):

- **Build command:** `npm run build`
- **Output / publish directory:** `dist`
- **Node:** 18 or newer
- **Routing:** Car Studio uses hash routes (`/#/youtube`, `/#/maps`, …), so no server rewrite rules are required. `wrangler.jsonc` includes an SPA fallback for the Freecode/Cloudflare Worker target anyway.

### Vercel

- Push the project to a Git repository, import it in Vercel, pick the **Vite** preset (`npm run build`, output `dist`) and deploy.
- Or use **Vercel Drop** to upload the project without Git; connect a repository later if you want automatic deploys on push.
- Add `VITE_YOUTUBE_API_KEY` in **Project Settings → Environment Variables** if you want live YouTube search built in (optional — users can also enter a key in Settings).

### Netlify

- **Drag and drop:** run `npm run build` locally, then drag the `dist` folder onto [app.netlify.com/drop](https://app.netlify.com/drop).
- **Git:** connect the repository with build command `npm run build` and publish directory `dist`.
- Add `VITE_YOUTUBE_API_KEY` under **Site configuration → Environment variables** if wanted.

### GitHub Pages

- A **user/organization site** (`https://<username>.github.io/`) or a **custom domain** serves the app from the domain root and works with the default build.
- A **project site** (`https://<username>.github.io/car-studio/`) lives under a subpath. Build with the base path so scripts and icons resolve:

  ```powershell
  $env:BASE_PATH="/car-studio/"
  npm run build
  ```

  (In bash: `BASE_PATH=/car-studio/ npm run build`.) Then publish the contents of `dist/`, for example with the `gh-pages` package or a Pages workflow.

  **Important:** the manifest intentionally uses root-relative `start_url: "/"`, `scope: "/"` and icon paths as required by the spec. Installing from a project subpath can therefore point the installed app at the wrong location. For GitHub Pages, prefer a user site or custom domain at the root; otherwise adjust `start_url`, `scope`, icon and shortcut URLs in `public/manifest.json` to `/car-studio/` (and the equivalent paths in `index.html`) before building.

### Any static host or your own server

Upload the contents of `dist/` to any HTTPS static host (Cloudflare Pages, Firebase Hosting, S3 + CloudFront, nginx, …). Serve `index.html` for unknown paths if you add deep links; hash routes need no special handling. In this Freecode workspace, the **Publish** button deploys the Worker defined by `wrangler.jsonc`, which serves `dist/`.

---

## Project structure

```text
car-studio/
├── index.html                      # HTML entry: meta, manifest, icons, splash links
├── package.json                    # React, Vite, Leaflet, lucide-react, fonts
├── vite.config.js                  # Vite + optional BASE_PATH for subpath builds
├── wrangler.jsonc                  # Freecode/Cloudflare Worker asset config
├── public/
│   ├── manifest.json               # PWA manifest (standalone, icons, shortcuts)
│   ├── service-worker.js           # Caching, offline fallback, runtime caches
│   ├── offline.html                # Offline fallback page
│   └── icons/                      # SVG + PNG icons and iPhone splash screens
├── scripts/
│   └── generate-pwa-assets.mjs     # Regenerates PNG icons and splash images
└── src/
    ├── main.jsx                    # Mounts React, imports fonts/CSS, registers PWA
    ├── App.jsx                     # Shell, hash routing, theme application
    ├── App.css                     # Design tokens, shell, dashboard, shared controls
    ├── navigation.js               # Module metadata for header/sidebar/bottom nav
    ├── components/
    │   ├── Header.jsx  Sidebar.jsx  BottomNavigation.jsx  LogoMark.jsx
    │   ├── MediaCard.jsx           # Shared YouTube card
    │   └── YouTubePlayer.jsx  YouTubeWatch.jsx
    ├── hooks/
    │   ├── useHashRoute.js  useSettings.js  useOnlineStatus.js
    │   ├── usePersistentState.js  useWeather.js  useClock.js  useBattery.js
    ├── pages/
    │   ├── Dashboard.jsx
    │   ├── YouTube.jsx  YouTube.css
    │   ├── Browser.jsx  Browser.css
    │   ├── Maps.jsx     Maps.css
    │   ├── Music.jsx    Music.css
    │   └── Settings.jsx Settings.css
    ├── services/
    │   ├── youtubeService.js       # Starter catalogue + YouTube Data API v3
    │   ├── mapsService.js          # Nominatim, OSRM, hand-off links, geolocation
    │   ├── weatherService.js       # Open-Meteo + cache + sample fallback
    │   ├── storageService.js       # Namespaced localStorage, settings, privacy
    │   └── pwaService.js           # Install prompt, SW status/update, cache clearing
    ├── assets/                     # Reserved for bundled media
    └── utils/format.js             # Duration, distance, time and text helpers
```

Routes are hash-based: `#/dashboard` (default), `#/youtube`, `#/youtube/watch/<videoId>`, `#/browser`, `#/maps`, `#/music`, `#/settings`.

---

## Privacy and data stored on this device

Car Studio has no accounts, no telemetry and no server of its own. Settings, history and caches live in this browser's LocalStorage under the `carstudio.v1.*` namespace, so the app never touches data saved by other apps on the same origin.

| Key | Stores |
| --- | --- |
| `carstudio.v1.settings` | Theme, YouTube API key (if entered in-app), SafeSearch, history toggles |
| `carstudio.v1.yt.searchHistory`, `yt.recent`, `yt.favorites` | YouTube searches, recently watched videos, favourites |
| `carstudio.v1.yt.meta`, `cache.ytSearch`, `weather.cache` | Small metadata/response caches |
| `carstudio.v1.browser.history`, `browser.bookmarks`, `browser.session` | Browser history, bookmarks and the open page stack |
| `carstudio.v1.music.recent`, `music.volume` | Recently played tracks and volume |
| `carstudio.v1.location` | Last weather coordinates, if you allowed location |

You can switch off search, watch and browser history recording in **Settings → Privacy**, and clear individual lists, favourites, cached responses or everything at once in **Settings → Data & storage**. Imported local audio files are only kept for the current session (the browser's object URLs are released on reload); nothing is uploaded. Clearing site data in the browser also removes everything.

Third-party requests (YouTube, Google APIs, OpenStreetMap, OSRM, Open-Meteo, SoundHelix, Apple/Google Maps when opened) are subject to those providers' own privacy policies.

---

## Known limitations and responsible use

- **Not CarPlay, not a native app.** Car Studio cannot project onto a car's built-in infotainment screen by itself, and there is no IPA. Use it on the phone itself (mounted) or in a browser.
- **Drive safely.** Set the destination, playlist and video before pulling away. Follow the laws in your country about using screens while driving; the driver should never interact with video or searches on the move.
- **YouTube:** playback uses the official IFrame Player. Some videos disallow embedding and will show an error instead of playing. Live search needs your API key and is subject to Google's quota. No content is scraped or downloaded.
- **Browser:** many major sites (Google, YouTube, social networks, banks…) refuse to be displayed inside another page. Car Studio detects common cases and offers a safe external-tab card; sites that silently block embedding trigger a "taking a while" notice after a few seconds. Cross-origin pages cannot expose their real load progress, so the progress bar is an approximation.
- **Maps:** map tiles, search and routing rely on public OpenStreetMap/Nominatim/OSRM services with no uptime guarantee. Routes cover driving only, exclude live traffic and are not a substitute for a navigation app — use the Apple Maps or Google Maps buttons for live turn-by-turn guidance. Location requires HTTPS and your permission.
- **Weather and battery:** weather falls back to a clearly labelled **Sample** reading when offline. Battery level uses the Battery Status API, which Safari on iPhone does not currently expose, so the dashboard shows "Battery n/a" there.
- **Music:** the built-in playlist streams SoundHelix sample tracks; availability depends on that external site. Background and lock-screen playback uses the Media Session API and the browser's own audio policies, which vary by platform. Imported files must be in a format your browser can decode, and large imports count against session memory.
- **PWA install:** requires HTTPS (or localhost) and a supported browser. Installation UI differs by platform — Safari uses Share → Add to Home Screen and offers no automatic install prompt, which is why Settings shows those instructions instead.
- **Trademarks:** Apple, Apple Maps, CarPlay, Google, Google Maps and YouTube are trademarks of their respective owners. Car Studio is not affiliated with or endorsed by them, or by SoundHelix.

---

## License

MIT — see [LICENSE](LICENSE).
