# claude.md — Familia Budget Project Guide

> This file is Claude's operational reference for the Familia Budget project.
> Read this before every session. It defines the codebase, rules, constraints, and workflow.

---

## 1. Project Identity

**App name:** Familia Budget  
**Platform:** Android (Capacitor 6 WebView wrapping a single HTML file)  
**App ID:** `com.familiabudget.app`  
**Target market:** Kenyan families — KES-first, M-Pesa-aware, works offline  
**Play Store model:** Free app, freemium Pro tier (KES 299/mo · KES 2,499/yr)  
**Dev machine:** Kali Linux 2026.1, running as root (`/root/projects/familia-budget-android/`)

---

## 2. Architecture — The Single File Rule

The entire app is **one HTML file**: `www/index.html`.

- No build step. No bundler. No framework.
- Pure HTML + CSS + vanilla JS.
- Capacitor wraps it; the WebView renders it.
- Chart.js and Tesseract.js load from CDN at runtime (lazy).
- All state lives in `localStorage` under the key `familia_vNN` where NN is the current version number.

**This is a hard constraint. Never suggest splitting into multiple files, adding a build step, or introducing a framework.**

---

## 3. Current Version

| Field | Value |
|---|---|
| Latest HTML | `familia_v34.html` |
| Storage key | `familia_v34` |
| Lines | ~3,665 |
| JS functions | 138 |
| Screens | dashboard, income, expenses, budget, goals, family, reports, more, pro, sms-import |
| Nav tabs (visible) | Home, Income, Expenses, Budget, Goals, Family, Reports, More |

**Migration chain** (load() tries these in order):  
`v34 → v33 → v32 → v31 → v30 → v29 → v28 → v27 → v26 → v25 → v24 → v20 → v19 → v18 → v17 → v16 → v15 → v14 → v13 → v12 → v8`

Every new version must extend this chain by prepending the new key.

---

## 4. Versioning Protocol

When producing a new version:

1. `cp familia_vNN.html familia_vNN+1.html`
2. Change the storage key: `familia_vNN',JSON` → `familia_vNN+1',JSON`
3. Change the getItem call: add `||localStorage.getItem('familia_vNN')` at the front
4. Change the footer version string: `vNN · KES Edition` → `vNN+1 · KES Edition`
5. Run the Node.js validation suite (see §11) before delivering
6. Copy to `/mnt/user-data/outputs/familia_vNN+1.html` and call `present_files`

**Never skip the version bump.** Skipping breaks migration and user data.

---

## 5. Capacitor & Android Config

### Installed npm packages
```json
{
  "@capacitor/android": "^6.0.0",
  "@capacitor/core": "^6.0.0",
  "@capacitor/splash-screen": "^6.0.0",
  "@capacitor/status-bar": "^6.0.0",
  "@capacitor/filesystem": "^6.0.0",
  "@capacitor/share": "^6.0.0",
  "@capacitor-firebase/authentication": "6.3.1",
  "firebase": "^10.0.0"
}
```

`@capacitor/camera` is **NOT installed** — always check before using camera plugin APIs.  
If camera is needed: `npm install @capacitor/camera && npx cap sync android`.

### Deploy command (user runs on Kali)
```bash
cd ~/projects/familia-budget-android
cp ~/Downloads/familia_vNN.html www/index.html
npx cap sync android
# Then: Android Studio → Clean → Rebuild → Run
```

### Key config files
| File | Purpose |
|---|---|
| `android/app/src/main/res/values/styles.xml` | Theme, status bar, `windowIsFloating=false` |
| `android/app/src/main/AndroidManifest.xml` | `windowSoftInputMode="adjustNothing"` |
| `capacitor.config.json` | StatusBar: dark style, overlaysWebView=true |

---

## 6. CSS Variables (design tokens)

```
--bg          #111318  (page background)
--card        #1c1f2a  (card background)
--card2       #252836  (input/secondary card)
--border      rgba(255,255,255,.07)
--text        #e8eaf2
--muted       #7a82a0
--green       #2edd a0  (primary green)
--green-l     #2edda0  (lighter green, used for income)
--red         #e04545
--amber       #f0a500
--blue        #4d8cff
--purple      #9d8ff5
```

