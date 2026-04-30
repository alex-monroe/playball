# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm install` — install deps
- `npm start` — Babel `src/` → `dist/` in watch mode (run alongside `./bin/playball.js` to test)
- `npm run build` — lint + clean + Babel compile (`dist/`)
- `npm run compile` — one-off Babel build without lint/clean
- `npm run lint` — ESLint over `src/**/*.{js,jsx}` (2-space indent, single quotes, semis, unix line endings)
- `./bin/playball.js` — runs the published entrypoint, which imports the compiled `dist/cli.js`. Anything you change in `src/` requires a rebuild before it shows up here.
- `./bin/playball.js --replay <gameId>` and `--date YYYY-MM-DD` — useful when iterating on Game/Schedule views without waiting for live data
- `./bin/playball.js config [key] [value] [--unset]` — read/write user config (persisted by `conf` under the `playball` project name)
- `npm test` — placeholder, no tests exist

There is no test runner wired up. Don't claim test coverage you didn't add.

## Architecture

Playball is a terminal UI built with **react-blessed** (React renderer over the `blessed` TUI library) plus **Redux Toolkit**. The entire app is one process that polls the public MLB Stats API.

### Entry flow
`bin/playball.js` → compiled `dist/cli.js` (Commander) → `main.js` mounts `<App>` into the singleton blessed `screen()` with the Redux `<Provider>`. `react-blessed` is imported dynamically because its top-level import has side effects that prevent non-UI subcommands (like `playball config`) from exiting cleanly.

### Views
`App.jsx` is a three-way switch between `SCHEDULE`, `STANDINGS`, `GAME` driven by local state. The `c` and `s` keys (registered through `useKey`) swap views; selecting a game from `GameList` dispatches `setLiveGame(gamePk)` and switches to `GAME`.

### State (`src/store/index.js`)
Four slices, all in `src/features/`:
- **`schedule`** — current `scheduleDate` plus the day's schedule payload. `nextDay`/`prevDay`/`setDate` reducers; `fetchSchedule` thunk hits `/api/v1/schedule`.
- **`games`** — keyed by `gamePk`. `fetchGame` polls `/api/v1.1/game/:id/feed/live`; subsequent calls request a `diffPatch` between the last `metaData.timeStamp` and now (minus `live-delay` seconds), then apply the JSON-patch with `json-patch`. If a patch fails, `fullUpdateRequired` is set so the next poll re-fetches the full feed. `Game.jsx` self-schedules the next poll using the server-provided `metaData.wait` (default 10s).
- **`standings`** — fetched on demand for the standings view.
- **`keys`** — bookkeeping for the bottom `HelpBar`. The `addKeyListener`/`removeKeyListener` reducers also call `screen().key(...)` / `screen().unkey(...)` as a side effect inside `prepare`, so dispatching them is what actually wires blessed key bindings. The `useKey` hook is the React-side facade.

### Replay mode
`setReplayGame` fetches metadata for an arbitrary historical game and seeds `state.games.delay` with `now - firstPitch`, after which the regular live-feed polling loop replays the game in real time using `endTimecode`.

### Sport selection (MLB vs WBC)
`utils.getSportId()` resolves the API `sportId` from the `PLAYBALL_SPORT` env var (takes precedence) or the `sport` config key, mapping `wbc` → `51`, anything else → `1`. Schedule and standings fetches must go through this; don't hardcode sport IDs.

### Config (`src/config.js`)
Wraps `conf` with a JSON schema. `get`/`set`/`getAll` serialize arrays as comma-joined strings and parse booleans/numbers from CLI string input — keep that round-trip in mind when adding new config keys.

### Module system & build
`"type": "module"` ESM throughout. Babel compiles JSX/ESM to `dist/` for Node ≥14 (see the `babel` block in `package.json`). A `module-resolver` alias rewrites `react-redux` to `react-redux/lib/alternate-renderers.js` because the default react-redux entry assumes react-dom — this is required for react-blessed and must stay. Some imports use `.js` extensions even for `.jsx` files (e.g. `import App from './components/App.js'`); that's the Babel-rewritten path and is intentional.

### Logging
`logger.js` writes to `src/playball.log` (winston). Use it instead of `console.*` — stdout is owned by blessed and printing to it corrupts the UI. ESLint warns on `console`.
