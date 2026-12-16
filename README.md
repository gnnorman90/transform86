# Transform86 — Version 3

A mobile-first fitness tracker PWA for iPhone.

## Features
- Daily dashboard with date selection, calorie progress ring, protein/carbohydrate/fat/fibre tracking, steps, weight, water and sleep.
- Up to five manually entered meals per day. Meal totals update the dashboard immediately.
- Protein target: 160g/day. Step target: 12,000/day. Calorie planning target: 2,000 kcal/day.
- Weekly Monday–Sunday weight averages, comparison with the previous Monday–Sunday period, and kg / percentage change.
- Daily check-ins, training log, body measurements, JSON backup/restore and CSV export.
- Local browser storage and offline caching.
- Apple Health step import via an iPhone Shortcut. The web app cannot access HealthKit directly; the Shortcut reads the user's step samples with permission and opens the app with a date and step-count URL parameter.

## Publish on GitHub Pages
Upload the contents of this folder to the root of the repository and commit the changes. GitHub Pages should be configured to deploy from `main` and `/(root)`.

## Important data note
Data is stored locally in the browser on the device. It is not synced to a server. Export a JSON backup regularly. The app retains the existing localStorage key `transform86-v1` to preserve existing entries. Existing manually entered daily calorie/protein values remain visible as legacy daily totals; new meal entries are stored individually.

## Apple Health steps shortcut
Create an iPhone Shortcut:
1. Add `Find Health Samples`; set Type to `Steps` and filter Start Date to `is today`.
2. Add `Calculate Statistics` and choose `Sum`.
3. Add a `Text` action containing `https://gnnorman90.github.io/transform86/?steps=` followed by the Statistics variable, then `&date=` followed by the current date formatted `yyyy-MM-dd`.
4. Add `Open URLs` and pass the Text result.
5. Run once and approve Health access. A daily personal automation can run this shortcut at a chosen time.

The app imports the step total when opened with `?steps=TOTAL&date=YYYY-MM-DD`. This integration is a user-triggered/automated Shortcut hand-off, not a direct live HealthKit connection.
