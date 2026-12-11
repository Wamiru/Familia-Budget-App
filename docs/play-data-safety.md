# Google Play Data safety — draft answers (v34)

Draft for Play Console → App content → Data safety. Based on the v34 code and on
Firebase's own disclosure guide (https://firebase.google.com/docs/android/play-data-disclosure).
Re-check if you add analytics, crash reporting, ads, billing or cloud sync.

Play's rule of thumb: data that is processed **only on the device** is not "collected".
Data sent to a service provider acting for you (Firebase) **is** collected but is **not "shared"**.

## Data collection and security

| Question | Answer |
|---|---|
| Does your app collect or share any of the required user data types? | **Yes** (only for optional Google sign-in) |
| Is all of the user data collected by your app encrypted in transit? | **Yes** (Firebase uses HTTPS) |
| Do you provide a way for users to request that their data is deleted? | **Yes** — in-app (More → Linked Account → Manage → delete) and by email (privacy policy §9) |
| Account creation method | **OAuth (Sign in with Google)**; account creation is optional |
| Delete account URL | Link to the privacy policy section 9 (Play requires a web link) — **TODO: host the policy and paste the URL** |

## Data types

| Category → type | Collected? | Shared? | Optional? | Ephemeral? | Purpose |
|---|---|---|---|---|---|
| Personal info → **Name** | Yes | No | Yes (only if user signs in) | No | Account management |
| Personal info → **Email address** | Yes | No | Yes | No | Account management |
| Personal info → **User IDs** (Firebase UID) | Yes | No | Yes | No | Account management |
| Financial info (purchase history, other financial info) | **No** — stays on device | — | — | — | — |
| Messages → SMS | **No** — user pastes text; parsed on device, no SMS permission | — | — | — | — |
| Photos | **No** — receipt OCR runs on device, image not uploaded | — | — | — | — |
| App activity, Web browsing, Location, Contacts, Health, Audio, Files | No | — | — | — | — |
| App info and performance (crash logs, diagnostics) | No — no crash/analytics SDK | — | — | — | — |
| Device or other IDs | No (see note) | — | — | — | — |

### Notes / judgement calls
- **IP address**: Firebase Auth, jsDelivr, cdnjs and open.er-api.com see the IP address of requests. Play does not list IP address as its own type, and we don't derive location from it, so it is not declared. Revisit if you add any IP-based geolocation.
- **Firebase user agent / Android App ID** sent by the Firebase SDK describe the app and device model, aren't linked to a user, and are not "Device or other IDs" in Play's sense (no advertising ID / Android ID).
- **Backup and CSV export** are user-initiated shares to an app the user picks; Play treats this as user-initiated transfer, not collection or sharing.
- **Pro billing** isn't live yet. When Google Play Billing is added, Play does not require declaring purchase data handled by Google Play itself, but re-check if you store purchase records anywhere.

## Before submitting
- [ ] Fill in the contact email in `privacy-policy.html`.
- [ ] Host the policy at a public URL (e.g. GitHub Pages) and enter it in Play Console.
- [ ] Complete the Google sign-in setup (`docs/google-sign-in-setup.md`) and test deletion on a real phone.
- [ ] Set `DEV_MODE = false` in `www/index.html`.
