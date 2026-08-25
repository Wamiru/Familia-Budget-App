# skills.md — Familia Budget Engineering Skills Reference

> Distilled lessons from v8 → v34. Each skill records a pattern, the bug that taught it,
> and the exact fix. Claude reads this before writing code for this project.

---

## SKILL-01 · Version Bumping Protocol

**Context:** Every code change produces a new version. Skipping breaks user data migration.

**Pattern:**
```bash
cp familia_vNN.html familia_vNN+1.html
```
Then make exactly 3 text substitutions:
1. `familia_vNN',JSON` → `familia_vNN+1',JSON` (save key)
2. First `getItem('familia_vNN')` → `getItem('familia_vNN+1')||localStorage.getItem('familia_vNN')` (load + migration)
3. `vNN · KES Edition` → `vNN+1 · KES Edition` (footer display)

**Never:** Change the storage key without extending the migration chain — users lose all data.

---

## SKILL-02 · The `fmtDate` Global Rule

**Bug that taught this:** v30/v31 — "Export Backup" crashed with `"fmtDate is not defined"`. Same error silently broke the "Import Transaction" button.

**Root cause:** `fmtDate` was defined inside the PKR IIFE in an earlier version. When PKR was refactored, `fmtDate` became inaccessible to `smsImport()`, `proBackupExport()`, `smsRenderHistory()`, and `ocrRun()`.

**Rule:** `fmtDate` must always be defined as a **plain global function** alongside `fmt()` and `today()`, never inside any IIFE or object scope.

```javascript
function fmtDate(ymd){
  if(!ymd)return'—';
  const parts=ymd.split('-');
  if(parts.length!==3)return ymd;
  const[y,m,d]=parts;
  const mn=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
  return`${parseInt(d)} ${mn[parseInt(m)-1]||'?'} ${y}`;
}
```

**Check:** `grep -n "function fmtDate" familia_vNN.html` must return a result outside any IIFE.

---

## SKILL-03 · Screen Visibility — Never Use Inline `display:none`

**Bug that taught this:** v27/v28 — the SMS Import screen showed a blank page when navigated to.

**Root cause:** `<div id="s-sms-import" class="screen" style="display:none">`. The CSS class system `.screen.active { display: block }` cannot override an inline style. CSS specificity: inline > class.

**Rule:** Screen divs use ONLY the `.screen` CSS class for visibility. Never add `style="display:none"` to any element with `id="s-*"`.

```html
<!-- CORRECT -->
<div id="s-sms-import" class="screen">

<!-- WRONG — always blank -->
<div id="s-sms-import" class="screen" style="display:none">
```

**Check:** `grep 'id="s-' | grep 'display:none'` must return nothing.

---

## SKILL-04 · SMS Date Parsing — ISO Format First

**Bug that taught this:** v32/v33 — StanChart imports showed on the wrong date. `"2026-04-25"` was parsed as year=0025, making the transaction invisible on any dashboard period filter.

**Root cause:** `normaliseSmsDate` assumed all dates were `DD/MM/YY`. Its regex captured `2026` as day, `04` as month, `25` as year.

**Rule:** Always check for ISO format first:

```javascript
function normaliseSmsDate(raw){
  if(!raw)return today();
  const s=raw.trim();
  // Case 1: ISO YYYY-MM-DD (StanChart, NCBA send this — return as-is)
  if(/^\d{4}-\d{2}-\d{2}$/.test(s))return s;
  // Case 2: YYYY-M-D
  const iso=s.match(/^(\d{4})-(\d{1,2})-(\d{1,2})$/);
  if(iso){const[,yr,mo,d]=iso;return`${yr}-${mo.padStart(2,'0')}-${d.padStart(2,'0')}`;}
  // Case 3: DD/MM/YYYY or DD/MM/YY (M-Pesa, KCB standard)
  const dmy=s.match(/^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{2,4})$/);
  if(dmy){let[,d,mo,yr]=dmy;if(yr.length===2)yr='20'+yr;return`${yr}-${mo.padStart(2,'0')}-${d.padStart(2,'0')}`;}
  return today();
}
```

---

## SKILL-05 · Post-Import Dashboard Visibility

**Bug that taught this:** v33 — imported transactions didn't appear on the home page even though they were saved correctly.

