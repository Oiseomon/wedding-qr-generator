# 📷 Wedding QR Code Generator

A fully **offline**, single-file web app for generating personalised QR codes from a guest list. Upload your Excel or CSV, map the columns, generate a unique QR code per guest, and download them all as a ZIP — no installation, no server, no internet required after the page loads.

Built as part of a wedding event tech stack alongside a [WhatsApp e-invite sender](https://github.com/Oiseomon/wedding-einvite-sender) and [QR check-in app](https://github.com/Oiseomon/checkin-app).

**Live demo:** [https://oiseomon.github.io/wedding-qr-generator](https://oiseomon.github.io/wedding-qr-generator)

---

## Features

- **Excel & CSV support** — drag-and-drop or file picker, accepts `.xlsx`, `.xls`, `.csv`
- **Smart column mapping** — auto-detects Name, Admission, and Table columns; override manually
- **Live preview** — see a sample of your guest data before generating
- **Unique QR tokens** — each guest gets a cryptographically random token (`G_XXXXXX_NNN`) that feeds directly into the check-in app
- **Bulk download** — download all QR codes as a single `.zip` file (pure JS, no library)
- **JSON export** — one click exports a `wedding_guests.json` ready to import into Firebase
- **Fully offline** — QR generation and ZIP building happen entirely in the browser
- **No install** — open `index.html` in any browser and it works

---

## How It Works

```
Upload Excel/CSV
  → Auto-detect or manually map columns (Name · Admission · Table)
  → Preview first 6 rows
  → Click "Generate QR Codes"
      → Each guest gets a unique token: G_XXXXXX_NNN
      → QR rendered to canvas (burgundy on white, 300×300px)
  → Download options:
      ├── ⬇ Download All QRs (.zip)   — all PNGs bundled
      ├── 📄 Download JSON             — Firebase-ready guest data
      └── Click individual QR          — save one at a time
```

### Token Format

```
G_XU7XC8_076
│ ││────│ │──│
│ │  6-char  3-digit
│ │  random  index
│ prefix
```

The token embedded in each QR must match the `token` field loaded into Firebase for the check-in app to recognise the guest.

### JSON Output Format

```json
[
  {
    "name": "John Doe",
    "token": "G_XU7XC8_076",
    "allowed": 1,
    "table": "5",
    "checkedIn": false,
    "checkinTime": null
  }
]
```

This is the exact format the [check-in app](https://github.com/Oiseomon/checkin-app) expects when imported into Firebase.

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Excel reading | [SheetJS](https://sheetjs.com) (CDN) |
| QR generation | [qrcode](https://github.com/soldair/node-qrcode) (embedded inline) |
| ZIP building | Pure JavaScript (no JSZip) |
| UI | Vanilla HTML/CSS/JS |
| Hosting | GitHub Pages (or any static host) |

**Why no bundler?** The whole app is one HTML file. Open it locally, share it via WhatsApp, host it on GitHub Pages — it just works anywhere.

---

## Usage

### Option A — Open locally (offline)
1. Download `index.html`
2. Open it in Chrome, Edge, or Firefox
3. Upload your guest list and generate

### Option B — Host on GitHub Pages (shareable link)
1. Fork this repo
2. Go to **Settings → Pages → Deploy from branch → main**
3. Your app is live at `https://YOUR_USERNAME.github.io/wedding-qr-generator`

---

## Spreadsheet Format

Your Excel or CSV needs at minimum one column with guest names. Everything else is optional.

| Column | Required | Notes |
|--------|----------|-------|
| Guest Name | ✅ Yes | Any column name — you pick it in the mapper |
| Admission | No | `1` = single, `2` = couple. Defaults to 1 if missing |
| Table | No | Table number or name |

**Example:**

| Guest Name | Admission | Table |
|------------|-----------|-------|
| John Doe | 1 | 5 |
| Mr and Mrs Smith | 2 | 3 |
| Chief Abuja | 1 | 1 |

Column names don't need to match exactly — the app auto-detects them and lets you remap.

---

## Uploading to GitHub

### Using GitHub Desktop

1. Open **GitHub Desktop**
2. Go to **File → Add Local Repository**
3. Browse to the folder containing `index.html` → click **Add Repository**
   - If it says "This directory does not appear to be a Git repository", click **"create a repository"** instead
4. Fill in:
   - **Name:** `wedding-qr-generator`
   - **Description:** `Offline browser app to generate QR codes from a guest list Excel file`
   - Leave **Keep this code private** unchecked if you want it public
5. Click **Create Repository**
6. Click **Publish repository** (top right)
7. Uncheck "Keep this code private" if prompted → **Publish Repository**

Your repo is now live at `https://github.com/YOUR_USERNAME/wedding-qr-generator`

---

### Using Git GUI (Windows)

1. Right-click the folder containing `index.html` → **Git GUI Here**
   *(or open Git GUI from Start menu → Repository → Create New Repository → browse to folder)*
2. Click **Stage Changed** to add all files
3. Write a commit message: `Initial commit: Wedding QR code generator`
4. Click **Commit**
5. Go to **Remote → Add** and fill in:
   - **Name:** `origin`
   - **Location:** `https://github.com/YOUR_USERNAME/wedding-qr-generator.git`
   - Click **Add**
6. First create the repo on GitHub: go to [github.com/new](https://github.com/new), name it `wedding-qr-generator`, click **Create repository**
7. Back in Git GUI: **Remote → Push** → select `origin` → **Push**

---

## Customisation

**Change the QR colour:** Find this block in `index.html` and update the hex values:
```js
QRCode.toCanvas(canvas, token, {
  width: size,
  margin: 2,
  color: { dark: '#3d0a1e', light: '#ffffff' }  // ← change these
}, ...)
```

**Add your names to the header:** Find and update:
```html
<div class="header-eyebrow">♡ &nbsp; Your Names Here &nbsp; ♡</div>
```

---

## Related Projects

This app is part of a three-piece wedding event system:

| Project | Purpose |
|---------|---------|
| **This repo** | Generate QR codes from Excel guest list |
| [wedding-einvite-sender](https://github.com/Oiseomon/wedding-einvite-sender) | Send personalised WhatsApp invites (with the QR PNGs attached) |
| [checkin-app](https://github.com/Oiseomon/checkin-app) | Scan QR codes at the venue for real-time check-in |

---

## License

MIT — free to adapt for your own events.
