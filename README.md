# Lift Log — Weekly Workout Tracker

A lightweight, mobile-first workout checklist/PWA. No framework or build step required.

## Run locally
Open `index.html` in a browser. For offline/PWA features, serve the folder over localhost or HTTPS.

## Deploy to Vercel
1. Create a new GitHub repository and upload all files in this folder.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Framework Preset: **Other**. Build Command: leave blank. Output Directory: `.` (or leave default if detected).
4. Deploy. Vercel will provide your live HTTPS URL.

You can also use Vercel CLI from this folder: `vercel` and follow the prompts.

## Add to your phone
Open the deployed HTTPS URL in Chrome on Android → menu (⋮) → **Add to Home screen** or **Install app**.

## Data and privacy
Set checkmarks are stored in local browser storage on that device. They are not synced between devices and may be cleared if browser site data is removed. No account or analytics are used.

## Customize
Edit the `workouts` array in `index.html` to change exercises, sets, reps, or day labels.
