# My Budget

A personal finance app for tracking spending, budgets and savings plans across rupee and dollar accounts. It runs on iPhone, Mac and the web from one codebase, works fully offline, and syncs between devices in real time.

**[Open the live app →](https://hamza-1224.github.io/my-budget/)** and tap **Try the demo** to explore it with sample data. No account needed; the demo's data stays in your browser and never touches the database.

<p>
  <img src="docs/screenshots/overview.png" width="200" alt="Overview: net worth, accounts and this week's spending against budget">
  <img src="docs/screenshots/insights.png" width="200" alt="Insights: spending pace chart and category limits">
  <img src="docs/screenshots/plan.png" width="200" alt="A savings plan with a weekly target">
  <img src="docs/screenshots/keypad.png" width="200" alt="Adding an expense with the calculator keypad">
</p>

## Features

- **Accounts in two currencies.** Cash, bank, savings and a USD account, with net worth in rupees. The exchange rate updates daily from European Central Bank reference rates, or you can set your own.
- **Weekly and monthly budgets.** Set a limit per category or overall. Enter a weekly limit and the monthly one fills in (rounded to tidy numbers), and the reverse, until you override either.
- **Spending pace, not just totals.** A day-by-day chart shows whether you're ahead of an even pace, and the app tells you how much you can spend per day for the rest of the week and stay on budget.
- **Savings plans.** Break a goal (a trip, a laptop) into items, add a buffer, and get a weekly amount to set aside to be ready by the date.
- **Calculator keypad for amounts.** Type `120 + 85` and it saves ₹205. Enter an amount in dollars on a rupee account and it converts.
- **Splits and IOUs.** Split a bill and mark who has paid you back, or record that a friend paid for you.
- **Balance adjustments.** Correct an account to its real balance and the difference is recorded as an entry, kept out of your budget.
- **Offline first.** Everything works without a connection; changes queue on the device and sync when you're back online.
- **iPhone and Mac apps** that update themselves from the website, with no reinstall for normal releases.
- Light and dark mode, sized for one-handed use on a phone.

## How it works

```mermaid
flowchart LR
  subgraph clients["One app, three ways to run it"]
    W["Web app<br/>GitHub Pages + service worker"]
    I["iPhone app<br/>Capacitor shell"]
    M["Mac app<br/>Tauri shell"]
  end
  DB[("Supabase<br/>Postgres + row-level security<br/>+ realtime")]
  FX["ECB daily rates<br/>frankfurter.dev"]
  W & I & M <-->|"sign-in, sync, live updates"| DB
  I & M -.->|"download newer app version"| W
  W & I & M -->|"exchange rate"| FX
```

- **One codebase.** The whole app is a single `index.html` (HTML, CSS and vanilla JavaScript, no framework or build step for the app itself). The iPhone and Mac apps are thin native shells that bundle a copy of it.
- **Data model.** Everything is stored in one Postgres table, `docs (user_id, coll, id, data jsonb)`, holding three kinds of record: settings, transactions and plans. Balances, budgets and charts are computed on the device from the transactions.
- **Sync layer.** A small store in the app writes optimistically to a local cache, queues changes in an outbox in `localStorage`, and flushes them to Supabase when online. Supabase Realtime pushes changes from other devices.
- **Updates.** `version.json` is compared with the running version; open copies show "Update ready". The native shells fetch the new `index.html` from the website and keep it for the next launch, falling back to their built-in copy if an update ever fails to start.
- **Weak connections.** The service worker is network-first with a 4-second fallback to the saved copy, so the app opens quickly on a poor signal and works offline.

## Privacy and security

- **Your data isn't in this repository.** It lives in Supabase, protected by row-level security: every row is tied to a user ID, and the policies in [`schema.sql`](schema.sql) only let a signed-in user read or change their own rows.
- **No secrets in the code.** `config.js` contains only the Supabase URL and the *publishable* key, which is designed to be public and can't read anything without a valid sign-in.
- **Sign-ups are disabled** on the database, so the app is single-user even though the code is public.
- **The demo is isolated.** It uses a separate in-browser store with generated sample data and makes no requests to the database.
- **No AI or analytics** in the app. The only outside service besides Supabase is the public exchange-rate API.

## Tech stack

| Part | Technology |
| --- | --- |
| App | HTML, CSS, vanilla JavaScript (single file), hand-drawn SVG charts |
| Data and auth | Supabase (Postgres, row-level security, Realtime, email/password auth) via supabase-js |
| Hosting | GitHub Pages, service worker for offline use |
| iPhone app | Capacitor 8 (Swift Package Manager), installed with AltStore |
| Mac app | Tauri 2 (Rust), universal binary for Apple Silicon and Intel |
| Builds | GitHub Actions on macOS runners produce the `.ipa` and `.dmg` |
| Exchange rates | European Central Bank reference rates via frankfurter.dev |

## Project layout

```
index.html              the app: markup, styles and script
sw.js                   offline support (service worker)
version.json            current version, used for update checks
config.js               Supabase URL and publishable key
schema.sql              database table, security policies and realtime setup
vendor/supabase.js      supabase-js (UMD build)
native/                 iPhone app (Capacitor) and the shared loader
desktop/                Mac app (Tauri)
.github/workflows/      builds for the iPhone and Mac apps
docs/screenshots/       images used in this README (demo data)
```

## Run your own copy

1. Fork this repository and enable GitHub Pages (Settings → Pages → deploy from `main`, root folder).
2. Create a free [Supabase](https://supabase.com) project, open the SQL Editor and run [`schema.sql`](schema.sql).
3. In Supabase, go to Authentication: create your user, then turn off "Allow new users to sign up".
4. Put your project URL and publishable key in `config.js`, commit, and open your Pages URL.

To release a change, bump the version in `version.json`, `APP_VERSION` in `index.html` and the cache name in `sw.js` together. The iPhone and Mac app files are built by GitHub Actions; see [`native/README.md`](native/README.md) and [`desktop/README.md`](desktop/README.md).

## More screenshots

<p>
  <img src="docs/screenshots/activity.png" width="200" alt="Activity: searchable list of entries with filters">
  <img src="docs/screenshots/budgets.png" width="200" alt="Budgets and plans">
  <img src="docs/screenshots/accounts.png" width="200" alt="Accounts and the daily exchange rate">
  <img src="docs/screenshots/overview-dark.png" width="200" alt="Overview in dark mode">
</p>

All screenshots use the demo's generated sample data.

## Author

Built by [@hamza-1224](https://github.com/hamza-1224).
