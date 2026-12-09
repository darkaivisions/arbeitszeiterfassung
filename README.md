# Time Tracking (Arbeitszeiterfassung)

🇬🇧 English · 🇩🇪 [Deutsche Version](README.de.md)

> **Two repositories:** this private one holds the single-file app, documentation and screenshots. The public repository [`arbeitszeiterfassung-web`](https://github.com/darkaivisions/arbeitszeiterfassung-web) only serves the [web app for iPhone/iPad](https://darkaivisions.github.io/arbeitszeiterfassung-web/) via GitHub Pages. Neither contains any personal data.

**Working hours, overtime and project hours in a single HTML file.**
No installation, no server, no account. Download the file, double-click it, and start tracking.

![Dashboard](screenshots/en/dashboard-dark.png)

> All screenshots show made-up demo data.
> The app is built for **Germany**: public and school holidays of the 16 federal states, and hints based on the German Working Hours Act (ArbZG). The interface is available in **English and German**.

---

## Contents

- [Quick start](#quick-start)
- [Features](#features)
- [Screenshots](#screenshots)
- [Cloud sync between several PCs](#cloud-sync-between-several-pcs)
- [Privacy & security](#privacy--security)
- [Browsers](#browsers)
- [Calculation rules](#calculation-rules)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [FAQ](#faq)
- [License](#license)

---

## Quick start

1. **Download [`Arbeitszeiterfassung.html`](Arbeitszeiterfassung.html)** (use the “Download raw file” button) and save it somewhere permanent, e.g. `Documents`.
2. **Double-click it** to open the app in your browser. **Google Chrome** or **Microsoft Edge** are recommended.
3. The **setup assistant** guides you through federal state, weekly hours, vacation, storage location (cloud folder), an optional password and the theme.

Everything runs offline. Public holidays up to 2100 and school holidays for all federal states are built in.

**Language:** The app follows your browser language. You can switch it under *Settings → Theme → Sprache / Language*.

**Updating:** Download the new version and replace the old file **in the same place**. Your data is kept.

---

## Features

**Tracking**
- **Time clock**: clock in, take breaks (as many as you like), clock out. If you don’t record a break, the default break applies. The app warns you when the Working Hours Act requires more break time.
- **Month view** laid out like a spreadsheet: start, end and break give actual, target and balance, with weekly and monthly totals calculated automatically.
- Day types: work, vacation, sick, sick (child), public holiday, overtime reduction, off.
- **Project hours**: weekly timesheet (input `2`, `1.5`, `1:30`, `90m`), client and hour budget per project, and a check against your working time (“not yet assigned”).

**Reports**
- **Dashboard**: total balance; balance per year, month and week; vacation left; sick days; overtime and hours short per week or month.
- **Projects relative to working time**: stacked chart, shares, budget progress.
- **Year calendar** with public holidays, school holidays, vacation and sick days.
- **Export** to Excel (one sheet per month, or per project month) and as a backup file.
- **Import** of existing spreadsheets (`.ods`, `.xlsx`).

**Usability**
- **Minimal view**: just the essentials. It shows a big clock, round clock-in buttons, the expected end of your day, plus your week and balance.
- **10 themes** plus “Automatic” (follows your system’s light/dark mode), with subtle animations you can switch off.
- Collapsible sidebar that also works on phone screens.
- **Selectable federal state**: public holidays of all 16 states (2000–2100) and school holidays (updatable and editable).

**Data safety**
- Every entry is **saved instantly**. There is no save button.
- **Automatic backups** with version history. The current state is backed up before every load, import or delete.
- **Cloud sync** via your OneDrive, Dropbox, Google Drive or Nextcloud folder.
- **Encryption** (AES-256) for everything that leaves the app.

---

## Screenshots

| | |
|---|---|
| ![Dashboard light](screenshots/en/dashboard-light.png) **Dashboard** (theme “Light”) | ![Month view](screenshots/en/month.png) **Month view** (theme “Paper”) |
| ![Projects](screenshots/en/projects.png) **Project report** (theme “Ocean”) | ![Year calendar](screenshots/en/year-calendar.png) **Year calendar** (theme “Forest”) |
| ![Minimal](screenshots/en/minimal.png) **Minimal view** | ![Minimal Neon](screenshots/en/minimal-neon.png) **Minimal view** (theme “Neon”) |
| ![Setup](screenshots/en/setup.png) **Setup assistant** | ![Cloud sync](screenshots/en/cloud-sync.png) **Cloud sync** |

**All 10 themes**

![Themes](screenshots/en/themes.png)

**On a phone** (full view and minimal view)

<img src="screenshots/en/phone.png" alt="Phone view" width="520">

---

## Cloud sync between several PCs

The app **never connects to the internet by itself**. It uses the folder your cloud app already syncs:

1. Create a subfolder in your cloud folder (OneDrive, Dropbox, Google Drive, Nextcloud …), e.g. `Time tracking`.
2. In the app, go to *Settings → Cloud sync → “Choose cloud folder …”* (or use the setup assistant) and select that folder.
3. Choose the same folder on every other PC. The data is merged.

The app stores `arbeitszeit-sync.json` and a subfolder `Sicherungen/` (backups) there. Syncing is automatic: your own changes go out after a few seconds, and changes from other devices are fetched every 30 seconds.
Changes are **merged per day**, not overwritten. The app makes a backup before applying anything. If a sync would delete many entries, it asks first.

No cloud service? Choose a folder on a USB stick or a second drive instead.

---

## Privacy & security

- **Your data stays with you.** It lives in your PC’s browser and, if you choose one, in your own cloud folder. There is no server, no tracking and no advertising.
- The app only goes online when you explicitly click **“Update calendar data”** in the settings. This fetches school holidays from the [OpenHolidays API](https://www.openholidaysapi.org/).
- **Encryption (optional, recommended):** with a password, the cloud file, backup files and exports are encrypted. The app uses AES-256-GCM with PBKDF2-SHA-256 and 600,000 rounds, relying only on the browser’s Web Crypto API. Encrypted files end in `.enc`.

> ⚠ **Nobody can recover the password.** If you forget it, encrypted exports, backups and the cloud file can no longer be opened. The app only sets the password after you confirm this.

---

## Browsers

| Device / browser | App | Syncing with other devices |
|---|---|---|
| **Chrome, Edge** (Windows, Linux, Mac) | ✅ by double-click | ✅ automatically via the cloud folder |
| **Safari on Mac** | ✅ | ✅ “sync via file” (one click, see below) |
| Firefox, Brave | ✅ | ✅ “sync via file” |
| **iPhone / iPad** | ✅ via the [web app](https://darkaivisions.github.io/arbeitszeiterfassung-web/) → *Share → Add to Home Screen* | ✅ “sync via file” |

### Apple devices

- **Mac:** With Chrome or Edge everything works automatically, including **iCloud Drive**. In Finder, right-click the sync folder and choose **“Keep Downloaded”**. Otherwise macOS may move the file out of local storage. Double-clicking usually opens Safari, so prefer *right-click → Open With → Chrome*.
- **Safari on Mac:** Safari doesn’t allow permanent folder access, so it syncs via the file instead:
  1. Go to *Settings → Cloud sync → “Sync cloud file …”*.
  2. Choose `arbeitszeit-sync.json` from the cloud folder.
  3. Put the downloaded file back, replacing the old one.

  Tip: in Safari, go to Settings → General and set “File download location” to “Ask for each download”. If Safari doesn’t allow storage for a double-clicked file, the app explains what to do on start-up.
- **iPhone / iPad:** iOS opens files from the Files app only as a preview, without storage. That’s why there is a [web app](https://darkaivisions.github.io/arbeitszeiterfassung-web/): open it in Safari and choose *Share → Add to Home Screen*. It then works offline and your data stays on the device. To sync via file, use *Share → Save to Files*.
- Mac shortcuts: **⌥M** toggles the minimal view and **⌘B** toggles the sidebar.

If you don’t sync at all, your data exists **only in the browser**. Clearing browser data or switching to a new PC means losing it, so please back up regularly via *Settings → Download copy*.

---

## Calculation rules

| Day type | Target | Actual |
|---|---|---|
| Work | Weekday target (e.g. Mon–Thu 8:00, Fri 7:00), 0 on public holidays | (end − start) − break |
| Vacation, sick, sick (child), public holiday | Weekday target | = target (balance 0) |
| Overtime reduction | Weekday target | 0 (balance = −target) |
| Off (no target) | 0 | recorded time |

- Past working days without an entry are marked as “open” and don’t count.
- The current day only counts towards the balance after you clock out.
- Work on a public holiday counts entirely as overtime.
- Working Hours Act hints appear for:
  - a break under 30 min with more than 6 h of work,
  - a break under 45 min with more than 9 h of work,
  - working time over 10 h.

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Alt` + `M` (Mac: `⌥` + `M`) | Toggle minimal view |
| `Ctrl` + `B` (Mac: `⌘` + `B`) | Collapse/expand sidebar |
| `Enter` | Setup assistant: next step |
| `Enter` / arrow keys / `Tab` | Project timesheet: move to the next field |

---

## FAQ

**Where is my data stored?**
In the browser (IndexedDB) on your PC, and also in your cloud folder if you chose one.

**I have a new PC. How do I get my data?**
With cloud sync, open the file and choose the same cloud folder in the assistant. Without cloud sync, use *Download copy* on the old PC and *Load backup file …* on the new one.

**I made a typo / deleted something.**
Go to *Settings → Saving & backups* and restore any earlier state with one click.

**Can I import my old Excel/LibreOffice spreadsheet?**
Yes. Use “Import Excel/LibreOffice file” in the assistant or *Settings → Import from Excel / LibreOffice*. The app backs up the current state first. German comments such as “Urlaub” or “Krank” are recognised as day types.

**Does the app replace my employer’s official time recording?**
No. It is a personal tool. Your employer’s rules always take precedence.

---

## License

[MIT](LICENSE): free to use, modify and share, without warranty.
