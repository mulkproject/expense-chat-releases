# Expense Chat 💬🧾

**Snap it. Chat it. Track it — entirely on your phone.**

Expense Chat is an offline, chat-style expense & income tracker for Android.
Attach a receipt or payslip photo — or scan one with the built-in camera
scanner — and an on-device agent reads it, extracts the details and files the
record. Track spending on the Dashboard, set a monthly budget, review monthly
Reports and export PDF / CSV / Image summaries.

**No cloud. No accounts. No ads. No analytics. No `INTERNET` permission.**

> This repository is for public **APK release downloads only**.

---

## ⬇️ Download

| | |
|---|---|
| **Latest APK** | [**ExpenseChat.apk**](../../releases/latest/download/ExpenseChat.apk) |
| **Version** | 1.0.0 (versionCode 1) |
| **Released** | 22 December 2026 |
| **Size** | 55.7 MB (58,362,920 bytes) |
| **Requires** | Android 8.0 or newer (API 26+) · phones, portrait |
| **Package** | `com.mulkproject.expensechat` |
| **SHA-256** | `BC094733E8809587B35AF1367DDF499E5AE69134CDF12C7E6F183EDAD0EAFA82` |

All releases: [Releases page](../../releases)

### Install steps

1. Open the download link on your Android phone and save `ExpenseChat.apk`.
2. When asked, allow your browser or file manager to **install unknown apps**
   (Settings → Apps → Special access → Install unknown apps).
3. Open the downloaded APK and tap **Install**.
4. Launch **Expense Chat**. The Camera permission is requested only when you
   open the scanner — gallery attach (📎) works without it.

**Coming from an earlier debug build?** That build used a different package ID
(`com.example.expensechat`) and signing key, so it cannot be upgraded in place.
Open it, use **⋮ → Backup data**, then install this release and choose
**⋮ → Import data** to bring your records and receipts across.

**Updating later:** install a newer release over this one *without uninstalling*
(same package + signing key). All existing records are kept.

---

## ✨ What you can do with Expense Chat

### 💬 Chat agent
- **Receipt filing** — attach a photo from the gallery (📎) or take one with
  the in-app scanner (📷); the agent replies with a receipt card (title,
  amount, category, date, description).
- **Expenses / Income mode** — a 🧾 Expenses / 💰 Income switch above the chat
  decides what an attached or scanned document gets filed as. In Income mode a
  payslip is OCR'd and filed as income (amount = gross − deductions,
  pay-period end date, employer as title).
- **On-device extraction** — ML Kit Text Recognition v2 (bundled model, works
  offline) → Gemini Nano via the ML Kit GenAI Prompt API where AICore is
  available → deterministic rules parser as a fallback on every other device.
  The chat header shows which engine is active.
- **Ask about your money**
  - `"total this month"`, `"how much did I spend on food?"`
  - `"budget"`, `"am I overspending?"`, `"should I cut back on transport?"`
  - `"show my recent expenses"`, `"biggest expense"`
  - `"income 5000 salary"`, `"salary 5000"`, `"add income 350 commission"`
  - `"delete"` (removes the last filed expense), `"help"`
  - plain chitchat — `"how are you?"`, `"thanks"`, …
- **Quick expense entry** — type a description with an amount and it is filed
  instantly: `"dinner 10usd"`, `"lunch 12.50"`, `"coffee $3.50"`,
  `"taxi 8 usd"`, `"paid 25 for petrol"`. Currency symbols/codes are
  recognised, the category is auto-detected, and questions like
  `"dinner for 2"` or `"budget"` are never filed by accident. Amounts are
  recorded in the app's selected currency (no exchange-rate conversion).

### 📷 Built-in receipt scanner (CameraX)
- Live camera preview with a document-style framing guide (corner brackets +
  dimmed area) and auto-zoom toward the receipt.
- Capture up to 2048×1536; flash is **off by default** (close-range flash
  blows out white receipt paper) with a manual torch toggle.
- **Auto-crop on capture** — receipt borders are detected on-device; if the
  detection isn't confident the photo is cropped to the guide frame's aspect
  ratio instead.
- **Confirm screen** — check the cropped receipt, then *Retake* or *Use photo*.
- **Controlled enhancement** — small images are upscaled; only low-contrast
  captures get a gentle percentile contrast stretch (well-exposed photos are
  left untouched, so no "whiteout").
- The cropped image flows straight into the OCR → extract → file pipeline.
- Gallery photos still work any time with 📎.

### 🧾 Dashboard
- **Expenses / Income sub-tabs.**
- **Summary card** — this month's spend, monthly budget progress bar (colour
  shifts as you approach/exceed the budget), remaining/over amount, all-time
  total. The Income tab shows month income, all-time income and net.
- **Month grouping** — records auto-grouped by month & year with a subtotal
  per month (e.g. *"December 2026 · 3 records — ¥47.00"*).
