# 🏠 Familia Budget

> A Kenyan family finance app for Android — built with M-Pesa, KES-first, offline-first.

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://play.google.com/store)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Built with](https://img.shields.io/badge/Built%20with-Capacitor%206-119EFF?logo=capacitor)](https://capacitorjs.com)
[![Version](https://img.shields.io/badge/Version-v33-green)](CHANGELOG.md)

---

## 📱 What is Familia Budget?

Familia Budget is an Android finance app designed specifically for Kenyan families. It helps you track income and expenses in KES, import M-Pesa and bank transactions automatically, set budgets, track savings goals, and manage household spending across family members — all without requiring an internet connection.

The app is a **single HTML file** wrapped in Capacitor 6 for Android. No framework, no build step, no backend. Everything stores locally on the device.

---

## ✨ Features

### Free Tier
| Feature | Details |
|---|---|
| 📊 Dashboard | Income, expenses, balance, donut chart by category |
| 💰 Income tracking | Add income with categories, dates, recurring support |
| 💸 Expense tracking | Add expenses with categories, member assignment |
| 🎯 Budget | Set monthly budgets per category with progress bars |
| 🏆 Goals | Track savings goals with top-up history |
| 👨‍👩‍👧 Family | Up to 5 members with spending breakdown per person |
| 📋 Reports | Monthly reports, CSV export, WhatsApp share |
| 📩 SMS Import | Paste any M-Pesa or bank SMS to auto-import the transaction |
| 📷 Receipt Scan | OCR camera scanning of receipts (Tesseract.js, no server) |
| 🔒 PIN lock | 4-digit PIN with haptic feedback |
| 🔥 Streaks & badges | Gamification for consistent tracking |
| 💡 AI Smart Tips | 3 personalised tips per month |

### Pro Tier (KES 299/mo · KES 2,499/yr)
| Feature | Details |
|---|---|
| ☁️ Cloud Backup | Export/restore full data as JSON — save to Drive, email, WhatsApp |
| 💱 Multi-currency | Live KES converter (USD, EUR, GBP, TZS, UGX) with refreshable rates |
| 📈 Advanced Charts | Year-over-year comparison, net worth trend, monthly savings rate |
| 👨‍👩‍👧 Unlimited members | No family member cap |
| 💡 Unlimited AI tips | No monthly tip limit |

---

## 🏦 Supported SMS Formats

Auto-parses transaction messages from:

| Source | Transaction Types |
|---|---|
| **M-Pesa** | Sent, Received, Paybill, Buy Goods/Till, Withdrawal, Airtime |
| **KCB Bank** | A/c Transfer, Credit, Debit |
| **Equity Bank** | Credit, Debit |
| **Standard Chartered** | Card transaction, Credit |
| **Co-operative Bank** | Credit, Debit |
| **Family Bank** | Credit, Debit |
| **NCBA Bank** | Credit, Debit |
| **Absa Bank** | Credit, Debit |

No `READ_SMS` permission required — the user pastes the message manually.

---

## 🏗️ Architecture

```
Familia-Budget-App/
├── www/
│   └── index.html          ← The entire app (single file, ~3,600 lines)
├── android/                ← Capacitor Android project
├── capacitor.config.json
├── package.json
├── claude.md               ← AI development guide
├── skills.md               ← Engineering lessons & patterns
├── CHANGELOG.md            ← Full version history
├── privacy-policy.html     ← Play Store privacy policy
└── README.md
```

**Stack:**
- **HTML/CSS/JS** — pure vanilla, no framework, no build step
- **[Capacitor 6](https://capacitorjs.com)** — Android wrapper
- **[Chart.js 4.4](https://www.chartjs.org)** — charts (CDN)
- **[Tesseract.js 5](https://tesseract.projectnaptha.com)** — OCR (CDN, lazy-loaded)
- **localStorage** — all data stored on device under key `familia_v33`

---

## 🚀 Getting Started

### Prerequisites

| Tool | Version | Install |
|---|---|---|
| Node.js | 20 LTS | `curl -fsSL https://deb.nodesource.com/setup_20.x \| bash -` |
| Java | 17 | `apt install openjdk-17-jdk` |
| Android Studio | 2024.1+ | [developer.android.com/studio](https://developer.android.com/studio) |
| Android SDK | API 34 | Via Android Studio SDK Manager |

### Install

```bash
git clone https://github.com/Wamiru/Familia-Budget-App.git
cd Familia-Budget-App
npm install
npx cap add android      # first time only
npx cap sync android
```

### Run on device

```bash
# Enable USB debugging on phone
# Connect via USB
adb devices              # verify device listed
npx cap open android     # opens Android Studio
# Press ▶ Run
```

### Update after HTML changes

```bash
# Edit www/index.html
npx cap sync android
# Rebuild in Android Studio
```

---

## 🔧 Android Configuration

### Key files to review after cloning

**`android/app/src/main/res/values/styles.xml`**
```xml
<style name="AppTheme" parent="Theme.AppCompat.Light.NoActionBar">
  <item name="android:statusBarColor">@android:color/transparent</item>
  <item name="android:windowLightStatusBar">false</item>
  <item name="android:windowLayoutInDisplayCutoutMode">shortEdges</item>
</style>
<style name="AppTheme.NoActionBar" parent="AppTheme">
  <item name="android:windowIsFloating">false</item>
</style>
```

**`android/app/src/main/AndroidManifest.xml`**
```xml
android:windowSoftInputMode="adjustNothing"
```

**`capacitor.config.json`**
```json
{
  "plugins": {
    "StatusBar": {
      "style": "DARK",
      "backgroundColor": "#1c1f2a",
      "overlaysWebView": true
    }
  }
}
```

---

## 🏭 Build for Play Store

```bash
# 1. Set DEV_MODE = false in www/index.html
# 2. Sync
npx cap sync android

# 3. In Android Studio:
# Build → Generate Signed Bundle / APK
# → Android App Bundle → Create keystore → Release
```

> ⚠️ **Back up your keystore.** A lost keystore cannot be recovered and you will be unable to publish updates.

---

## 📦 npm Dependencies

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

---

## 🔐 Pro Features (Developer Access)

During development, Pro features are accessed via a 5-tap easter egg:

1. Go to **More** tab
2. Tap the footer text **5 times quickly**
3. Tap **"👑 Open Pro Preview Screen"** on the developer card
4. Tap **"Activate Pro Preview"**

> Set `DEV_MODE = false` in `www/index.html` before building for production. This disables the easter egg entirely.

---

## 📋 Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

**Latest: v33**
- Fixed SMS import date parsing for ISO date formats (StanChart)
- Auto-switches to "This Year" view after import when transaction is outside current period
- Navigates to dashboard immediately after import so transaction is visible

---

## 🛡️ Privacy

- All data stored locally on the device — nothing sent to any server
- No accounts, no cloud sync unless the user explicitly exports a backup
- SMS content is pasted by the user — no `READ_SMS` permission
- Camera used only for receipt scanning — images processed locally by Tesseract.js

Full privacy policy: [privacy-policy.html](privacy-policy.html)

---

## 📄 License

MIT — see [LICENSE](LICENSE)

---

## 👨‍💻 Development Notes

For AI-assisted development of this project, see:
- [`claude.md`](claude.md) — operational guide for Claude (architecture, constraints, versioning)
- [`skills.md`](skills.md) — 18 engineering lessons distilled from v8→v33

---

*Built for Kenyan families · KES-first · Offline-first · M-Pesa-aware*
