# DevMeter

A local, educational programming-language evaluation and comparison tool.
Pick a development situation, explore the language catalog, compare
languages criterion-by-criterion, and adjust the scoring weights to see how
rankings change — fully transparent and fully configurable, with no
accounts, no database, and no telemetry.

**Stack:** React + TypeScript (Vite) · C# / ASP.NET Core · Rust · JSON files
+ browser LocalStorage.

Every piece of this has been built and tested (see "What's been verified"
below) against modern toolchains — this build targets a normal modern
Windows/macOS/Linux machine, not the original Windows 7 constraint from
earlier project drafts.

## Prerequisites

- **Node.js** 20 LTS or newer (22 recommended) — https://nodejs.org
- **.NET SDK 8.0** — https://dotnet.microsoft.com/download/dotnet/8.0
- **Rust** (via rustup, stable channel) — https://rustup.rs

## 1. Build the Rust scoring engine

```
cd engine/devmeter-engine
cargo build --release
cargo test
```

This produces the binary the backend will invoke:
`engine/devmeter-engine/target/release/devmeter-engine` (on Windows:
`...\devmeter-engine.exe` — update `Engine:ExecutablePath` in
`backend/DevMeter.Api/appsettings.json` to add the `.exe` suffix if needed).

## 2. Run the C# backend

```
cd backend/DevMeter.Api
dotnet build
dotnet run
```

The API listens on **http://localhost:5199**. Check it's alive:

```
curl http://localhost:5199/api/health
```

### About the empty NuGet feed

`DevMeter.Api.csproj` deliberately has **zero external NuGet packages** —
everything is built from the ASP.NET Core shared framework that ships with
the SDK. This was a constraint of the sandbox this project was first built
in (no registry access), but it's also just... fine: the app doesn't need
anything beyond framework APIs. If you want Swagger/OpenAPI docs, add
`Swashbuckle.AspNetCore` back in — on a normal machine with internet access
that will restore normally.

## 3. Run the React frontend

```
cd frontend
npm install
npm run dev
```

Opens on **http://localhost:5173**. The frontend expects the backend at
`http://localhost:5199/api` — change this in `frontend/.env` if you run the
backend elsewhere.

## Running all three together

Open three terminals, one per step above (engine only needs building once,
not left running — the backend spawns it per request). In order: build the
engine, start the backend, start the frontend.

## Project structure

```
DevMeter/
├── frontend/           React + TypeScript (Vite)
├── backend/            C# ASP.NET Core API
├── engine/              Rust scoring/ranking/comparison engine
├── data/                languages.json, situations.json, scoring.json
├── tests/               DevMeter.Api.Tests (xunit — see note below)
├── docs/                ARCHITECTURE.md
└── README.md            this file
```

## What's been verified (and what hasn't)

Built and tested in the sandbox this was authored in:
- ✅ All 3 JSON data files parse and pass internal consistency checks
  (weight presets sum to 100, no duplicate ids, all situation→category
  references valid).
- ✅ Rust engine: `cargo build --release` succeeds, all 7 unit tests pass
  (including the important one: a language missing a criterion's score has
  that criterion excluded from its weighted average, not zeroed), and it
  was piped real catalog data end-to-end from the command line.
- ✅ C# backend: builds with 0 warnings/errors, and every endpoint was
  exercised live — health check, full catalog, GET `/api/score`, POST
  `/api/compare`, and the validation error paths (unknown language id →
  400, negative weight → 400) — including confirming it actually spawns
  the Rust binary as a child process and parses real JSON back from it.
- ✅ Frontend: `tsc --noEmit` passes with zero errors, `npm run build`
  produces a clean production bundle, and the built bundle was served and
  confirmed to load alongside a running backend.

Not independently verified in that sandbox (documented honestly, not
swept under the rug — see `docs/ARCHITECTURE.md` → "Known limitations"):
- The `tests/DevMeter.Api.Tests` xunit project (no NuGet access there).
- Full browser interaction testing (clicking through every page) — the
  code paths were reviewed carefully, but there's no substitute for
  actually clicking around once you have it running locally.

## Deploying to a domain later

This is a deliberately later step (per the project's original "don't build
the launcher/deployment before the app works" rule) — once you've used it
locally and are happy with it, the plan is: a small Linux VPS, the frontend
built (`npm run build`) and served by Nginx, the backend run as a
background service (e.g. `systemd`), the Rust binary alongside it, and a
free Let's Encrypt certificate for HTTPS. Ask whenever you're ready for
that and we'll go through it step by step.
