# Assessment Tracker

A single-page web app for tracking university assessments: a live countdown to the next deadline, an 8-week deadline runway, a month calendar, and a details panel for each assessment (brief, notes, checklist, weight, target and mark).

It runs entirely in the browser with no build step and no server. It can be installed to a phone or desktop home screen and works offline.

## Features

- Countdown band that changes colour with urgency: blue normally, amber under 7 days, red under 3 days or overdue
- 8-week runway showing every upcoming deadline
- Month calendar with deadlines colour-coded by module
- Details drawer for each assessment: module, type, due date and time, status, weight, target, mark, progress, brief, notes and checklist
- Module summary showing weight set and weighted mark so far
- Search, Upcoming/Done/All filters, delete with undo
- Backup and restore as a JSON file

## Your data

Assessments are saved in your browser's local storage on each device. Nothing is sent anywhere. That has two consequences:

- Data does not sync between devices. To move it, use **Backup → Download backup** on one device and **Restore** on the other.
- Clearing site data for the page deletes it, so download a backup now and then.

The repo ships with sample assessments only. Clear them from the banner, or restore your own backup.

## Run locally

Open `index.html` in a browser. Offline mode and installing need the page served over HTTPS, which GitHub Pages gives you.

## Deploy on GitHub Pages

1. Create a new repository on GitHub (for example `assessment-tracker`).
2. Upload every file in this folder, keeping the `icons/` folder.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, pick `main` and `/ (root)`, then save.
4. After a minute the app is live at `https://<your-username>.github.io/assessment-tracker/`.

## Install as an app

- **iPhone (Safari):** Share → Add to Home Screen
- **Android (Chrome):** menu → Install app
- **Desktop (Chrome or Edge):** the install icon in the address bar

## Updating

Edit `index.html`, then bump `VERSION` in `sw.js` (for example `at-v2`) so installed copies pick up the change.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `sw.js` | Service worker for offline use |
| `icons/` | App icons |
