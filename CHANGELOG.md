# Changelog — Familia Budget

All notable changes to Familia Budget are documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [v34] — 2026-12

### Security
- **PIN could be skipped** — the lock screen had a "Use without PIN" link and a "Continue with Google" button that both opened the app without checking the PIN. Both are gone. The link under the keypad is now "Forgot PIN?", which explains that the only recovery is erasing this phone's Familia data (then restoring a backup file).
- **Weak PIN hash** — the 32-bit string hash is replaced with PBKDF2-SHA256 (150,000 rounds, random 16-byte salt) via Web Crypto. Old hashes upgrade automatically on the next correct entry.
- **No attempt limit** — after 5 wrong PINs the pad locks for 30s, then 1m, 5m, 15m and 1h on further misses. The counter is saved, so restarting the app doesn't reset it.
- **Change/Remove PIN** now ask for the current PIN first.

### Fixed
- **Fake "Demo User" sign-in** — `import('@capacitor-firebase/authentication')` can't resolve in this no-bundler app, so every sign-in fell back to a made-up Demo User. Sign-in now calls the native plugin through `Capacitor.Plugins.FirebaseAuthentication`, shows a clear error when unavailable, and drops any saved Demo User on load.
- Google sign-in moved off the lock screen; it lives only under More → Linked Account and never unlocks the app.

### Added
- **Sign out / Delete account** under More → Linked Account → Manage (Play requires in-app account deletion).
- `FirebaseAuthentication` config in `capacitor.config.json`; setup steps in `docs/google-sign-in-setup.md`.
- Rewritten `privacy-policy.html` matching real behaviour; draft Play Data safety answers in `docs/play-data-safety.md`.

### Changed
- Storage key `familia_v34` (migration chain extended). Footer no longer claims "No internet required · No data shared".

---

## [v33] — 2026-05

### Fixed
- **SMS date parsing for ISO format** — StanChart sends dates as `2026-04-25` (ISO `YYYY-MM-DD`). The previous parser assumed all dates were `DD/MM/YY` and incorrectly reversed the components, producing invalid dates like `0025-04-26`. `normaliseSmsDate()` now checks for ISO format first before attempting `DD/MM` parsing.
- **Imported transactions not showing on dashboard** — After a successful SMS import, transactions whose date fell outside the current period filter (`byPeriod()`) were silently excluded from the income/expense totals. `smsConfirmImport()` now compares the transaction date against the current period range and automatically switches to "This Year" if the transaction would otherwise be invisible.
- **Dashboard not refreshed after import** — `smsConfirmImport()` now calls `sw('dashboard')` immediately after saving, navigating the user to the home screen where the updated totals are visible.

---

## [v32] — 2026-05

### Fixed
- **Take Photo button opened gallery instead of camera** — Single shared `<input capture="environment">` was clicked via JS `.click()` from a hidden element. Android WebView ignores the `capture` attribute on hidden inputs triggered programmatically on many devices (Samsung, Tecno, Infinix). 
  - **Fix:** Three-level fallback: (1) `Capacitor.Plugins.Camera.getPhoto({source:'CAMERA'})` via native bridge, (2) dynamic `import('@capacitor/camera')` if npm package installed, (3) `_ocrFallbackInput()` which briefly makes the input visible before clicking.
  - **Fix:** Two separate file inputs — `#ocr-camera-input` (with `capture="environment"`) and `#ocr-gallery-input` (without `capture`) — so gallery and camera buttons are independent.

---

## [v31] — 2026-05

### Fixed
- **`fmtDate is not defined` crash** — `fmtDate()` was called in four places (`updateBackupUI`, `smsImport`, `smsRenderHistory`, `ocrRun`) but was never defined as a global function. It had existed inside the PKR IIFE in an earlier version but was lost during PKR refactoring. This caused the "Export Backup" button, "Import Transaction" button, SMS history, and OCR results to fail silently.
  - **Fix:** `fmtDate()` is now defined as a plain global function alongside `fmt()` and `today()`.
- **Import Transaction button appeared to do nothing** — Same root cause as above. The `smsImport()` function built its preview HTML using `${fmtDate(r.date)}`, which threw a `ReferenceError` swallowed by the WebView's onclick handler.

### Changed
- **More screen Auto-Import card** — Updated from a single "Paste & Import SMS" button to two side-by-side buttons: "📋 Paste SMS" and "📷 Scan Receipt", with a description of both capabilities.

---

## [v30] — 2026-05

