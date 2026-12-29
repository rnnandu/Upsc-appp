# UPSC CSE + KPSC KAS Mnemonic Target Tracker

Static, zero-backend target-based study app covering **18,886 mnemonics** across **125 topic sheets** and **13 subjects** — ready to host free on **GitHub Pages**.

## Deploy on GitHub Pages in 3 Steps
1. Create a new public GitHub repository (for example, `upsc-kas-tracker`).
2. Unzip `upsc-kas-tracker-github.zip` and upload all files (`index.html`, `.nojekyll`, `README.md`, and the `data/` folder) to the root of your repository's `main` branch.
3. Open **Settings → Pages → Build and deployment**, set **Source** to `Deploy from a branch`, choose `main` and `/ (root)`, then click **Save**. Your live site will appear at `https://<your-username>.github.io/upsc-kas-tracker/` in ~1 minute.

## Features
- **Target-Based Tracking:** Exam countdown, required daily pace calculation, daily target progress bar, and streak counter.
- **Subject & Sheet Drill-Down:** Visual Chart.js breakdown across all 13 subjects and 125 topic sheets with custom per-subject targets.
- **Active Recall Flashcards & List View:** Instant search, Karnataka (KAS) filter, keyboard shortcuts (`Space` reveal, `1` Needs Revision, `2` Mastered, `←`/`→` navigate).
- **Portable Sync:** Auto-saves in `localStorage` with one-click JSON Export/Import to sync between phone and laptop.
