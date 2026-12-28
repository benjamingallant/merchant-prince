THE MERCHANT PRINCE — iPHONE OFFLINE APP
Build: iPhone PWA package v1

WHAT THIS IS
This is an installable Progressive Web App (PWA), the most practical self-contained app format for an iPhone when you do not have an Apple developer account or a Mac running Xcode. It runs full-screen from the iPhone Home Screen and caches its application files for offline use.

IMPORTANT iPHONE LIMITATION
Apple does not let an ordinary downloaded HTML file become a native iPhone app simply by opening it. To install an offline-capable PWA, it must first be opened once from a secure HTTPS website. After the first successful load and service-worker installation, the game shell can be opened offline from the Home Screen. No connection is needed for normal gameplay after that. A true signed native iOS app (.ipa) would require Apple's development/signing workflow and is not included here.

HOW TO PUBLISH WITHOUT NETLIFY
1. Create a free GitHub account at https://github.com/ if you do not already have one.
2. Create a PUBLIC repository named merchant-prince. Do not put personal information or campaign-save files in it.
3. Upload the contents of this folder to the repository root (index.html, manifest.webmanifest, service-worker.js, and icons folder).
4. In the repository, open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch; select branch main and folder /(root); Save.
6. Wait for GitHub Pages to publish. Your URL will resemble https://YOUR-USERNAME.github.io/merchant-prince/.
7. Open that URL in Safari on the iPhone. Wait for the game to load fully while online.
8. Tap Safari Share > Add to Home Screen. If offered, enable Open as Web App, then tap Add.
9. Launch The Merchant Prince from the new Home Screen icon. Open it once while online after installation, then test Airplane Mode.

OFFLINE AND SAVE BEHAVIOUR
- The application shell is cached by service-worker.js.
- Campaign progress is saved in the app's browser storage on that iPhone.
- The iPhone and computer do not automatically share saves.
- Use Export backup in the game to create a JSON campaign backup. Keep a copy somewhere safe. Import campaign restores it.
- Clearing Safari/website data, deleting the web app, or certain iOS storage-management actions may remove local campaign data. Export backups regularly.
- Updates to the game require an internet connection to fetch the new version. The service worker updates the cached app shell when the published files change.

CURRENT GAME SCOPE
A playable early prototype: founding choices, monthly turns, merchandise ordering and pricing, staffing, basic borrowing/repayment, historical event decisions, company archive, local autosave, and JSON import/export. The economics and historical events are simplified. It is not yet a full simulation of 1875–2026, multi-store operations, succession, or a cloud-synced product.

PACKAGE CONTENTS
index.html — game
manifest.webmanifest — install metadata
service-worker.js — offline application shell cache
icons/ — app icons
