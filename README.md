<div align="center">

<img src="server/src/Artha.Api/ClientApp/public/icon.png" alt="Artha logo" width="96" height="96" />

# Artha

### Your money, your data.

A private, serverless personal‑finance app for **Android, iOS, desktop and web**.<br/>
Every expense, account, loan and investment lives in **your own Google Drive** — not on someone else's server.

*Artha (अर्थ) — Sanskrit for “wealth” and “purpose.”*

[![CI](https://github.com/aravindnallasivam-web/Artha/actions/workflows/ci.yml/badge.svg)](https://github.com/aravindnallasivam-web/Artha/actions/workflows/ci.yml)
[![Android](https://github.com/aravindnallasivam-web/Artha/actions/workflows/android.yml/badge.svg)](https://github.com/aravindnallasivam-web/Artha/actions/workflows/android.yml)
[![Desktop](https://github.com/aravindnallasivam-web/Artha/actions/workflows/desktop.yml/badge.svg)](https://github.com/aravindnallasivam-web/Artha/actions/workflows/desktop.yml)
[![Docker](https://github.com/aravindnallasivam-web/Artha/actions/workflows/docker.yml/badge.svg)](https://github.com/aravindnallasivam-web/Artha/actions/workflows/docker.yml)

![Angular 21](https://img.shields.io/badge/Angular-21-dd0031?logo=angular&logoColor=white)
![Ionic](https://img.shields.io/badge/Ionic-8-3880ff?logo=ionic&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-8-119eff?logo=capacitor&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-desktop-47848f?logo=electron&logoColor=white)
![Google Drive](https://img.shields.io/badge/Storage-Google%20Drive-4285f4?logo=googledrive&logoColor=white)

[Features](#-features) · [Screenshots](#-screenshots) · [How it works](#-how-it-works) · [Getting started](#-getting-started) · [Privacy](#-privacy--security) · [Roadmap](#-roadmap)

<br/>

<img src="docs/screenshots/banner.png" alt="Artha dashboard, reports and expenses screens" width="100%" />

</div>

---

## ✨ Why Artha

Most finance apps ask you to hand your whole transaction history to their servers. **Artha has no servers.** You sign in with Google, and the app reads and writes plain JSON files in a private folder of **your own Google Drive** (`drive.appdata`), directly from your device.

| | |
|---|---|
| 🔒 **Private by design** | Your data never leaves your Google account. No backend, no analytics pipeline, no data resale. The app can only see the hidden folder it created — not your other Drive files. |
| 📲 **Captures spending for you** | On Android, bank and UPI SMS are read **on the phone** and turned into expenses. It learns your merchants and accounts as you go. |
| ⚡ **Offline‑first** | A local cache shows everything instantly and syncs to Drive in the background, merging changes from your other devices. |
| 💸 **Free to run** | With no servers, there is nothing to pay for or maintain. Self‑host the web build as one small nginx container. |

---

## 🚀 Features

### 💰 Money tracking
- **Expenses & income** — log money out and money in with a note, description, tags and an “exclude from totals” switch for refunds and transfers.
- **Accounts** — bank, cash, wallet and **credit cards** (limit, statement day, due day, amount owed this cycle), each with its own currency.
- **Categories with subcategories** — one level deep (e.g. *Food → Groceries*). A searchable picker lets you create a category without leaving the expense screen.
- **Tags** — free labels like `goa-trip` or `family`, with totals per tag.
- **Events** — trips, weddings, festivals: expenses inside the event's dates join it automatically, with its own **budget, total and per‑person split**.

### 📅 Planning & debt
- **Planned / recurring expenses** — monthly, yearly or “every N months” bills, with planned vs actual.
- **Bills** — credit‑card statements and “due on” messages found in SMS, with reminders before the due date.
- **Loans & EMIs** — full amortization (principal, rate, tenure, prepayments) for an accurate outstanding balance; EMI payments can post to your expenses.

### 📈 Insight
- **Dashboard** — this month's spend, change vs last month, where it went, investments summary and recent activity.
- **Reports** — day, month and year views with a category breakdown, daily spending chart and a “what changed” summary. Subcategories roll up into their parent, and every category drills down.
- **Investments** — import stock and mutual‑fund holdings from your broker's statement (Zerodha, Groww and others), with live prices / NAVs and profit & loss per platform.

### 📲 Automatic SMS capture (Android)
- Detects bank and UPI transaction SMS **on the device** and proposes an expense. Raw messages never leave the phone.
- **One‑tap “Add”** from the notification once the merchant and account are learned.
- **Foreign‑currency aware** — reads card spends abroad (e.g. `USD 23.60`), never mistakes the “Avl Limit / Bal” figure for the amount, and offers an exchange‑rate conversion.
- **Learns** which merchant goes with which category and which sender is which account, so later messages fill themselves in.
- **Pending queue & bulk review**, a “Train SMS” wizard, ignored senders and **SMS balance sync** for major Indian banks.
- **Optional AI assist** — bring your own key (Anthropic, or any OpenAI‑compatible endpoint such as OpenRouter or a local Ollama) to suggest categories for messages the rules can't match.

### 🛡️ Security & extras
- **Card vault** — keep card details encrypted on your device before they reach Drive (PBKDF2‑SHA256 600k → AES‑256‑GCM).
- **App lock** — fingerprint / face / device PIN on launch and when returning to the app (Android & iOS).
- **UPI pay** — scan a UPI QR, pay with your UPI app and log the expense in one step.
- **Voice input** — dictate amounts and notes with the phone's own speech recognizer.
- **Themes** — Light, Dark or follow the system.

---

## 📸 Screenshots

<sub>Screens below use made‑up demo data.</sub>

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/dashboard.png" alt="Dashboard" width="220" /><br/><sub><b>Dashboard</b></sub></td>
    <td align="center"><img src="docs/screenshots/expenses.png" alt="Expenses" width="220" /><br/><sub><b>Expenses</b></sub></td>
    <td align="center"><img src="docs/screenshots/add-expense.png" alt="Add expense" width="220" /><br/><sub><b>Add expense</b></sub></td>
    <td align="center"><img src="docs/screenshots/reports.png" alt="Reports" width="220" /><br/><sub><b>Reports</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/accounts.png" alt="Accounts" width="220" /><br/><sub><b>Accounts & credit cards</b></sub></td>
    <td align="center"><img src="docs/screenshots/categories.png" alt="Categories" width="220" /><br/><sub><b>Categories & subcategories</b></sub></td>
    <td align="center"><img src="docs/screenshots/events.png" alt="Events" width="220" /><br/><sub><b>Events</b></sub></td>
    <td align="center"><img src="docs/screenshots/planned.png" alt="Planned expenses" width="220" /><br/><sub><b>Planned expenses</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/loans.png" alt="Loans" width="220" /><br/><sub><b>Loans & EMIs</b></sub></td>
    <td align="center"><img src="docs/screenshots/investments.png" alt="Investments" width="220" /><br/><sub><b>Investments</b></sub></td>
    <td align="center"><img src="docs/screenshots/dark-dashboard.png" alt="Dashboard in dark mode" width="220" /><br/><sub><b>Dark mode</b></sub></td>
    <td align="center"><img src="docs/screenshots/dark-reports.png" alt="Reports in dark mode" width="220" /><br/><sub><b>Reports (dark)</b></sub></td>
  </tr>
</table>

---

## 📱 Platforms

| Platform | Status | Notes |
|---|---|---|
| **Android** | ✅ Full | Everything, including SMS capture, bills, balance sync, app lock and voice input. |
| **iOS** | ✅ App | Everything except SMS features (Apple doesn't allow reading SMS). |
| **Desktop** — Windows / macOS / Linux | ✅ Electron | Installers built by CI. SMS and SIM features are hidden. |
| **Web** | ✅ Docker | Self‑hosted static build behind nginx. SMS, lock‑screen alerts and AI assist are hidden. |

---

## 🧠 How it works

```mermaid
flowchart LR
    subgraph Device["📱 Your device"]
        UI["Artha app<br/>(Angular + Ionic)"]
        Cache["Local cache"]
        SMS["SMS parser<br/>(Android, on-device)"]
        SMS --> UI
        UI <--> Cache
    end
    Google["Google Sign-In<br/>(OAuth 2.0 + PKCE)"]
    Drive[("Your Google Drive<br/>appDataFolder<br/>plain JSON")]
    UI -- "sign in" --> Google
    Cache <-- "Drive REST API<br/>background sync + 3-way merge" --> Drive
```

There is no Artha backend. What used to be server‑side logic now runs on the device:

| File (`src/app/core/drive`) | Role |
|---|---|
| `drive-rest.client.ts` | Drive v3 REST over `appDataFolder` (via CapacitorHttp, so no CORS on device) |
| `app-data.repository.ts` | Typed read/write with `headRevisionId` optimistic concurrency and a schema guard |
| `drive-cache.service.ts` | Local‑first cache with background sync and 3‑way merge |
| `drive-schema.ts` | File names, document shapes and monthly‑shard helpers |
| `drive-bootstrap.service.ts` | First‑run seeding of accounts, categories, settings and the manifest |
| `google-token.store.ts` | Durable token storage with silent refresh |

Each feature has a `*.drive.ts` service holding its business logic; the `*.api.ts` files are thin pass‑throughs, so feature stores don't know how data is stored.

<details>
<summary><b>Drive file layout</b> (per user, in the hidden <code>appDataFolder</code>)</summary>

```
manifest.json                  index of expense shards
settings.json                  currency, locale, first-run flag
categories.json                categories (parentId for subcategories)
accounts.json                  bank, cash, wallet and credit-card accounts
planned-expenses.json          recurring / budget items
loans.json                     loans + payment history
events.json                    trips, celebrations and their budgets
investments.json               imported stock & mutual-fund holdings
card-vault.json                encrypted card vault (ciphertext only)
expenses-YYYY-MM.json          one shard per month
```
</details>

<details>
<summary><b>Sign‑in flow</b></summary>

1. The app creates a PKCE `code_verifier` / `code_challenge` and opens Google's sign‑in page with the scopes `openid email profile drive.appdata`.
2. Google sends you back through the platform's redirect — a custom URL scheme on Android / iOS, `http://localhost:8717/auth/callback` on desktop, `/auth/callback` on the web.
3. The app exchanges the code for tokens. Mobile apps use an installed‑app OAuth client, so **no client secret** is involved. The self‑hosted web build uses Google's *Web* client, whose secret is added on the server by nginx (`nginx/oauth.js`) and never reaches the browser.
4. The session is long‑lived and the access token refreshes silently. Every Drive call carries `Authorization: Bearer …`.
</details>

---

## 🛠️ Tech stack

| Layer | Tech |
|---|---|
| App | **Angular 21** (standalone components, signals, zoneless) + **Ionic 8** |
| Mobile | **Capacitor 8** (Android / iOS) |
| Desktop | **Electron** + electron‑builder |
| Web hosting | **nginx** in Docker (multi‑arch image on GHCR) |
| Auth | **Google Sign‑In** — OAuth 2.0 / OIDC with **PKCE** |
| Storage | **Your Google Drive** (`drive.appdata`) — plain JSON |
| Crypto | Web Crypto — PBKDF2‑SHA256 + AES‑256‑GCM for the card vault |
| Tests | Vitest |

---

## 🏁 Getting started

**Prerequisites:** Node.js 22 and npm 10.

```bash
git clone https://github.com/aravindnallasivam-web/Artha.git
cd Artha/server/src/Artha.Api/ClientApp
npm ci
npm start            # dev server at http://localhost:4200
```

> Sign‑in uses a platform redirect, so test the full sign‑in on a device / emulator, the desktop build or the Docker web build — not the bare dev server.

### 🤖 Android

```bash
npm run cap:sync            # build for mobile + sync native projects
npm run cap:open:android    # open in Android Studio, then run on a device / emulator
```

Every push also builds a debug APK in the **Android** GitHub Action.

### 🖥️ Desktop (Electron)

```bash
npm run electron:install    # once
npm run electron:start      # build + launch the desktop app
npm run electron:dist       # build installers (.dmg / .exe / .AppImage) for this OS
```

See [`electron/README.md`](server/src/Artha.Api/ClientApp/electron/README.md) for desktop sign‑in setup.

### 🐳 Web app in Docker

The web build is just static files (your data lives in Google Drive), so one nginx container is the whole deployment.

**Prebuilt image** — every push publishes a multi‑arch image (Intel + Apple Silicon):

```bash
docker run -d --name artha-web -p 8080:80 --restart unless-stopped \
  -e GOOGLE_CLIENT_SECRET='<web client secret>' \
  ghcr.io/aravindnallasivam-web/artha-web:latest
open http://localhost:8080
```

**Or build from a clone:**

```bash
# from the repository root, with GOOGLE_CLIENT_SECRET=... in a .env file
docker compose up -d --build
open http://localhost:8080
```

<details>
<summary>More Docker details</summary>

`GOOGLE_CLIENT_SECRET` is the secret of the **Web application** OAuth client whose ID is in `src/environments/environment.ts`. Google requires it for web sign‑in, so the container's nginx adds it to token requests (`/oauth/token`, see `nginx/oauth.js`); it never reaches the browser or the image. `.env` is already git‑ignored.

In that Web OAuth client, add:
- **Authorised JavaScript origins:** `http://localhost:8080`
- **Authorised redirect URIs:** `http://localhost:8080/auth/callback`

```bash
git pull && docker compose up -d --build   # update
docker compose logs -f                     # nginx logs
docker compose down                        # stop
```

To use another port, change `8080` in `docker-compose.yml` and in both Google entries. Google only accepts plain `http://` redirects for `localhost`, so opening the container from another device needs HTTPS (e.g. a reverse proxy with a certificate) and that address added to the client.
</details>

### ✅ Tests

```bash
npm test             # vitest
```

---

## ☁️ Google Cloud setup

1. Create a Google Cloud project and enable the **Google Drive API**.
2. Create the OAuth clients you need:
   - **Android** — client type *Android* (package `com.artha.app` + your signing SHA‑1). Put the client ID in `environment.mobile.ts`.
   - **Desktop & web** — a *Web application* client. Add `http://localhost:8717` (origin) and `http://localhost:8717/auth/callback` (redirect) for the desktop app, plus the Docker entries above for the web build.
3. Configure the OAuth consent screen with the `drive.appdata` scope.

> A *Web* client needs a secret, which can't be shipped inside a public mobile app — that's why mobile uses an installed‑app client with PKCE.

---

## 🔐 Privacy & security

- Data is stored **only** in your Google Drive's app‑private folder. The `drive.appdata` scope cannot see your other files, and Artha never sends your data anywhere else.
- SMS parsing is **100% on‑device**; message contents are never uploaded. (AI assist is off by default and only sends a message to the provider *you* configure.)
- The card vault is encrypted on the device; Drive only ever holds ciphertext.
- Tokens live in secure device storage and refresh silently. Signing out clears the local cache and tokens — revoke access fully from your Google Account settings.

---

## 🗂️ Repository layout

```
server/src/Artha.Api/ClientApp     the app (path kept for Capacitor / CI stability)
├── capacitor.config.ts            appId = com.artha.app
├── android/  ios/                 native projects
├── electron/                      desktop shell
├── nginx/                         web hosting config + token proxy
└── src/app
    ├── core/                      auth, drive layer, security, native bridges, models
    └── features/                  dashboard, expenses, reports, accounts, categories,
                                   loans, planned, events, tags, investments, bills,
                                   pay, vault, sms, settings
.github/workflows                  ci · android · desktop · docker
.claude/skills/statement-to-excel  helper skill: bank statement PDF → Excel
docs/screenshots                   images used in this README
```

---

## ⚙️ CI / CD

| Workflow | What it does |
|---|---|
| **CI** | Type‑checks and builds the app on every push / PR. |
| **Android** | Builds a downloadable debug APK. |
| **Desktop** | On demand or on a `v*` tag, builds macOS / Windows / Linux installers; tags also publish a GitHub Release. |
| **Docker** | Publishes the multi‑arch web image to `ghcr.io/aravindnallasivam-web/artha-web`. |

---

## 🧭 Roadmap

- [ ] Notification‑listener capture (a Play‑policy‑friendly alternative to `READ_SMS`)
- [ ] Email‑based transaction capture (cross‑platform, including iOS)
- [ ] Location‑assisted merchant suggestions for cash spends
- [ ] Shared / household ledger
- [ ] Account Aggregator (India) integration for structured bank data

---

## 📄 License

Proprietary — all rights reserved. © Artha.
