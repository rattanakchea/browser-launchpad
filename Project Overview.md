## Project Overview

Browser Launchpad is a Chrome Manifest V3 extension that replaces the new tab page with a configurable dashboard of widgets, pages, themes, and layout settings.

**Tech stack:** React 18, TypeScript, Vite, Tailwind CSS, Chrome Storage API, and Playwright.

## Project Structure

- `src/main.tsx` — React entry point.
- `src/App.tsx` — Main dashboard state, page/widget CRUD, persistence, sync, drag-and-drop coordination.
- `src/components/` — Shared UI such as headers, settings, dialogs, and widget cards.
- `src/widgets/` — Widget implementations. Each widget owns its UI and local interaction logic.
- `src/services/` — Chrome storage, Google OAuth, Drive sync, Calendar, Tasks, caching, and tombstones.
- `src/utils/` — Themes, logging, security, weather, calendar, storage verification, and helpers.
- `src/types/index.ts` — Shared page, widget, configuration, event, and sync types.
- `src/background.ts` — Manifest V3 service worker for installed/update events and cross-context network requests.
- `public/manifest.json` — Extension permissions, OAuth scopes, service worker, and new-tab override.
- `e2e/` — Playwright extension tests, storage fixtures, network stubs, and error guards.
- `dist/` — Generated extension files loaded into Chrome.

## Architecture

**React page/widget model**

- `App` loads pages and settings from Chrome Storage.
- `Page` contains ordered widgets arranged into columns.
- `WidgetCard` dispatches widget types to implementations under `src/widgets/`.
- Widget configuration changes flow back through `onConfigChange` callbacks to `App` and Chrome Storage.
- `@dnd-kit` handles page and widget drag-and-drop.

**Persistence**

All persistent application data uses `chrome.storage.local`. The storage abstraction in `src/services/storage.ts` provides typed get/set/remove operations and verifies reads and writes.

For higher-frequency widget state, data can also use dedicated storage keys:

- `notes-notes-*`
- `todo-list-todo-widget-*`
- `pomodoro-history-*`

**External integrations**

- Google Drive synchronizes dashboard data and supports conflict resolution.
- Google Calendar and Tasks use Chrome identity and manifest OAuth scopes.
- OpenAI and weather requests use browser-facing API integrations.
- The service worker handles title and X Timeline requests that benefit from extension background context.

**Build outputs**

Vite builds two entry points: `newtab.html` and `src/background.ts`. Both are emitted into `dist/`.

## Developer Onboarding

1. Install Node.js 18+ and npm.
2. Run `npm install`.
3. Run `npm run dev` to watch-build the extension.
4. Open `chrome://extensions`, enable Developer mode, and click **Load unpacked**.
5. Select the `dist/` directory.
6. Reload the extension card after source changes. Do not remove and re-add it; that can erase Chrome Storage data.
7. Open a new Chrome tab to verify the dashboard.

## Daily Validation

```bash
npm run type
npm run lint
npm run build
npm run e2e
```

`npm run build` is required after changes because it refreshes `dist/` for Chrome testing.

For Playwright, install Chromium once:

```bash
npx playwright install chromium
```

For targeted E2E runs:

```bash
npx playwright test e2e/widgets.spec.ts -g "weather"
```

## Adding a Widget

Follow the repository convention:

1. Add the type and config interface in `src/types/index.ts`.
2. Add default config and title in `src/App.tsx`.
3. Create `src/widgets/<WidgetName>.tsx`.
4. Register the widget in `src/components/WidgetCard.tsx`.
5. Add it to `src/components/WidgetTypeSelector.tsx`.
6. Add Chrome Storage keys if the widget needs auxiliary persisted state.
7. Add Playwright coverage under `e2e/`.

## Important Repository Rules

- Do not use `localStorage`, `sessionStorage`, or IndexedDB.
- Always account for `chrome.runtime.lastError`.
- Use `logger` for storage and service errors.
- Use Tailwind utilities and existing semantic theme classes.
- Keep CSP allowed hosts synchronized between `public/manifest.json` and `newtab.html`.
- Keep widget configuration types aligned with `WidgetType` and `WidgetConfig`.
- Preserve optimistic UI updates and rollback when storage writes fail.

## Data Flow

**Startup path:** `newtab.html` loads `src/main.tsx`, which mounts `App`. App verifies Chrome Storage, reads pages and settings, then renders the dashboard. If local pages are missing, it tries Google Drive restore before creating a default page.

**User-change path:** Widget components emit callbacks to `App`; App updates React state immediately, then saves through `src/services/storage.ts`. If persistence fails, it rolls back the optimistic update. Chrome Storage change events also refresh the UI when another extension context changes data.

**Widget and integration data:** Most widget configuration lives in the `pages` storage record. Notes, to-do data, and Pomodoro history also use widget-specific storage keys. Widgets fetch external data through service modules; some results, such as weather and calendar data, use an in-memory cache rather than persistent storage. X Timeline and page-title requests use `chrome.runtime.sendMessage()` and are fetched by `src/background.ts`.

**Google Drive sync:** When enabled, local storage changes trigger a debounced upload. Startup can pull and merge Drive data; OAuth tokens come from Chrome Identity. The Drive sync service handles merging and conflict/deletion metadata.

## Questions

Q: Why this application cannot be run with simple http server?

It’s designed to be a Chrome New Tab extension, not a standalone web app:

In manifest.json, chrome_url_overrides.newtab tells Chrome to show newtab.html whenever you open a new tab. A regular live server can serve the page, but it can’t register that browser behavior.
The page uses extension-only APIs such as chrome.storage, chrome.identity, and chrome.cookies. Those provide settings storage, Google sign-in, and X account cookie access; a normal http://localhost page doesn’t have them.
background.js also runs as an extension service worker and handles requests from the page.
So a live server could host the visual UI, but extension-dependent features would fail unless adapted. To make it work as a standalone web app, those features would need web-compatible replacements—especially authentication, storage, and cookie access.