**Root cause:** `byPeriod()` filters transactions by `state.period`. If you import a January bank statement while viewing "This Month" (April), the transaction exists in state but is filtered out of the dashboard totals.

**Rule:** After any SMS/OCR import, check if the transaction date is within the current period. If not, switch to yearly:

```javascript
const {start,end}=getPeriodRange(state.period);
if(txnDate<start||txnDate>end){
  state.period='yearly';
  save();
  toast(`Imported — switched to This Year to show it ✓`);
}
renderDash(); // always re-render after
sw('dashboard'); // navigate home so user sees result
```

---

## SKILL-06 · Donut Chart — Retry Loop, Not rAF

**Bug that taught this:** v24/v25 — pie chart on home screen took 3-5 seconds to appear, or didn't appear at all unless the user switched tabs.

**Root cause:** `requestAnimationFrame()` fires within milliseconds. Chart.js loads from CDN and takes 1-4 seconds on a Kenyan mobile network. `rAF` fires while `typeof Chart === 'undefined'`, silently does nothing.

**Rule:** Use a retry loop with a reasonable ceiling:

```javascript
function _tryDonut(attempt){
  if(typeof Chart==='undefined'){
    if(attempt<30)setTimeout(()=>_tryDonut(attempt+1),150); // 30 × 150ms = 4.5s max
    return;
  }
  // ... render chart
}
_tryDonut(0); // call this, never requestAnimationFrame
```

**Never:** Use `requestAnimationFrame` for anything that depends on a CDN-loaded library.

---

## SKILL-07 · PKR — When to Call `pkAttach()`

**Bug that taught this:** v24-v28 — dropdown selects in Goals and Pro screens would open native Android dialogs (with invisible text in dark mode) instead of the custom PKR bottom sheet.

**Root cause:** `pkAttach()` ran once at init. Later-rendered selects (from `renderGoals()`, `rebuildDropdowns()`, `sw('pro')`) had no PKR listeners.

**Rule:** Call `pkAttach()` after every function that adds selects or date inputs to the DOM:

```javascript
// After renderGoals() — goal topup date inputs
renderGoals(); pkAttach();

// After rebuildDropdowns() — member/category pickers
rebuildDropdowns(); pkAttach();

// After sw('pro') — currency selects
// ALSO clear pkDone first since options were rebuilt:
document.querySelectorAll('#s-pro select').forEach(el=>delete el.dataset.pkDone);
pkAttach();
```

**`pkDone` clearing:** If `updateCurrencyFormats()` rebuilds select options, the select already has `pkDone='1'` from a previous `pkAttach()`. New options won't be seen. Always clear `pkDone` on rebuilt selects before re-attaching.

---

## SKILL-08 · Keyboard Dismiss Before Picker

**Bug that taught this:** v25/v26 — when keyboard was open and user tapped a dropdown, keyboard and picker sheet animated simultaneously, overlapping each other.

**Root cause:** PKR's `openSel/openDate/openMonth` showed the picker immediately. On Android, keyboard dismiss takes 150-200ms to animate. The picker slides up during that animation into occupied space.

**Rule:** All three open functions must use `_dismissKeyboard()`:

```javascript
function _dismissKeyboard(fn){
  const active=document.activeElement;
  if(active&&active!==document.body&&typeof active.blur==='function'){
    active.blur();
    setTimeout(fn,180); // 180ms covers all Android keyboard animations
  } else {
    fn(); // no keyboard — open immediately
  }
}
// openSel, openDate, openMonth all wrap their body in _dismissKeyboard(()=>{...})
```

---

## SKILL-09 · Camera on Android WebView

**Bug that taught this:** v32/v33/v34 — "Take Photo" button opened Photos gallery instead of camera.

**Root cause (three layers):**
1. A single `<input capture="environment">` shared between camera and gallery buttons
2. `capture` attribute is ignored by Android WebView when the input is `display:none` and triggered via JS `.click()`
3. `import('@capacitor/camera')` failed silently because `@capacitor/camera` was not in `package.json`

