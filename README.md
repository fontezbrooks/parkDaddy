<h1 align="center">
  <img src="docs/banner.svg" alt="parkDaddy" width="560">
</h1>

<h4 align="center">Guest parking at Ponce Springs Lofts in Atlanta: a reminder, then one tap to renew. For iPhone and Android.</h4>

<p align="center">
  <img src="https://img.shields.io/github/last-commit/fontezbrooks/parkDaddy?style=flat-square" alt="Last commit">
  <img src="https://img.shields.io/badge/licence-all%20rights%20reserved-blue?style=flat-square" alt="Licence: all rights reserved">
  <img src="https://img.shields.io/badge/runs%20on-iPhone%20and%20Android-555?style=flat-square" alt="Runs on iPhone and Android">
</p>

<p align="center">
  <a href="#status">Status</a>&nbsp;•
  <a href="#use">Use</a>&nbsp;•
  <a href="#features">Features</a>&nbsp;•
  <a href="#limits">Limits</a>&nbsp;•
  <a href="#run-it">Run it</a>&nbsp;•
  <a href="#how-it-is-built">How it is built</a>&nbsp;•
  <a href="#tests">Tests</a>&nbsp;•
  <a href="#docs">Docs</a>&nbsp;•
  <a href="#licence">Licence</a>
</p>

---

<table><tr><td>

<img src="docs/readme/session.png" align="right" height="300" alt="The home screen during a session: covered until 1:23 PM, 3 hours and 59 minutes left, the plate ABC-1234, and the buttons Add time and End session.">

**parkDaddy** keeps a guest's car registered in the garage, where a daytime registration runs out every two hours. It is for residents with visitors: the app reminds you before the time is up, fills in the form and records the new end time.

The parking vendor has no public API and asks for a human check. So the phone renews when you tap, and no server does it for you.

<sub>The picture is from the App Store and shows an older version: today the screen says "Registered until". ABC-1234 is an example plate.</sub>

</td></tr></table>

## Status

**Live.**

- [parkDaddy on the App Store](https://apps.apple.com/us/app/parkdaddy/id6761696222): free, iPhone, iOS 15.1 or later. First released on 16 April 2026; version 3.3.0 came out on 14 November 2026.
- [parkDaddy on Google Play](https://play.google.com/store/apps/details?id=com.parkdaddy.app): free, Android. Version 3.3.0, updated on 13 November 2026.

[Privacy policy](https://fontezbrooks.github.io/parkDaddy/).

## Use

1. Sign in with email, Apple or Google, add your name and phone number for the vendor's form, and allow notifications.
2. Enter the guest's plate and press **Park This Car**. The app opens the vendor's page and registers the car.
3. When the reminder comes, tap it. The app registers the car again.
4. Press **Add time** for 24 more hours, or **End session** when the guest leaves.

If the vendor's page does not load, press **Retry**. If the car is registered but the app cannot save it, the confirmation number stays on screen.

## Features

| Feature | What it does |
|---|---|
| **Reminders** | One comes 10 minutes before a registration ends, and one if it lapses. |
| **Form filling** | Puts your details and the plate into the vendor's form, ticks its box for text alerts, and presses Register once the human check has passed. |
| **24-hour sessions** | A session lasts 24 hours. You can add 24 more or end it early, and you get a warning 15 minutes before it ends. |
| **Home screen** | Shows until when the car is registered, or since when it is not, and counts down to the end of the session. |
| **Saved cars** | A car you have parked is saved, so the next session starts without typing the plate. |
| **History** | Lists past sessions with the plate, the date, the length and how they ended. |
| **Account deletion** | Deletes your account with its cars and sessions, from the settings. |

## Limits

- **One building.** The garage's zone and property number are fixed in the code ([`pages.ts`](src/parkeaz/pages.ts)).
- **It does not renew on its own.** If nobody taps the reminder, the registration runs out. Without notifications there is no reminder.
- **The human check may want a tap too.** If it has not passed after 90 seconds, the app stops waiting and you press Register yourself.
- **It depends on the vendor's pages.** When a page changes, the app says so and you fill in the form by hand.
- **One car at a time.** A new session can only start when the last one has ended.
- **Ending a session does not cancel the registration.** The car stays registered until the time that was already given.

## Run it

```sh
git clone https://github.com/fontezbrooks/parkDaddy.git && cd parkDaddy
pnpm install
pnpm test
pnpm exec convex dev   # needs a Convex account
pnpm ios               # needs a Mac with Xcode, a Clerk account and the variables below
```

CI uses Node 22 and pnpm 12.18.

| Where | Variables |
| --- | --- |
| App, in `.env.local` | `EXPO_PUBLIC_CONVEX_URL`, `EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY`, `EXPO_PUBLIC_SENTRY_DSN` (optional) |
| Convex deployment | `CLERK_JWT_ISSUER_DOMAIN`, `PARKEAZ_GUEST_CODE` |

> [!NOTE]
> There is no test garage: your own build opens the vendor's real site too, so a registration from it is a real one.

## How it is built

Expo 54, React Native 0.81 and TypeScript, with Convex for the backend, Clerk for sign-in and Sentry for errors.

- **Renewal runs on the phone, not the server.** The parking vendor has no public API. Earlier versions renewed from the server, until the vendor added a human check. Now the app opens the vendor's own pages, fills in the form, waits for the check to pass and presses Register once. It never touches the check itself. ([`src/parkeaz`](src/parkeaz))
- **The renewal screen is a pure state machine.** Once the vendor confirms a registration, no later page event can discard it. If saving fails, the confirmation number stays on screen. ([`renewFlow.ts`](src/parkeaz/renewFlow.ts))
- **Each registration owns its reminders.** One is sent 10 minutes before the end and one if it lapses. A new registration cancels the old pair, and each job checks that its registration is still the current one before it sends. ([`convex/renewal.ts`](convex/renewal.ts))
- **End times do not trust the phone's time zone.** From 9 PM the vendor sells one block that ends at 10 AM Eastern, so its length depends on the hour and on daylight saving. The app takes the end time from the confirmation page, then the checkout page, then its own clock rules, and the server rejects anything too long to be real. ([`src/domain`](src/domain))
- **Sign-in recovers after a bad connection.** The Convex client can drop its session when the app resumes offline. The app notices and retries with growing delays, up to 30 seconds apart, instead of showing the new-user screen. ([`src/auth`](src/auth))
- **Secrets stay out of the code.** The building's guest code is kept in the Convex deployment. The form is only ever filled in on the vendor's own site. A commit hook and CI scan for secrets. ([`convex/config.ts`](convex/config.ts))

## Tests

`pnpm test` runs 260 Jest tests in 8 files. They cover the renewal timing, daylight-saving nights, the steps of the renewal screen, the form-filling scripts, sign-in results and where a tapped notification leads. The form scripts run against local copies of the vendor's pages, most of them written by hand.

[CI](.github/workflows/ci.yml) runs the tests in two time zones, UTC and New York, plus the type check, the linter and a secret scan. The Convex functions and the screens have no automated tests of their own; the rules they share are in `src/domain`, which is tested.

## Docs

- [Store texts](docs/store-listing.md): the text prepared for the App Store and Google Play.
- [Google Play submission](docs/google-play-submission.md): the steps and answers for the first Google Play release.

## Licence

All rights reserved.

Part of [appDaddy Studios](https://www.appdaddystudios.com)
