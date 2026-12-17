QUIZBOOK — DESKTOP + MOBILE

Before anything: open your original Quizbook in its usual browser, use ••• > Save backup, and retain that JSON privately. A new address or file path has separate browser storage.

DESKTOP
Extract all files into one folder. Open index.html as usual for local use; the desktop layout and keyboard shortcuts are retained. A local file cannot register the offline service worker or be installed as a PWA. For desktop installation, use the hosted address below. Restore your original full backup once from ••• > Restore backup.

HOST ON GITHUB PAGES (free public repository)
1. Create a public repository called quizbook on GitHub.
2. Upload index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png and README.txt directly into its root (not a nested folder). Commit changes.
3. Settings > Pages > Build and deployment > Source: Deploy from a branch. Select main and /(root), then Save. Open the published HTTPS address when it becomes available.
4. Never upload your personal backups, question banks, or review exports to the public repository. Only the app files belong there.

PHONE
Open the published site in Safari on iPhone (Share > Add to Home Screen; choose Open as Web App if shown) or Chrome on Android (menu > Install app or Add to Home screen). Launch the app from the home screen while online first so its files can be cached. On that installed app, use ••• > Restore backup and choose your full JSON. Test offline by enabling airplane mode and reopening it. Browser storage can still be cleared by the OS/browser; keep backups.

TRANSFER PROGRESS
Save backup on one device and transfer the JSON privately using your preferred file sharing method. On the other device, use Restore backup to replace the bank and resume the saved round, or Merge backup to combine banks while keeping the current round. Merging matches exact quiz title, topic, question, choices and answer. Different versions or choice orders remain separate questions. Matching notes are combined, and a star on either device is preserved (un-starring and deleting notes do not sync). New attempts have unique IDs and are deduplicated on repeat merges. Older backups store aggregate counts only: merge keeps the larger legacy count instead of adding potentially overlapping counts; independent older attempts can be undercounted. For older last-answer conflicts, choose the incoming preference in Settings if appropriate. There is no automatic cloud sync. The Export review file is not a full backup.

No backend, accounts, analytics or external dependencies are included. The app files are public if hosted in a public repo, but personal data is stored locally in IndexedDB. Existing full backups and quiz JSON files are supported. Tested JavaScript syntax, import validation for the four prior sets and merge logic; live browser testing was blocked by the execution environment. Test on your phone before relying on it offline.
