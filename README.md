# GN FORM — Version 18

GN FORM is the renamed and rebranded edition of the Transform86 fitness-tracking PWA.

## Branding
- Product name: GN FORM
- Primary mark: approved interlocking GN monogram with FORM wordmark.
- Palette: forest green and warm cream.
- App icon and header logo use the supplied transparent PNG artwork.

## Included
- Overview with combined forest-green nutrition card, weight and steps quick-entry cards, training/mobility shortcuts and compact Monday–Sunday summary.
- Nutrition logging (maximum five meals per day).
- Training history, Programme A/B document slots and set/reps/load logging.
- Mobility checklist.
- Measurements, progress photos and photo comparison.
- Weekly reporting, weight trends and alcohol tracking.
- JSON backup/restore and CSV export.
- Offline-capable PWA shell with local browser storage.

## Data and compatibility
The app retains the existing local storage key `transform86-v1` and IndexedDB database `transform86-files` so a rebrand does not intentionally discard existing browser data. The internal storage identifiers remain unchanged; the visible app name is GN FORM.
Data remains local to this browser/device; it does not automatically sync to other devices. Export backups regularly.

## Deployment
Upload the contents of this folder to the root of the existing GitHub Pages repository, replacing the previous app files. Keep the same GitHub Pages URL. The new service-worker cache is `gn-form-v7`.

After deployment, open the app in Safari and refresh. If installed on the Home Screen, close and reopen it. iOS may retain the old Home Screen icon until the shortcut is removed and re-added; this is a platform cache behaviour.

## Version
V8 — GN FORM rebrand.


## V9 mobility update
- Built-in mobility routine: nerve flossing, hip flexor stretches, hamstring stretches, Cat–Cow, glute stretches, ankle dorsiflexion, inward ankle inversion and outward ankle inversion.
- Two sets per side for unilateral exercises; Cat–Cow has two sets.
- Each exercise can be logged by reps or time, set by set.
- Mobility logs are saved in the existing local browser data store.


## V10 update
- Workout A and Workout B buttons now swap selected/unselected colours when tapped: selected is dark forest green; unselected is light green.
- The full eight-exercise mobility routine is included in the Training screen, with two sets per side (Cat–Cow: two sets total) and reps/time logging.

## V12 training screen update
- Strength exercise forms and the mobility routine are hidden until the user selects Workout A, Workout B or Mobility.
- Workout selector labels are simplified to Workout A and Workout B; weekday labels are removed.
- The selected routine button uses dark forest green; inactive choices use light green.
- Cardio logging and training history remain visible independently of the selected routine.
- Existing local storage key remains `transform86-v1`.
- Service-worker cache updated to `gn-form-v12`.

## Version
V12 — compact training routine selection.


## V14 interface update
Strength, Mobility and Cardio now use matching selector cards with prominent action buttons and date fields. Workout A/B, Mobility and Cardio forms expand only when selected. The Mobility button turns forest green when the day's full routine is logged.


## V16 changes
- Removed the redundant Workout dropdown; Workout A/B buttons are the only strength selector.
- Standardised the Strength, Mobility and Cardio sections: selector button(s), date field, then collapsed logging form.
- Cardio remains collapsed until its Cardio button is tapped.
- Mobility remains collapsed until its Mobility button is tapped.


V16 visual refinements: compact routine buttons and iOS date-field sizing/alignment fixes.