### Added
- **OCR Receipt Scanner** — New "Scan Receipt" tab in the Auto-Import screen. Uses Tesseract.js (lazy-loaded from CDN) to extract text from receipt photos or M-Pesa screenshots. Extracted text is fed through the same `parseSms()` engine. Supports camera capture and gallery upload.
- **Working Cloud Backup** — Pro feature now fully functional. Exports complete app state as a JSON file via Capacitor Share (Android) or browser download. Restores from a `.json` backup file with full validation. Shows last backup date and record count.

### Fixed
- **SMS parsing failures for real-world messages** — All SMS_PATTERNS rebuilt from scratch by testing against actual SMS messages:
  - **StanChart card**: Pattern for `"a transaction of KES X.XX was made on card ending NNNN at MERCHANT on DATE"` — the old pattern looked for `"Credit KES"` which StanChart never sends.
  - **KCB transfer**: Pattern for `"of KES X from A/c ... to A/c ... on DATE"` — the old pattern looked for `"credited"/"debited"` which KCB transfers don't include.
  - **M-Pesa**: Rebuilt with `dateRe` secondary capture to handle M-Pesa's variable message length robustly.
  - **All banks**: Patterns now anchored to bank name in the message (e.g. `NCBA`, `Co-op`, `Family Bank`) before parsing amounts.
- **Cursor invisible in SMS textarea** — Added `caret-color: var(--green-l)` to all inputs and textarea. Added `::selection` CSS so selected text highlights visibly.
- **SACCO/Bank Integration section removed** — Permanently removed from Pro screen and Pro tips. Was non-functional and misleading.
- **SMS Import screen blank** — Removed `style="display:none"` from `#s-sms-import` div. CSS class `.screen.active` cannot override inline styles (specificity). All screens must rely on class only.
- **Pro screen selects opening native dialog** — Pro screen currency selects now have `pkDone` cleared before `pkAttach()` runs on `sw('pro')`, ensuring the PKR engine re-intercepts rebuilt options.

### Changed
- **Auto-Import screen redesigned** — Now has two tabs: "📋 Paste SMS" and "📷 Scan Receipt". The More screen card updated to promote both features.

---

## [v29] — 2026-04

### Fixed
- **SMS Import screen was blank** — `#s-sms-import` had `style="display:none"` as an inline attribute. The `.screen.active { display: block }` CSS rule cannot override inline styles. Removed the inline style.
- **Pro selects not intercepted by PKR** — `updateCurrencyFormats()` rebuilt the `pro-display-format` select options, but `pkAttach()` had already marked the element with `pkDone='1'`. Subsequent `pkAttach()` calls skipped it. Fixed by clearing `pkDone` on all Pro screen selects before `pkAttach()`.

---

## [v28] — 2026-04

### Added
- **Pro: Multi-currency converter** — Working KES converter with rates for USD, EUR, GBP, TZS, UGX. Baked-in April 2026 rates with live refresh from `open.er-api.com`. Rate table showing all currencies vs 1 KES.
- **Pro: Advanced charts in Reports** — Year-over-year expense comparison (current vs last year by month), cumulative net worth trend (12-month line chart), monthly savings rate (colour-coded bar chart: green ≥20%, amber ≥10%, red <10%).
- **Pro: Family member limit** — Free tier capped at 5 members (`FREE_FAM_LIMIT`). Pro tier unlimited. Enforced in `addMember()`. Family screen header shows current count and limit.
- **Pro: Unlimited AI tips UI** — Tips counter now shows progress bar (green → red). Pro shows "👑 Pro: Unlimited smart tips". Free tier shows upgrade nudge when exhausted.

### Fixed
- **Pie chart slow to render on app open** — `renderDash()` used `requestAnimationFrame()` for the donut chart. Chart.js loads from CDN and takes 1-4 seconds on mobile. The `rAF` fired before Chart.js arrived, silently did nothing. Fixed with `_tryDonut(attempt)` retry loop: 30 attempts × 150ms = 4.5s maximum wait.
- **Pro screen selects not intercepted** — `sw('pro')` now calls `pkAttach()` so the currency selects are captured by the PKR engine.

---

## [v27] — 2026-04

### Added
- **SMS & Receipt Auto-Import** — New screen accessible from More tab. Paste any M-Pesa or Kenyan bank SMS message and the app parses it, shows a preview (source, type, amount, description, category, date), and imports on confirmation. Saves to `state.txns` identically to manual entry. Keeps history of last 50 imports.
- **Supported banks:** M-Pesa (6 types), KCB, Equity, Standard Chartered, Co-operative Bank, Family Bank, NCBA, Absa, plus generic credit/debit fallback.

