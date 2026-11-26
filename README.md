# Daybook — teacher planner

A personal teacher planner that runs in your browser: timetable (1- or 2-week, or a rotating day cycle) with built-in NSW public school term dates and week numbers, daily notes, daily and weekly views, lesson planning, homework tick lists, test marks and stats, room layouts you draw yourself with seating plans for each class, cover packs and tasks.

Your data is saved **only in the browser on the device you use**. Nothing is sent to GitHub or anywhere else. Anyone who opens your site sees an empty planner, not yours.

## Put it on GitHub Pages

1. Sign in at github.com and click **New repository**. Name it something like `daybook`. Choose **Public** (free GitHub Pages needs a public repository; your planner data still stays on your device).
2. On the new repository's page, click **uploading an existing file**, drag in all the files from this folder (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`, `README.md`), then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, choose the **main** branch and **/ (root)**, then click **Save**.
4. After a minute or two the page shows your address, e.g. `https://yourname.github.io/daybook/`. Open it and the setup wizard starts.

## Install it like an app

- **iPhone / iPad:** open your address in Safari → Share → **Add to Home Screen**.
- **Android, Chrome or Edge on a computer:** use **Install Daybook** in Setup, or the browser menu's *Install app*.

Once installed it works offline.

## Keep your data safe

- Clearing your browser's history or site data erases the planner. **Setup → Download backup** saves a file you can keep in OneDrive or Google Drive. Setup shows when you last backed up.
- Each device and browser has its own copy. To move to another device, download a backup on the first one and use **Restore from backup** on the other.
- On iPhone, Safari can clear data from websites you haven't opened for a few weeks. Installing it on your home screen avoids this.

## Updating the app later

If you change `index.html`, also change `VERSION` at the top of `sw.js` (e.g. `daybook-v2`) so installed copies pick up the new version. Your saved data isn't affected.

## NSW term dates

The built-in calendar covers NSW public schools (Eastern division) for 2026 and 2027, taken from education.nsw.gov.au. When the department publishes later years, add them to `NSW_RAW` near the top of the script in `index.html` (same format), or switch to "Enter my own term dates" in Setup.

## Importing your timetable from a photo

Photo import uses Claude to read the picture, so it only works in the Claude version of Daybook. Import your timetable there, use **Setup → Download backup**, then **Restore from backup** in this copy.
