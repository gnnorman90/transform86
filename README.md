# Transform86 — Design Edition (V6)

A warm, premium fitness-tracking PWA designed primarily for iPhone Safari and Add to Home Screen.

## Included
- Overview with combined forest-green nutrition card, weight and steps quick-entry cards, training/mobility shortcuts and compact Monday–Sunday summary.
- Direct weight and step editing using bottom sheets.
- Nutrition logging with calories, protein, carbs and fat; maximum five meals per day.
- Training history with set/reps/load logging and Programme A / Programme B document slots.
- Mobility routine checklist with user-added exercises.
- Measurements, progress photos and side-by-side photo comparison.
- Weekly reporting, weight trend chart and indicative projection.
- Alcohol calendar/logging, JSON backup/restore and CSV export.
- Local storage; no account or cloud sync.

## Start fresh
This V6 package is intended as a fresh launch. It uses the existing `transform86-v1` browser storage key for compatibility with the earlier prototype, but the app will show an empty starting state in a fresh browser profile. If you have previously entered test data in the same browser, export a backup first or clear the app's site data if you genuinely want a blank start.

## Important notes
- Steps are entered manually. There is no Apple Health integration.
- Programme A and B document uploads are saved locally in IndexedDB. Uploading a PDF or Word file does not automatically extract its exercise list. When the trainer's routines are ready, the exercise names, order, prescribed sets and reps can be entered as saved programme templates in a subsequent update.
- Mobility starts empty and can be populated later.
- Body-fat percentage is manually entered; it is not automatically inferred from photos.
- Data is stored in this browser on this device. Export backups regularly. Clearing Safari website data can erase local records.
- The weight trend projection is indicative only and is shown after sufficient weekly averages are available.

## Install on iPhone
1. Upload the contents of this folder to the root of the GitHub Pages repository.
2. Open the published site in Safari.
3. Tap Share → Add to Home Screen.
4. Launch Transform86 from the Home Screen.

## Version
V6 — Design Edition. UI redesign based on the approved warm/premium hybrid direction.