- **Records** — tap any record to open **Expense / Edit details**: receipt
  preview, Title, Amount, Description, Category, Date (calendar picker);
  save, delete or cancel. The receipt preview opens a full-screen viewer with
  the record's details overlaid.
  - Titles are always stored and shown in **UPPERCASE** (every entry path,
    including OCR and existing records, is normalised).
  - Descriptions auto-capitalise the first letter of every word as you type
    (e.g. `new cafe` → `New Cafe`).
- **Manual entry** — "Add expense" and "💰 Add income" forms with category
  dropdowns; income categories are user-extensible ("+ New category…").
- **Multi-select delete** — long-press any record to enter selection mode
  (circular checkboxes appear), tap more to check them, *All* / *Clear*, then
  🗑 to delete after confirmation.
- **Top bar** — ☀/🌙 theme toggle and ⋮ menu: Backup data, Import data,
  ⚙ Settings.

### 💰 Income
- Built-in categories: salary, commission, other — plus your own custom ones.
- Manual "Add income" form, payslip OCR in chat, and `"income 5000 salary"`
  style text filing.
- Income entries are editable and deletable like expenses.

### 📊 Monthly Report
- Own **🧾 Expenses / 💰 Income tabs** — totals, category breakdown and
  exports all follow the visible tab.
- **Month picker** — tap the month name to jump to any month/year (months
  with data are highlighted); arrows step month by month.
- Total, budget progress, biggest record and a per-category breakdown with
  bars.
- Every record of the month grouped by day — tap one to open its receipt.
- **Exports** are generated on-device for the visible tab and month, then
  shared through the system share sheet:
  - **PDF** — detail table (# | Title | Category | Date | Amount) with a total
    row
  - **CSV** — `date,title,category,amount,currency`
  - **Image** — a styled summary-card PNG with the numbered detail table,
    sized for quick sharing

### ⚙️ Settings — currency & date format
- **Currency** — choose from every ISO currency (~160, straight from the
  Android platform); searchable by code, name or symbol. Applies across the
  app, reports, exports and new records.
- **Date format** — defaults to your phone's locale format ("Follow phone"),
  or pick dd MMM yyyy, MMM d, yyyy, dd/MM/yyyy, MM/dd/yyyy, yyyy-MM-dd. Every
  date in the app updates immediately.

### 🎨 Theme — dark / light glassmorphism
- ☀ / 🌙 toggle in the Dashboard top bar switches the whole app instantly;
  the choice is remembered.
- Dark = deep navy / green palette; Light = soft pastel gradients.
- Translucent glass cards with hairline borders floating over a gradient
  backdrop with soft radial-gradient glow accents.

### 💾 Backup & restore (phone-to-phone migration)
- **Backup data** (⋮) saves everything as a single ZIP —
  `expense-chat-backup.zip` containing `backup.json` (all records, budget,
  income categories) + `images/` (receipt and payslip photos) — wherever you
  choose (Files, Drive, USB, …).
- **Import data** on another phone merges it back, including attachments.
  Existing records are skipped, so importing twice is safe.
- Entirely offline and user-initiated — the file goes only where you put it.

### 🔒 Privacy by construction
- The manifest declares **no `INTERNET` permission** and no
  `ACCESS_NETWORK_STATE` — transitively added ones are force-removed with
  `tools:node="remove"`, so the app *cannot* send data anywhere.
- No accounts, no ads, no analytics, no tracking, no API keys.
- The only permission is **CAMERA**, requested only when you open the scanner.
- Receipt images are copied to app-private cache; records live in app-private
  Room/SQLite; preferences in private SharedPreferences.
- Gemini Nano runs in Android's AICore system service; the app itself makes
  no network calls.
- **Upgrades keep your data** — the Room database uses additive migrations and
  the budget/preferences live in SharedPreferences; installing a newer APK
  over the old one (same package and signing key) preserves all records.

### 📱 Device support
| Device | Extraction engine |
|---|---|
| Pixel / Samsung flagships with AICore | Gemini Nano (on-device LLM, multimodal) |
| Everything else, or if Nano isn't available | On-device rules parser (OCR + regex/heuristics) |

- Android 8.0+ (minSdk 26), phones in portrait.
- The scanner needs a real camera. Emulators with a fake/virtual camera (e.g.
  LDPlayer) can't capture — use 📎 gallery attach there instead.
- Interface language: English.

---

## 🔐 Verify your download

Check the APK you downloaded matches the published SHA-256 (PowerShell):

```powershell
Get-FileHash .\ExpenseChat.apk -Algorithm SHA256
# BC094733E8809587B35AF1367DDF499E5AE69134CDF12C7E6F183EDAD0EAFA82
```

The release APK is signed with the Expense Chat release key (RSA 4096):
certificate SHA-256 `6D:93:E2:40:8E:81:C1:B7:49:C5:84:0E:E7:75:9C:87:DF:D7:A5:9A:EB:23:9B:1B:A6:67:C6:73:06:E9:7E:A6`.
Future updates will be signed with the same key, so Android will accept them
as in-place updates.

---

## 💬 Feedback & issues

Found a bug or have a feature request? Open an issue on this repository:
<https://github.com/mulkproject/expense-chat-releases/issues>

When reporting a problem, please include your Android version, device model,
and (if possible) the extraction engine shown in the chat header.
