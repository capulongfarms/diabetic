# Diabetic Records Tracker


A personal health records dashboard for managing diabetic and medical data, with support for tracking a second person (spouse/family member). Hosted on GitHub Pages and powered by Firebase Firestore with localStorage fallback.

## Features

- **Daily Readings** — Log glucose levels, blood pressure, weight, meals, and medications
- **Lab Tests** — Track test sessions with multiple criteria results
- **Charts & Trends** — Visualize glucose, BP, and weight by day, month, or year
- **Diet Analysis** — Rank meals by glucose impact with best/worst lists
- **Spouse Tracking** — Separate treatment periods and visit records
- **Data Export** — CSV and full Excel workbook export; JSON backup/restore
- **Sign-in** — Firebase Authentication (email and password); Firestore Security Rules accept only the owner's account
- **PIN Protection** — SHA-256 hashed PIN (min 4 digits) required on every write; 5 failed attempts triggers a 60-second lockout
- **Offline Support** — detects when offline on load and falls back to locally cached data automatically

## Storage

Uses Firebase Firestore as the single source of truth with a write-through local cache. Every successful Firebase read syncs to localStorage, and every write goes to localStorage first then Firebase — so data is never lost even when offline. If Firebase is unreachable, the app falls back to the locally cached data and shows a warning. Firestore Security Rules accept only the owner's signed-in account; everything else is denied.

## Usage

Open the live app at **https://capulongfarms.github.io/diabetic/** or run `index.html` directly in a browser. Sign in, then on first use set a PIN and configure your glucose/BP thresholds in **Settings**.

## Architecture

See [Diabetic_Architecture_Diagram.html](./Diabetic_Architecture_Diagram.html) for a full visual diagram of how GitHub Pages, Firebase Firestore, localStorage, and the PIN security model work together.
