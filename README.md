# Web Code Studio

A small installable PWA for writing HTML, CSS and JavaScript with a live preview.

## Files
- `index.html` — app UI and editor
- `manifest.json` — install name, display mode and icon
- `sw.js` — offline app shell cache
- `icon.svg` — app icon

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload all four files to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose `main` and `/ (root)`, then Save.
6. Open the published HTTPS URL in Chrome.

## Install on Android Chrome
Open the published URL, tap Chrome's three-dot menu, then choose **Install app** or **Add to Home screen**.

## Notes
- The editor automatically saves code in this browser's local storage.
- The live preview runs in a sandboxed iframe. It is a convenient practice editor, not a full IDE.
- PWA installation and offline caching require HTTPS (GitHub Pages provides HTTPS).
