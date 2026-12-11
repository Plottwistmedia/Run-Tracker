# Run Tracker

An installable, offline-capable running training app: log runs, follow a week-by-week progression plan for any race distance, track PRs and predicted race times, and do runner strength work with animated diagrams. No account, no server, no tracking. All data stays in your browser.

## Publish on GitHub Pages
1. Create a new repository (for example `run-tracker`) and upload everything in this folder to the root.
2. Settings > Pages > Deploy from a branch > `main` / root.
3. Open `https://YOUR-USER.github.io/run-tracker/`.

Use a dedicated repository. Browser storage is shared by every site on `YOUR-USER.github.io`, so avoid hosting other apps that load third-party scripts there.

## Install
- **Android / Chrome / Edge:** use the install button in the Profile tab or the address bar. Long-press the icon for shortcuts (Log a run, Plan, Strength).
- **iPhone / iPad:** Safari > Share > Add to Home Screen.

True home-screen widgets are not possible for web apps; that needs a native app.

## Import health data
Web apps cannot read Apple Health or Health Connect directly, so import a file in the Log tab:
- **Apple Health:** Health app > profile picture > Export All Health Data, save the zip, then choose it in the app. Running workouts are added, and empty profile fields (age, sex, height, weight, resting heart rate) are filled. Very large exports can be slow on phones.
- **Garmin, Strava, Coros, Samsung Health, others:** export a GPX or TCX activity file and choose it in the app.

Duplicates are skipped, so re-importing is safe.

## Backups
Export and Import in the header use a JSON file. Back up regularly, because clearing browser data erases everything.

## Updating
Change the `V` version string at the top of `sw.js` whenever you publish a new `index.html`, so installed copies refresh.

## Disclaimer
General training guidance only, not medical advice. See a doctor or physiotherapist about injuries or health concerns.

## Licence
MIT. Replace YOUR NAME in `LICENSE`.