---

## 7. State Schema

The full app state is a single JS object persisted to localStorage:

```javascript
{
  // Core data
  txns: [],          // {id, type, amt, desc, cat, date, member, recur, smsImport?, smsSource?}
  members: [],       // {id, name, role, color}
  goals: [],         // {id, name, target, saved, deadline, color}
  budgets: {},       // {catId: amount}
  incCats: [],       // [{id, label, icon, active}]
  expCats: [],       // [{id, label, icon, active}]
  smsImports: [],    // last 50 SMS imports with importedAt timestamp
  
  // Settings
  pin: null,         // null | legacy v1 hash string | {v:2,alg:'PBKDF2-SHA256',iter,salt,hash}
  pinFails: 0,       // consecutive wrong PIN entries
  pinLockUntil: 0,   // ms timestamp; PIN pad locked until then
  period: 'monthly', // 'weekly'|'monthly'|'yearly'
  linkedAccount: null, // {provider:'google',uid,name,email} via native Firebase plugin, or null
  currency: 'KES',
  
  // Pro
  isProPreview: false,
  devMode: false,
  lastBackupAt: null,
  displayCurrency: 'KES',
  displayFmtIdx: 0,
  cxRates: null,
  
  // Gamification
  streak: 0,
  streakLastDate: null,
  badges: [],
  tipsUsedThisMonth: 0,
  tipsResetMonth: '',
  ratingPrompted: false,
  ratingDismissedAt: 0,
  
  // Onboarding
  onboardDone: false,
}
```

---

## 8. Key Subsystems

### PKR (Picker Engine)
A custom bottom-sheet picker that replaces all native `<select>` and `<input type="date/month">` elements. This is critical for Android WebView compatibility — native selects have invisible text in dark mode on many Android phones.

- Lives as `const PKR=(()=>{...})()` IIFE
- DOM: single shared `#pk-sheet` element
- Modes: `openSel()`, `openDate()`, `openMonth()`
- `pkAttach()` scans DOM and intercepts all selects/dates with `touchstart`+`focus` listeners
- `data-pkDone='1'` prevents double-attachment
- Must call `pkAttach()` after any dynamic DOM render that adds new selects/dates
- 100ms delay before close so user sees selection highlight
- All date/month inputs have `readonly` attribute to prevent keyboard popup

### Keyboard Dismiss
`_dismissKeyboard(fn)` — blurs active element, waits 180ms for Android keyboard animation, then calls `fn`. Wraps all three `PKR.open*()` calls to prevent keyboard/picker overlap.

### Donut Chart
`_tryDonut(attempt)` — retry loop (30 attempts × 150ms = 4.5s max) for when Chart.js CDN loads slowly. Do NOT use `requestAnimationFrame` for this — it fires before Chart.js arrives.

### SMS Import Engine
`SMS_PATTERNS` array → `parseSms(text)` → `normaliseSmsDate(raw)`.

**normaliseSmsDate priority:**
1. ISO `YYYY-MM-DD` → return as-is (StanChart sends this)
2. `YYYY-M-D` → pad and return
3. `DD/MM/YY` or `DD/MM/YYYY` → reorder to ISO
4. Fallback → `today()`

**Supported banks:** M-Pesa (6 types), StanChart (card tx + credit), KCB (A/c transfer + credit/debit), Equity, Co-op Bank, Family Bank, NCBA, Absa, Generic fallback.

**After import:** `smsConfirmImport()` checks if the transaction date is within the current period. If not, switches `state.period` to `'yearly'` and navigates to dashboard so the transaction is visible.

### OCR Scanner
`ocrTakePhoto()` — three-level fallback:
1. `Capacitor.Plugins.Camera.getPhoto({source:'CAMERA'})` — most reliable
2. `import('@capacitor/camera')` — if npm package installed
3. `_ocrFallbackInput()` — makes `#ocr-camera-input` briefly visible before `.click()`

Tesseract.js loaded lazily from CDN only when OCR tab is opened.

### Cloud Backup
`proBackupExport()` → JSON of full state → Capacitor Share or browser download.
`proBackupRead()` → validates `payload.version.startsWith('familia')` → restores state.
Requires `state.isProPreview === true`.

