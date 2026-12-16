# One-tap guest parking renewals for iPhone

Keeps a guest's car registered in the garage at Ponce Springs Lofts in Atlanta, where a daytime registration runs out every two hours.
It is for residents with visitors: the app reminds you before the time is up, fills in the form and records the new end time.

## Status

**Live.** [parkDaddy on the App Store](https://apps.apple.com/us/app/parkdaddy/id6761696222): free, iPhone, iOS 15.1 or later. First released on 16 April 2026; version 3.3.0 came out on 14 November 2026. [Privacy policy](https://fontezbrooks.github.io/parkDaddy/).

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

## How it is tested

`pnpm test` runs 260 Jest tests in 8 files. They cover the renewal timing, daylight-saving nights, the steps of the renewal screen, the form-filling scripts, sign-in results and where a tapped notification leads. The form scripts run against local copies of the vendor's pages, most of them written by hand.

[CI](.github/workflows/ci.yml) runs the tests in two time zones, UTC and New York, plus the type check, the linter and a secret scan. The Convex functions and the screens have no automated tests of their own; the rules they share are in `src/domain`, which is tested.

## How it is built

Expo 54, React Native 0.81 and TypeScript, with Convex for the backend, Clerk for sign-in and Sentry for errors.

- **Renewal runs on the phone, not the server.** The parking vendor has no public API. Earlier versions renewed from the server, until the vendor added a human check. Now the app opens the vendor's own pages, fills in the form, waits for the check to pass and presses Register once. It never touches the check itself. ([`src/parkeaz`](src/parkeaz))
- **The renewal screen is a pure state machine.** Once the vendor confirms a registration, no later page event can discard it. If saving fails, the confirmation number stays on screen. ([`renewFlow.ts`](src/parkeaz/renewFlow.ts))
- **Each registration owns its reminders.** One is sent 10 minutes before the end and one if it lapses. A new registration cancels the old pair, and each job checks that its registration is still the current one before it sends. ([`convex/renewal.ts`](convex/renewal.ts))
- **End times do not trust the phone's time zone.** From 9 PM the vendor sells one block that ends at 10 AM Eastern, so its length depends on the hour and on daylight saving. The app takes the end time from the confirmation page, then the checkout page, then its own clock rules, and the server rejects anything too long to be real. ([`src/domain`](src/domain))
- **Sign-in recovers after a bad connection.** The Convex client can drop its session when the app resumes offline. The app notices and retries with growing delays, up to 30 seconds apart, instead of showing the new-user screen. ([`src/auth`](src/auth))

## Licence

There is no licence file yet. All rights are reserved.

Part of [appDaddy Studios](https://www.appdaddystudios.com)
