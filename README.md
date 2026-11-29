# MuscleIT

**A personal strength-training app that plans your week, tracks every set, and shows exactly which muscles you trained on an interactive 3D body.**

Live at **[train.muscleit.fit](https://train.muscleit.fit)** · Ships on Android through Google Play as a Trusted Web Activity · Built with Next.js, React 19, TypeScript, Supabase and Three.js

---

## Contents

- [What it does](#what-it-does)
- [Highlights for engineers](#highlights-for-engineers)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Key systems in depth](#key-systems-in-depth)
- [Data model](#data-model)
- [Testing and quality](#testing-and-quality)
- [Project structure](#project-structure)
- [Running locally](#running-locally)
- [Credits](#credits)

---

## What it does

| Area | What the user gets |
|---|---|
| **Personal plan** | A short, one-question-per-screen onboarding (goal, body details, level, gym or home, equipment, training days, rest days, pain or injury, reminder language) builds a full weekly plan in seconds. |
| **Schedule** | Each day is built from muscle groups (Chest, Back, Legs…, Cardio, Functional). Add, swap or remove workouts, tune sets and reps, swipe to remove with Undo. |
| **Check-in** | Log every set (weight, reps, time, distance or count), with last-time and all-time-best hints. A draft is kept on the phone, so nothing is lost if the app closes. |
| **3D muscle map** | A painted male or female body shows which muscles each workout trains (primary and secondary) and which muscles you trained this week. |
| **Workout library** | 3,195 gym and home workouts, each with primary and secondary muscle activation, in one consistent class per exercise. Users can add their own. |
| **Coach David** | A rule-based coach: 262 rules with 5 wordings each, nudges by time of day, compares answers with last time, celebrates records. No external AI calls. |
| **Motivation** | XP, levels, badges, daily quests and a weather-themed streak that survives a few missed days and resets after four. |
| **Reminders** | Push notifications up to 3 a day at each person's own times, in 6 languages, chosen from 30 situation-based messages. |
| **Membership** | 7-day free trial, then a Google Play subscription verified on the server. |

---

## Highlights for engineers

- **Interactive 3D anatomy in the browser.** Three.js with BVH-accelerated raycasting (`three-mesh-bvh`) for tapping muscles on a 250k-face mesh. Muscles are highlighted by recolouring the skin texture from a per-pixel **region ID map** (41 painted regions) instead of splitting the mesh. Lower-resolution maps are used on phones.
- **A deterministic plan engine** (`lib/plan-engine/`). It lays out the week, picks workouts by equipment tier and level, and avoids exercises for 13 pain areas while still giving those regions gentle work. It then fills gaps until all **37 muscle regions** reach an "effective" weekly score (1 point per primary set, 0.5 per secondary set). Pure functions, fully unit tested.
- **Web Push without a push SDK.** VAPID signing (ES256 JWT) and **RFC 8291 `aes128gcm` payload encryption** are implemented directly on Node's `crypto`. A unit test checks the output against the RFC's own example byte for byte.
- **Scheduling in the database.** `pg_cron` plus `pg_net` call the app every 15 minutes, using a token that is generated and kept inside the Supabase Vault and never leaves the database. That lets the app send reminders at each user's local time without a paid scheduler.
- **Per-user send times.** The morning reminder follows each person's usual first app open, and the workout reminder goes an hour before they usually train, both learned from the last 3 weeks. Every message line carries a time window, so "while most people hit snooze…" is never sent at 9 AM.
- **Server-verified Google Play Billing.** The Digital Goods API and Payment Request API run inside a TWA. Purchase tokens are verified and acknowledged with the Play Developer API (`subscriptionsv2`), a webhook handles renewals and refunds, and each token is bound to one account.
- **Data quality as code.** The workout library is rebuilt by Python scripts into versioned SQL migrations. Each migration has guards (checksums, duplicate checks, "every workout has a primary and a secondary muscle") that stop it rather than write bad data.
- **Offline-tolerant, native feel.** A service worker serves an offline page, immutable assets and 3D models are cache-first, and the app has back-gesture layers, haptics, pull-to-refresh, scroll restoration and safe-area insets.

---

## Tech stack

| Layer | Technology |
|---|---|
| Framework | **Next.js 16** (App Router, route handlers, middleware), **React 19**, **TypeScript** |
| Styling | **Tailwind CSS v4**, design tokens, shadcn/ui and Base UI primitives, light and dark themes |
| 3D | **Three.js**, **three-mesh-bvh**, glTF models compressed with meshopt |
| Data fetching | **SWR**, request de-duplication, optimistic saves |
| Backend | **Supabase**: Postgres, Auth (email and Google sign-in), Row Level Security, Vault, `pg_cron`, `pg_net`; 43 SQL migrations |
| Payments | **Google Play Billing** (Digital Goods API, Play Developer API, real-time developer notifications) |
| Notifications | **Web Push** (VAPID, RFC 8291), a service worker, Firebase Cloud Messaging as the delivery network |
| Hosting | **Vercel** (serverless functions, analytics) |
| Mobile | **Android Trusted Web Activity** published on Google Play |
| Tooling | Node's built-in test runner (`node --test`), Playwright for browser checks, Python for data pipelines |

---

## Architecture

```mermaid
flowchart LR
  subgraph Phone["Android phone (TWA) or browser"]
    UI["Next.js app<br/>React 19 + Three.js"]
    SW["Service worker<br/>offline + push"]
  end
  subgraph Vercel
    API["Route handlers<br/>/api/*"]
    MW["Middleware<br/>auth session"]
  end
  subgraph Supabase
    DB[("Postgres + RLS")]
    AUTH["Auth"]
    CRON["pg_cron + pg_net<br/>every 15 min"]
    VAULT["Vault<br/>cron token"]
  end
  PLAY["Google Play<br/>Billing API"]
  FCM["Push service<br/>(FCM)"]

  UI -- "Supabase JS (RLS)" --> DB
  UI --> AUTH
  UI --> API
  MW --> AUTH
  API -- "service role" --> DB
  API -- "verify / acknowledge" --> PLAY
  PLAY -- "webhook" --> API
  CRON -- "token from Vault" --> API
  VAULT --- CRON
  API -- "encrypted push" --> FCM --> SW
```

- **Reads and writes of a user's own data** go straight from the client to Postgres, protected by Row Level Security.
- **Anything privileged** goes through server route handlers using the service role: payments, push, admin metrics and account deletion.
- **Pure logic is kept separate from UI**: the plan engine, streaks, XP, coach rules, notifications and push copy. That makes it easy to unit test and to run on both the server and the client.

---

## Key systems in depth

### 1. Plan engine (`lib/plan-engine/`)
- **Week layout:** strength days are capped by level (3 for beginners, 5 otherwise). The user's rest days are kept exactly, or a balanced two-rest-day pattern is used when they're not sure. Legs never fall on back-to-back days.
- **Workout choice:** slot-based picks by class, equipment tier (gym, or home with household items) and level. Then `coverRegions` adds real library workouts until every muscle region is effective, within a per-class set cap.
- **Safety:** 13 pain areas, each with an *avoid* list and *gentle* alternatives (light, 2 sets).
- **Conditioning:** cardio sessions scale with the goal (2 for muscle building, up to 5 for weight loss). High-intensity work never lands on leg days.

### 2. 3D anatomy (`components/anatomy-viewer.tsx`, `lib/anatomy/`)
- Painted skin meshes for male and female bodies. A region ID texture maps every pixel to one of 41 muscle regions.
- Highlighting recolours the texture per region, so one draw call shows any mix of primary, secondary and "trained this week" muscles.
- BVH-accelerated raycasting for touch selection. Model download and parse are cached between screens. An anatomical Écorché model is the fallback if a painted model fails to load.

### 3. Reminders (`lib/push-*.ts`, `app/api/push/*`)
- **When:** up to 3 a day (morning, 1 PM only when the day is at risk, evening). Fewer for people who drift away: 1 a day after a week, then one every third day.
- **What:** 30 messages by situation, including today's workout, a streak at risk, a half-finished check-in, workout done, rest day, a comeback after days away, and catch-up. They're filled with the person's name, muscle groups, set counts and streak.
- **Languages:** English, Tamil, Malayalam, Telugu, Kannada and Hindi, all written as people speak in English letters, in the respectful form. The user picks the language in onboarding.
- **Delivery:** the message is encrypted into the push itself, so the phone shows it without a network round trip or a signed-in session. Each reminder is sent once per local day, and a failed send is retried within the hour.
- **Honest state:** the in-app switch re-checks the phone's real permission. If notifications are blocked on the phone, the server stops sending to it.

### 4. Payments (`lib/play-billing*.ts`, `app/api/subscription/*`)
Purchase in the TWA, then server verification and acknowledgement through the Play Developer API, then an entitlement row in Postgres. Real-time developer notifications keep renewals, cancellations, grace periods and refunds in sync. Access is checked on the server, never trusted from the client.

### 5. Coach David (`lib/coach/`)
A rules engine with *say*, *ask* and *answer* rules. Wordings come from a shuffle bag, so none repeats until all five have been used. There are daily caps (6 messages, 2 questions) and per-category limits, plus answer comparison over 4 months. Fill-ins with no value skip the rule instead of showing a blank.

### 6. Streaks and gamification (`lib/streak-logic.ts`, `lib/game-logic.ts`)
- **Streak:** counts training days with a finished check-in. Rest days never break it; 1–3 missed days carry it on, and 4 or more reset it.
- **XP and badges:** XP per set, levels, combos, daily quests and badges, all as pure, tested functions.

---

## Data model

The main tables, all protected by Row Level Security:

| Table | Purpose |
|---|---|
| `profiles` | Onboarding answers, units, rest days, pain areas, reminder language |
| `workouts` | 3,195-workout library (name, equipment, variation, class, gym or home) plus users' custom workouts |
| `exercise_muscle_targets` | Primary and secondary muscles per workout, with 3D mesh and region references |
| `plans`, `plan_days`, `plan_day_exercises`, `plan_assignments` | Versioned weekly plans with start dates and lifecycle |
| `check_ins`, `check_in_exercises`, `check_in_sets` | Every logged session, with snapshots so history survives plan edits |
| `entitlements` | Trial and subscription state, synced from Google Play |
| `push_subscriptions`, `push_progress`, `app_first_opens` | Push endpoints, per-slot delivery days, and learned rhythm |

Schema changes live in `supabase/migrations/` as plain, reviewable SQL.

---

## Testing and quality

- **500+ unit tests** with Node's built-in runner (`npm test`). They cover:
  - the plan engine (coverage of every region, pain safety, rest days, equipment);
  - streaks, XP and coach rules;
  - push timing across time zones (India, New York, Nepal's +05:45);
  - copy length and placeholders in every language;
  - VAPID signing and the RFC 8291 test vector;
  - trial logic;
  - a guard that the server-side push code never imports client-only modules.
- **Browser checks** with Playwright against a production build and a mock Supabase server: phone widths from 320 px to 430 px, light and dark themes, no sideways scrolling, no console errors.
- **Data guards** inside migrations, which stop on duplicates, missing muscle maps or checksum mismatches.
- **Accessibility:** 48 px tap targets, `role`/`aria` on custom controls (switches, radio groups, dialogs, progress bars), and reduced-motion support.

---

## Project structure

```
app/                 Next.js App Router: screens, route handlers (app/api/*), manifest
  (app)/             Signed-in screens: home, schedule, check-in, profile
  api/               push, subscription (Google Play), account, admin, feedback…
components/          UI: anatomy viewer, schedule, check-in, coach, onboarding, native shell parts
lib/                 Pure logic and data access
  plan-engine/       Weekly plan generator
  anatomy/           3D model loading, region maps, highlighting
  coach/             Coach David rules engine
  push-*.ts          Reminder timing, copy (6 languages), content
  vapid.ts           VAPID + RFC 8291 encryption
supabase/migrations/ 43 SQL migrations
scripts/             Python and Node data pipelines (library, muscle regions, images, VAPID keys)
tests/               Unit tests (node --test)
docs/                Design notes: plan engine, push, billing, streaks, coach, 3D models
public/              Service worker, icons, compressed 3D models, workout images
```

---

## Running locally

**Requirements:** Node.js 22+ and pnpm, plus a Supabase project.

```bash
pnpm install
```

Create `.env.local` with your own values. Never commit real keys.

```
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...
NEXT_PUBLIC_VAPID_PUBLIC_KEY=...      # generate with scripts/generate-vapid.mjs
VAPID_PRIVATE_KEY=...
```

Apply the SQL in `supabase/migrations/` to your Supabase project, then run:

```bash
pnpm dev
```

```bash
npm test
```

```bash
pnpm build
```

Google Play Billing only works inside the Android app. See `docs/google-play-billing.md` for setup. Push notifications are described in `docs/push-notifications.md`.

---

## Credits

- 3D body models: male and female meshes generated with Rodin (Hyper3D), with muscle regions painted by MuscleIT. The fallback anatomy models are adapted from BodyParts3D (DBCLS) and Z-Anatomy (CC BY-SA 4.0). Full details are in [ATTRIBUTION.md](ATTRIBUTION.md).
- Icons: [Lucide](https://lucide.dev).

Built by [Willsdavidj](https://github.com/Willsdavidj).