**Rule — three-level fallback:**
```javascript
function ocrTakePhoto(){
  const inCap=typeof Capacitor!=='undefined'&&Capacitor.isNativePlatform?.();
  if(inCap){
    // Level 1: Capacitor.Plugins.Camera (available in Capacitor 6 core, no npm needed)
    const Cam=Capacitor.Plugins?.Camera;
    if(Cam?.getPhoto){
      Cam.getPhoto({source:'CAMERA',resultType:'dataUrl',quality:85,...})
        .then(handlePhoto).catch(e=>{ if(!cancelled(e)) _ocrFallbackInput(); });
      return;
    }
    // Level 2: npm package (if installed)
    import('@capacitor/camera').then(({Camera,...})=>Camera.getPhoto({...}))
      .catch(()=>_ocrFallbackInput());
  } else {
    _ocrFallbackInput(); // browser
  }
}

function _ocrFallbackInput(){
  // Make input briefly visible before click — WebView honours capture more reliably on visible inputs
  const el=document.getElementById('ocr-camera-input');
  el.style.position='fixed'; el.style.top='-9999px';
  el.style.opacity='0'; el.style.display='block';
  setTimeout(()=>{ el.click(); setTimeout(()=>el.style.display='none',500); },50);
}
```

**Rule — two separate inputs:**
```html
<input type="file" id="ocr-camera-input" accept="image/*" capture="environment" style="display:none">
<input type="file" id="ocr-gallery-input" accept="image/*" style="display:none">
```

---

## SKILL-10 · Safe Area Insets — Never Hardcode

**Bug that taught this:** v20-v22 — topbar, lock screen, and onboarding overlapped the status bar on all Android devices.

**Rule:** Every full-width element that anchors to the top or bottom of the screen must use `env()`:

```css
.topbar  { padding-top: calc(12px + env(safe-area-inset-top)); }
#lockScreen { padding-top: calc(24px + env(safe-area-inset-top)); }
#onboard { padding-top: env(safe-area-inset-top); }
.bottom-nav { padding-bottom: env(safe-area-inset-bottom); }
```

**Android Studio (styles.xml):**
```xml
<item name="android:statusBarColor">@android:color/transparent</item>
<item name="android:windowLightStatusBar">false</item>
<item name="android:windowIsFloating">false</item>
```

**capacitor.config.json:**
```json
"StatusBar": { "style": "DARK", "backgroundColor": "#1c1f2a", "overlaysWebView": true }
```

---

## SKILL-11 · `windowSoftInputMode` and Keyboard Behaviour

**Context:** Capacitor's default `adjustResize` shrinks the WebView when the keyboard appears, causing the page to jump and `position:fixed` elements to misalign.

**Rule:** Set `adjustNothing` in `AndroidManifest.xml`:
```xml
android:windowSoftInputMode="adjustNothing"
```
This leaves the WebView at full height. Our JS `_dismissKeyboard()` handles dismissal explicitly before any picker opens. The picker uses `position:fixed;bottom:0` so it always anchors to the real screen bottom.

---

## SKILL-12 · pkDone — The Re-Attachment Pattern

**Context:** `pkAttach()` marks processed elements with `data-pkDone='1'` to prevent double-attaching listeners. But after `updateCurrencyFormats()` rebuilds select options, the select still has `pkDone='1'` and won't get new listeners.

**Pattern for any select that gets its options rebuilt:**
```javascript
// Clear pkDone before re-attaching
parentContainer.querySelectorAll('select, input[type="date"]')
  .forEach(el => delete el.dataset.pkDone);
pkAttach(); // now re-attaches correctly
```

---

## SKILL-13 · SMS Parsing — Real Format Research

**Bug that taught this:** v27-v29 — M-Pesa sent messages and both StanChart/KCB messages all returned "Could not recognise this SMS format".

**Rule:** Always test regex patterns against real message strings in Node.js before writing them to the app. Use `node -e "..."` or a quick test script. Never assume a format — verify it.

**Confirmed real formats:**
```
M-Pesa sent:   "UDN8Y1NEHX Confirmed. Ksh110.00 sent to ENMANUEL IRANKUNDA 0791512471 on 23/4/26"
StanChart card: "Dear Client, a transaction of KES 2070.00 was made on card ending 3268 at PETES COFFEE HOUSE on 2026-04-25"
KCB transfer:  "Dear MARK WAMIRU ODUORI, Transaction Ref: 20073761919 of KES 100,000.00 from A/c 1**9516 to A/c 0100**0800 on 09/01/2026 is Completed"
```

