# Bulk Log

A single-page gym and bodyweight tracker for a lean bulk. Plain HTML, CSS and JavaScript with no build step and no dependencies.

## What it does

- Logs lifts for the Push, Pull, Legs, Upper and Lower split, with automatic weight suggestions (add weight when most sets reach 8 reps).
- Weight pickers that match the equipment: cable/pin stacks, dumbbells (per hand) and plate-loaded machines (plates per side).
- Settings tab: rename any exercise, switch it between cable stack, dumbbell, plate-loaded or plain kg, and set custom targets and jump sizes. Logged history stays attached to the exercise.
- Bodyweight, calories and macros, weekly summary, records and volume charts.
- Export all data as tab-separated text and import it again.

## Updates

This repository is the permanent home of the app, at `https://rossbolton2005-boop.github.io/bulk-log-v.4/`. Changes are pushed here directly and GitHub Pages republishes them within a couple of minutes.

`version.json` holds the current version, and `index.html` has the same value in `APP_VERSION`. When the two differ (an older copy is open or cached), the app shows a "New version available" bar; tapping **Update** reloads the latest version. Bump both values together on every change.

Your logged data lives in the browser's local storage under `bulklog.v1`, which code updates do not touch.

## Where your data is stored

When this page is hosted on GitHub Pages it stores everything in the **browser's local storage** on the device you use. Nothing is sent anywhere.

- Data does not sync between phone and laptop.
- Clearing site data for the page deletes your log.
- To move data between devices or take a backup, use **Copy all data** at the bottom of the page and **Import** on the other device. Targets, jump sizes, exercise edits and exercise order are not part of the export and need setting again.

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `bulk-log`. Public is fine because the page holds no personal data.
2. Upload `index.html`, `README.md` and `.nojekyll` to the root of the repository (Add file, then Upload files, then Commit changes).
3. Open the repository's **Settings**, then **Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then save.
5. After a minute or two the page is live at `https://<your-username>.github.io/bulk-log/`.

On an iPhone, open that address in Safari and use Share, then **Add to Home Screen** to get an app icon.

## Changing the exercises

Open the **Settings** tab, tap a lift and use the **Exercise name** and **Equipment** fields. The built-in list lives in the `EX` object near the top of the script in `index.html` if you would rather edit the code.