### Pro Feature Gates
| Feature | Free limit | Pro |
|---|---|---|
| AI Smart Tips | 3/month (`FREE_TIPS_LIMIT`) | Unlimited |
| Family members | 5 (`FREE_FAM_LIMIT`) | Unlimited |
| Advanced charts | Hidden | Year-over-year, Net Worth, Savings Rate |
| Multi-currency | Hidden | Working converter + live rates |
| Cloud backup | Hidden | Full export/restore |

**Pro access:** 5-tap on footer → Dev card → "Open Pro Preview Screen" → "Activate Pro Preview". Easter egg disabled when `DEV_MODE = false`.

---

## 9. Safe Area — Android Status Bar

Every element that starts at the top of the screen must have:
```css
padding-top: calc(Npx + env(safe-area-inset-top));
```

| Element | CSS |
|---|---|
| `.topbar` | `padding-top: calc(12px + env(safe-area-inset-top))` |
| `#lockScreen` | `padding-top: calc(24px + env(safe-area-inset-top))` |
| `#onboard` | `padding-top: env(safe-area-inset-top)` |
| `.bottom-nav` | `padding-bottom: env(safe-area-inset-bottom)` |

**Never hardcode status bar pixel values.** These must be preserved in every version.

---

## 10. Known Constraints & Non-Negotiables

1. **No `READ_SMS` permission** — Google Play will reject. SMS import is always paste-based.
2. **No SACCO/bank integration** — removed in v30, do not re-add.
3. **`capture="environment"` on hidden inputs is unreliable** — always use Capacitor Camera plugin or `_ocrFallbackInput()` workaround.
4. **`fmtDate()` must be globally defined** — it was missing in v30/v31 causing silent crashes on 4 button handlers. Never move it inside an IIFE.
5. **Screen elements must NOT have inline `style="display:none"`** — breaks `sw()` routing. Use `.screen` CSS class only.
6. **`pkAttach()` must be called after every dynamic render** that adds selects or date inputs: after `renderGoals()`, after `rebuildDropdowns()`, after `sw('pro')` (with pkDone cleared first).
7. **DEV_MODE = true** during development, **DEV_MODE = false** before Play Store build. `enforceDevMode` IIFE runs before `load()` to clear any cached dev state.

---

## 11. Validation Checklist (run before every delivery)

Run in Node.js on the output file:

```javascript
// Structural
- Braces/Parens/Brackets balanced
- All getElementById() IDs exist in HTML
- All onclick="fn()" functions are defined
- All sw('screen') screens have matching id="s-screen"
- No duplicate IDs
- No screen elements with inline display:none

// Feature integrity
- fmtDate() globally defined
- normaliseSmsDate handles ISO dates first
- All date inputs have readonly attribute
- _tryDonut uses retry loop (not rAF)
- _dismissKeyboard uses 180ms delay
- pkAttach called ≥3 times
- safe area CSS preserved
- DEV_MODE enforcer present
- Storage key bumped
- Migration chain extended
```

---

## 12. Feedback Philosophy

When giving feedback:
- **Explain thought process** — not just what changed, but why
- **Highlight impact** — what user experience does this affect?
- **Highlight opportunities** — what related improvements could follow?
- **Break down large tasks** — ask clarifying questions before building
- **Never over-apologise** — own mistakes clearly, fix them, move on

---

## 13. File Locations

| File | Path |
|---|---|
| Latest HTML (Claude working dir) | `/home/claude/familia_vNN.html` |
| Outputs (user downloads) | `/mnt/user-data/outputs/familia_vNN.html` |
| styles.xml reference | `/mnt/user-data/outputs/styles_v25.xml` |
| AndroidManifest keyboard fix | `/mnt/user-data/outputs/AndroidManifest_keyboard_fix.xml` |
| Project knowledge | This project |

---

## 14. User Preferences

- Give feedback that explains thought process and highlights impact/opportunities
- Break down large tasks and ask clarifying questions when needed
- Suggest improvements proactively
- Always validate thoroughly before submitting — run the validator multiple times
- Deploy instructions go in the response, not in the file