**Lesson:** Real SMS messages differ significantly from assumed formats. StanChart uses `"transaction of KES"` not `"Credit KES"`. KCB uses `"from A/c ... to A/c"` not `"credited"`.

---

## SKILL-14 · Pro Screen Navigation — pkAttach After sw()

**Context:** The Pro screen contains `<select>` elements (currency selects). `sw('pro')` must call `pkAttach()` so the PKR engine intercepts them, otherwise the native dialog opens.

**Additionally:** `updateCurrencyFormats()` rebuilds the display-format select. This runs before `pkAttach()`. So `pkDone` must be cleared on pro selects first.

**Complete sw('pro') block:**
```javascript
if(tab==='pro'){
  applyProUI();
  updateCurrencyFormats();
  updateBackupUI();
  renderCxRateTable();
  document.querySelectorAll('#s-pro select, #s-pro input[type="date"]')
    .forEach(el=>delete el.dataset.pkDone);
  pkAttach();
}
```

---

## SKILL-15 · Validation Before Every Delivery

Run this checklist on every version before sharing with the user. If any check fails, fix it first.

```javascript
// In Node.js:
const html = fs.readFileSync('familia_vNN.html','utf8');
const js = /* extract last <script> block */;

// Syntax
assert(braces balanced);
assert(parens balanced);
assert(brackets balanced);

// DOM integrity
const ids_in_js = /* all getElementById('X') */;
const ids_in_html = /* all id="X" */;
assert(all ids_in_js exist in ids_in_html, except dynamic goal inputs);

// Function integrity
const onclick_fns = /* all onclick="fn()" */;
const defined_fns = /* all function fn() */;
assert(all onclick_fns are in defined_fns);

// Screen routing
const sw_targets = /* all sw('X') */;
const screen_ids = /* all id="s-X" */;
assert(all sw_targets have a screen_id);

// Critical rules
assert(js.includes('function fmtDate('));         // SKILL-02
assert(no screen has inline display:none);         // SKILL-03
assert(/^\d{4}-\d{2}-\d{2}$/ in normaliseSmsDate); // SKILL-04
assert('_tryDonut(attempt+1)' in js);              // SKILL-06
assert(pkAttach call count >= 3);                  // SKILL-07
assert('setTimeout(fn,180)' in _dismissKeyboard);  // SKILL-08
assert(safe area calc in topbar CSS);              // SKILL-10
assert(No duplicate IDs);
assert(storage key = 'familia_vNN');
assert(migration chain includes previous version);
```

---

## SKILL-16 · Toast Feedback Pattern

Every user action that saves data must end with a `toast()` call. Toast variants:

```javascript
toast('Message ✓');         // green — success
toast('Error message','err'); // red — failure
```

Error toasts should be descriptive: `"Free plan: max 5 members. Upgrade to Pro for unlimited."` not just `"Error"`.

When a side-effect happens (e.g. period switched after import), include it in the toast: `"Expense of KES 5,000 imported — switched to This Year to show it ✓"`.

---

## SKILL-17 · Backup System Design

The cloud backup is file-based (no cloud server). Format:

```javascript
{
  version: 'familia_vNN',  // validated on restore
  exportedAt: ISO_string,
  deviceBackup: true,
  data: state,             // complete state object
}
```

**Restore validation:**
```javascript
if(!payload.data || !payload.version?.startsWith('familia'))
  return toast('Invalid backup file','err');
```

**Selective restore** — only restore known state fields, don't blindly spread:
```javascript
state.txns = d.txns || [];
state.members = d.members || [];
// etc — never: Object.assign(state, payload.data)
```

---

## SKILL-18 · Play Store Constraints

1. **No `READ_SMS`** — requires being the default SMS app. Will be rejected.
2. **No SACCO/bank integration** — removed in v30. Open banking APIs are not available in Kenya at the required level.
3. **Camera permission** — Capacitor Camera plugin handles this via Android intent. No explicit `CAMERA` permission declaration needed in manifest.
4. **`DEV_MODE = false`** before every Play Store build. The `enforceDevMode` IIFE must wipe `devMode` and `isProPreview` from localStorage on app start when `DEV_MODE` is false.

---

_Last updated: v34 · May 2026_
