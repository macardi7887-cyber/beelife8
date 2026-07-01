# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this is

**BeeLife8** (`BeeLife8 — дневник здоровья`) is a mobile-first health-diary
**Progressive Web App (PWA)**. The UI language is **Russian**. It lets a user:

- **Count calories from a photo** — online via the OpenAI vision API, or offline
  via a built-in Russian food database matched against a text description.
- **Track herbs/supplements** ("Травы") — a per-day plan parsed from free text
  into a checklist table.
- **Get reminders** ("Пуш") — daily local reminders that fire while the app is
  open, plus optional browser push notifications.
- **See a daily report** ("Отчёт") and **history by day** ("История").

It works **fully offline** (except the online AI calorie mode) and is installable
as a standalone app.

## Tech stack & architecture

This is a **zero-build, zero-dependency, static site**. There is no framework, no
bundler, no package manager, no test runner, and no backend. Everything ships as
plain files served statically.

The entire application lives in **one file**:

| File | Role |
| --- | --- |
| `index.html` | The whole app — HTML, all CSS (`<style>`), and all JS (`<script>`). ~256 lines. |
| `sw.js` | Service worker: offline caching (cache name `beelife8-v6`). |
| `manifest.json` | PWA manifest (name, icons, theme, `standalone` display). |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | App icons. |

Key architectural facts:

- **Vanilla JS in strict mode** (`"use strict";`), ES5-style throughout: `var`,
  `function` expressions, no arrow functions, no classes, no modules.
- **String-templated rendering**: the UI is (re)built by assigning HTML strings
  to `$('#view').innerHTML`. There is no virtual DOM. Event handlers are wired
  via inline `onclick="..."` attributes referencing global functions.
- **Single global state object** `DB`, persisted to `localStorage` under the key
  `beelife8_v1` via `save()` / `load()`. `def()` returns the default shape.
- **Tab-based SPA**: a global `tab` variable + `render()` dispatcher swaps between
  views (`home`, `cam`, `chat`, `rep`, `push`, `hist`). `go(t)` changes tab.

## The `DB` state model

Defined in `def()` (index.html). Shape:

```js
{
  onboarded: bool,        // has the intro screen been dismissed
  meals: [ {id, time, photo(dataURL), desc, name, cal, p, f, c} ],  // today's meals
  history: [ {date, time, ts, kind, name, info, cal, icon, ref} ],  // capped at 600 events
  herbs: [ {id, name, time, status:'' | 'done' | 'rejected', doneAt} ],  // today's herb/supplement checklist
  plan: string,           // free-text herb plan (source for parsePlan)
  reminders: [ {id, ic, name, time, on, fired} ],
  water: number,          // ml consumed today
  goal: number,           // daily kcal goal (default 2000)
  mode: 'demo' | 'ai',    // calorie recognition mode
  key: string,            // user's OpenAI API key (stored locally only)
  day: 'YYYY-M-D'         // the day this DB snapshot belongs to
}
```

**Daily reset**: on load, if `DB.day !== today()`, the app clears `meals`, resets
`herbs` statuses, zeroes `water`, and clears reminder `fired` flags. `history` is
preserved (it's the long-term log).

**Migrations / guards** run at load time (near the top of the `<script>`): they
repair a missing/legacy `herbs` array and ensure `history` is an array. When you
add a new persisted field, add a matching guard so existing users' stored `DB`
doesn't break.

## Calorie recognition (the core feature)

Two modes, selected in Settings (`DB.mode`):

- **Offline (`demo`)** — `demoAnalyze(desc)` splits the description on separators,
  matches keywords against the `FOODS` table (each entry has keywords `k`, name
  `n`, per-100g `cal/p/f/c`, and a default portion `std`), and uses
  `detectGrams()` to parse weights/volumes/counts from the text.
- **Online (`ai`)** — `aiAnalyze(img, desc)` POSTs the photo (base64 data URL) to
  `https://api.openai.com/v1/chat/completions` using model `gpt-4o-mini`
  (`AI_MODEL`), requesting strict JSON `{items:[{name,grams,cal,p,f,c}]}`.

`analyze()` orchestrates: it uses AI only when `mode==='ai' && online && key && photo`,
otherwise falls back to the offline path. The OpenAI key lives in `DB.key` and is
**never** sent anywhere except OpenAI directly from the browser.

## Service worker & caching

`sw.js` uses cache name **`beelife8-v6`** with two strategies:

- **HTML (navigations)**: network-first, falling back to cache (so users always
  get the freshest `index.html` when online).
- **Assets** (icons/manifest): cache-first with background revalidation.
- **OpenAI requests are never intercepted** (`req.url.includes('openai.com')`).

**IMPORTANT — bump the cache version when you change cached assets.** If you edit
`index.html`, `sw.js`, `manifest.json`, or icons, increment the cache name (e.g.
`beelife8-v6` → `beelife8-v7`) so the `activate` handler purges old caches and
clients pick up the change. Forgetting this leaves users on a stale cached app.

## Conventions to follow

- **Keep it single-file and dependency-free.** Do not introduce npm, a bundler, a
  framework, or external runtime libraries unless explicitly asked. New UI/logic
  goes into `index.html`.
- **Match the existing style**: ES5 (`var`, `function`), `"use strict"`, terse
  one-liner functions, the `$` = `querySelector` helper, string-template rendering
  into `innerHTML`, and inline `onclick` handlers calling global functions.
- **Escape user/AI text** with `esc()` before injecting it into `innerHTML`
  (it handles `< > &`). All rendered dynamic strings already do this — keep it up
  to avoid HTML injection.
- **Persist through `DB` + `save()`.** After mutating `DB`, call `save()` and then
  re-render the affected view (`renderHome()`, `renderChat()`, `render()`, etc.).
- **UI copy is Russian.** Keep new user-facing text in Russian and consistent with
  the emoji-forward tone (🐝 honey/bee theme).
- **Styling**: use the CSS custom properties in `:root` (`--bg`, `--card`,
  `--gold`, `--honey`, `--green`, etc.) rather than hard-coded colors. Layout is
  capped at `max-width:520px` (phone-shaped) and respects `env(safe-area-inset-*)`.
- **Time/date helpers**: `today()` → `YYYY-M-D`, `nowTime()` → `HH:MM`. Reuse them.

## Running & testing locally

There is no build step and no automated tests. To run, serve the folder over HTTP
(a service worker and camera/notifications require a secure context —
`http://localhost` counts as secure):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Manual verification checklist after changes:

- App loads; onboarding shows on first visit, then the Home ring renders.
- Tab bar navigates between Главная / Травы / 📷 / Отчёт / Пуш; ⚙️ opens settings.
- Offline calorie mode: type a description (e.g. `рис с курицей 300 г`) → Посчитать.
- If you touched `sw.js`/assets, confirm the cache version was bumped and a hard
  reload picks up changes (DevTools → Application → Service Workers).
- Camera / notifications need permissions; they degrade gracefully when denied.

Note: opening `index.html` via `file://` breaks the service worker and some APIs —
always use an HTTP server.

## Git workflow

- Active development branch for AI-assisted work: **`claude/claude-md-docs-y5krom`**
  (see task instructions). Develop, commit, and push there; do not push to `main`
  without explicit permission.
- Push with `git push -u origin <branch-name>`.
- Do **not** open a pull request unless explicitly asked.
- Commit history so far is minimal ("Add files via upload") — write clear,
  descriptive commit messages for future changes.