---

## [v26] — 2026-04

### Fixed
- **Keyboard blocking dropdowns and date pickers** — When the soft keyboard was open, tapping a select or date field opened the PKR picker while the keyboard was still visible. Android's keyboard dismiss animation takes 150-200ms. The picker and keyboard collided visually.
  - **Fix:** `_dismissKeyboard(fn)` helper blurs the active element then waits 180ms before calling `fn`. Wraps all three `PKR.open*()` functions.
  - **Fix:** `adjustNothing` in `AndroidManifest.xml` prevents WebView resize on keyboard show/hide.

---

## [v25] — 2026-04

### Fixed
- **Date fields triggering soft keyboard** — All `<input type="date">` and `<input type="month">` elements now have the `readonly` attribute. Prevents Android keyboard from appearing; PKR picker handles input exclusively.
- **Picker selection highlight not visible** — `_pick`, `_pickD`, `_pickM` now apply the selected class immediately on tap, then close the picker after 100ms. User sees their choice highlighted before the sheet dismisses.
- **`android:windowIsFloating` in styles.xml** — Set to `false` on `AppTheme.NoActionBar` to ensure `position:fixed` PKR overlay sits correctly against true screen edges.

---

## [v24] — 2026-04

### Added
- **PKR (Picker Engine)** — Custom bottom-sheet replacement for all native `<select>` and `<input type="date/month">` elements. Native Android selects render with invisible text in dark mode on many devices. PKR renders entirely inside the WebView dark theme. Handles: income source, expense category, recurring type, date pickers, month pickers, family colour selector, Pro currency selects, period selector.

### Fixed
- **Native select invisible text in dark mode** — Theme changed from `Theme.AppCompat.DayNight.NoActionBar` to `Theme.AppCompat.Light.NoActionBar` in `styles.xml`. Native dialogs now always use light theme (white background, black text).

---

## [v23] — 2026-04

### Fixed
- **Status bar overlap on all Android devices** — Added `env(safe-area-inset-top)` to topbar, lock screen, and onboarding. Added `env(safe-area-inset-bottom)` to bottom navigation.
- **`capacitor.config.json`** — Added `StatusBar.overlaysWebView: true` and `StatusBar.style: "DARK"` so safe area insets are populated correctly in the WebView.

---

## [v20] — 2026-04

### Added
- **CSV export via Capacitor Share** — Exports `.csv` file to Android share sheet (Google Sheets, Gmail, WhatsApp). Uses `@capacitor/filesystem` + `@capacitor/share`.
- **WhatsApp report share** — Monthly report can be shared as formatted text directly to WhatsApp from the report overlay.
- **DEV_MODE enforcement** — `enforceDevMode` IIFE runs before `load()`. When `DEV_MODE = false`, forcibly sets `devMode: false` and `isProPreview: false` in localStorage, preventing cached dev state from leaking into production builds.

### Fixed
- **5-tap easter egg active in production** — `versionTap()` now returns immediately if `DEV_MODE` is false.
- **PDF report column spacing** — Widened padding and added `white-space: nowrap` on date/type/amount columns.

---

## [v18] — 2026-04

### Added
- **Haptic PIN feedback** — Web Vibration API: 18ms buzz per keypress, 8ms on delete, triple-buzz on wrong PIN.
- **Android hardware back button** — Via `Capacitor.Plugins.App.addListener('backButton')`. Single press on dashboard shows "Tap back again to exit" toast; double-press exits. Lock screen ignores back button.
- **Live amount formatting** — Amounts format with commas as you type. `type="text"` + `inputmode="decimal"`. Raw value stored in `dataset.raw`.
- **Negative balance visual** — Balance card turns red with pulsing border animation when `income < expenses`.
- **Play Store deeplink** — "Rate the app" opens Play Store via `market://` intent. Smart re-prompt after 20 more transactions.

---

## [v8 — v17] — 2026-03 to 2026-04

Initial development:
- Core transaction tracking (income, expenses, categories)
- Budget management with progress bars
- Savings goals with top-up history
- Family member management
- Reports and monthly statements
- Google Sign-In via Firebase
- PIN lock screen
- Streak tracking and achievement badges
- Smart AI tips (Claude API)
- Onboarding flow
- Dark theme throughout
