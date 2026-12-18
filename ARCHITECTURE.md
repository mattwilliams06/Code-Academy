# Code Academy V1 — Hybrid Architecture & Setup Guide

Code Academy V1 uses the same zero-cost hybrid architecture as your macro tracker app:

- **Frontend (`frontend/index.html`)**: Single self-contained static HTTPS page (Tailwind CSS + Pyodide `0.26.1` WebAssembly) running real Python, NumPy, Pandas, and optional Matplotlib directly in the browser with **zero AI autocomplete**.
- **Backend (`backend/Code.gs`)**: Google Apps Script Web App connected to a Google Sheet for cross-device sync, protected by a shared `APP_PASSPHRASE` in Script Properties.
- **Storage**: Google Sheet tabs — `Progress`, `LessonAttempts`, `Curriculum`, and `Settings`.
- **Offline / Immediate Start**: Built-in **Local Demo Mode** persists drafts, streaks, completion status, and spaced-repetition schedules in `localStorage` until you connect your Sheet.

---

## 1. Create the Google Sheet & Deploy `Code.gs`

1. Create a new Google Sheet (e.g., `Code Academy Progress`).
2. Open **Extensions → Apps Script**.
3. Delete the placeholder `myFunction` and paste the full contents of `backend/Code.gs`.
4. Go to **Project Settings (gear icon) → Script Properties** and add:
   - `APP_PASSPHRASE`: a strong shared passphrase (e.g., generated password).
   - *(Optional)* `SPREADSHEET_ID`: only needed if the script is standalone rather than bound to the Sheet.
5. In the Apps Script editor dropdown, select `setupSheets` and click **Run** once to grant permissions and create the `Progress`, `LessonAttempts`, `Curriculum`, and `Settings` tabs with headers.
6. Click **Deploy → New deployment**:
   - Type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone** (requests are still gated by `APP_PASSPHRASE` on every `GET`/`POST`).
7. Copy the deployed `https://script.google.com/macros/s/.../exec` URL.

> **Why `text/plain` POST?** Browsers trigger CORS preflight `OPTIONS` requests for `application/json`, which Google Apps Script Web Apps do not respond to. Sending JSON with `Content-Type: text/plain;charset=utf-8` bypasses the preflight cleanly while still parsing strictly via `JSON.parse(e.postData.contents)`.

---

## 2. Host `frontend/index.html` on Static HTTPS

Pick any static HTTPS host:

- **GitHub Pages**: Push `frontend/index.html` to a repo (at root as `index.html` or under `/docs`), enable **Settings → Pages → Deploy from branch**.
- **Cloudflare Pages**: Connect the repo or drag-and-drop the `frontend/` folder in the Pages dashboard.
- **Netlify**: Drag-and-drop the `frontend/` folder onto Netlify Drop, or connect the Git repo with no build command and publish directory `frontend`.

### Connect Sync Settings
1. Open the deployed HTTPS URL.
2. Click **Local Demo** (top right) to open **Google Sheet Sync Settings**.
3. Paste your Apps Script Web App URL and `APP_PASSPHRASE`.
4. Click **Save & Test** (runs a `ping` health check), then **Sync Now** to merge any existing local progress into the Sheet.

---

## 3. Curriculum & How to Expand Tracks 2–6

- **Track 1 — Pandas & Data Wrangling** (10/10 lessons active & verified):
  1. Indexing, Filtering & `loc`/`iloc` Without SettingWithCopyWarning (`Core`, 15m)
  2. Handling Missing Data & Null-Safe Expressions (`Core`, 15m)
  3. `groupby`: `agg`, `transform`, and `filter` (`Intermediate`, 20m)
  4. Merges, Joins & Detecting Duplicate/Cardinality Traps (`Intermediate`, 20m)
  5. Reshaping: `melt`, `pivot_table` & Wide-to-Long Tidying (`Intermediate`, 20m)
  6. String & Datetime Parsing for Messy Event Logs (`Intermediate`, 20m)
  7. Time-Series: Resampling, Rolling Windows & Lag Features (`Advanced`, 25m)
  8. Vectorization vs. `apply()` & Method Chaining (`Advanced`, 25m)
  9. Window Functions, Ranking & Deduplicating Latest Records (`Interview`, 25m)
  10. Cohort Retention & Feature Engineering Pipeline (`Interview`, 30m)

- **Tracks 2–6 (Roadmap Placeholders)**:
  - Track 2: Core Python & Algorithmic Patterns
  - Track 3: Data Visualization
  - Track 4: Probability & Statistical Modeling
  - Track 5: Classical ML & scikit-learn
  - Track 6: Senior DS/MLE Case & System Drills

To add a lesson later, append an object to the `LESSONS` array in `frontend/index.html` with fields:
`id`, `track`, `order`, `title`, `difficulty`, `est_minutes`, `tags`, `summary`, `prompt_md`, `setup_code`, `starter_code`, `solution_code`, `hints`, and `test_code` (defining `_run_tests()` returning a list of `{name, passed, message}` dicts).

---

## 4. Verification Summary

- All 10 Pandas reference solutions and 57 automated test assertions were executed and verified in Python (`pandas 2.2.3`, `numpy 2.1.3`).
- `frontend/index.html` passes static JS/HTML checks with zero syntax errors.
- Note: Pyodide downloads ~15–25 MB of WebAssembly packages on first Run/Check and caches them in the browser afterward. Matplotlib is loaded lazily only when a script imports `matplotlib` or `plt`.
