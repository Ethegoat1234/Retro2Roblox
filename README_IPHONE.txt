RETRO2ROBLOX v4.1 — IPHONE + DESKTOP

WHAT'S NEW
- Responsive layout for iPhone screens and touch controls.
- PWA manifest and service worker for an installable, cacheable web app.
- iPhone file-picker wording and export guidance.
- Keeps the same local-only ROM analysis and Roblox starter export features.

BEST WAY TO USE ON IPHONE
1. Put this folder on a static HTTPS website. GitHub Pages is one option; upload the CONTENTS of this folder to a repository and enable Pages.
2. Open the HTTPS website in Safari on your iPhone.
3. Tap Share, then Add to Home Screen. Open Retro2Roblox from the new Home Screen icon.
4. In ROM Import & Analysis, tap the upload area and choose a .nes file from the Files app (On My iPhone, iCloud Drive, or another Files location).
5. Generate the Roblox starter project. When Safari downloads the ZIP, open Files → Downloads to find it.

IMPORTANT IPHONE LIMITATIONS
- The software is a browser-based tool. It does not run Roblox Studio on iPhone; Roblox Studio itself is a Windows/Mac desktop application.
- iOS Safari supports local file selection and browser-side processing. Very large ROMs may be slower or exceed available memory on older devices.
- ZIP/PNG downloads are saved through Safari's download handling and can be opened in the Files app.
- The app must be served from HTTPS for the service worker/offline caching and normal Add to Home Screen web-app behavior. Opening index.html directly from a ZIP is not the recommended iPhone setup.
- ROMs are processed in the browser and are not uploaded by this app.

CONVERSION LIMITATIONS
This remains a reconstruction starter. It parses cartridge metadata, extracts raw CHR tiles when present, and creates Luau scaffolding. It does not yet reconstruct complete playable NES games, levels, palettes, sound, or game-specific CPU behavior.
