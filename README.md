# Transform 86 – iPhone installable web app

## What this is
An offline-capable, installable Progressive Web App (PWA). It stores entries locally in the browser on the device. It has no account, cloud sync, or server database.

## Publish it
1. Create a GitHub account if you don't already have one.
2. Create a new repository named `transform86`.
3. Upload all files in this folder to the repository root (not the ZIP itself).
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your URL will look like `https://YOUR-USERNAME.github.io/transform86/`.
7. Open that URL in Safari on your iPhone.

GitHub Pages sites are publicly reachable. The app's personal tracking entries are not uploaded to GitHub; they remain in local browser storage. Do not put personal logs or backup JSON files in the repository.

## Add it to iPhone
In Safari, open the published URL → Share → Add to Home Screen → enable Open as Web App → Add.

## Backups
Use History & backup → Download backup (JSON) regularly. To restore on the same or a new device, open the app and choose Restore from backup. Daily logs can also be exported as CSV.

## Important limitations
- Data is stored only in the browser on that device. It does not automatically sync between devices.
- Clearing Safari website data can remove local entries; export backups regularly.
- The app is a personal tracker, not medical software.
- Follow your clinician's advice on exercise restrictions and progression.
