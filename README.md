# Transform86 Version 4

A mobile-first personal fitness tracker published as a static GitHub Pages PWA.

## Version 4 additions
- Monday–Sunday weekly weight averages, weekly change in kg and percentage.
- Weekly nutrition, step, training and alcohol summaries with data-based coaching observations.
- Five-meal daily limit with calories, protein, carbohydrate, fat and fibre totals.
- Detailed exercise logging (sets, reps, load) and comparison with previous logged loads.
- Body measurements and locally stored, resized progress photos.
- Alcohol-free streak and weekly drink count.
- Apple Health step import through an iPhone Shortcut URL.
- JSON backup/restore and daily CSV export.

## Update existing GitHub Pages repository
1. Export a JSON backup from the current app before updating.
2. Extract this ZIP.
3. In the repository root, upload and replace `index.html`, `app.js`, `style.css`, and `sw.js`.
4. Commit the changes. Keep `manifest.webmanifest` and the two icons already in the repository (they are also included in this package).
5. Open the site in Safari and refresh. If the old version remains, close the tab, reopen the site, and refresh again. The service worker cache name is bumped to v4.

## Data compatibility and privacy
- Uses the existing `localStorage` key `transform86-v1` to preserve existing entries.
- Data, including compressed progress photos, stays in this browser on this device. There is no account, server database, or cloud synchronisation in this static version.
- Export JSON backups regularly. Keep backups private; they may contain body measurements and personal progress photos.
- Do not commit personal exports or backups to the public GitHub repository.

## Apple Health
A web app hosted on GitHub Pages cannot access HealthKit directly. To import steps, create an iPhone Shortcut that sums today's Health Samples of type Steps and opens:
`https://gnnorman90.github.io/transform86/?steps=STEP_TOTAL&date=YYYY-MM-DD`
The app imports the value for that date. Shortcuts/automation behaviour and permissions are controlled by iOS.

## Targets
- Calories: 2,000 kcal/day (planning value, adjustable in a future release)
- Protein: 160g/day
- Steps: 12,000/day
- Sleep: 8 hours/day
- Water: 2.5 litres/day
