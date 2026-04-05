Recovered from `C:\Users\mwstr\Downloads\PrintScale.exe` on 2026-04-05.

What was recovered:
- `index.html`: main app UI, styles, and nearly all app logic
- `main.js`: Electron window bootstrap
- `package.json`: packaged app metadata
- `jszip.min.js` and `jspdf.umd.min.js`: bundled client-side libraries
- `icon.ico`: app icon

What this means:
- This is a packaged Electron app, not raw machine-code only.
- The recovered code is close to the shipped source bundle.
- The main print-scale and tiling logic is embedded directly in `index.html`.

Likely not recoverable from this build alone:
- Original pre-bundle repo structure
- Original git history
- Build scripts and dev dependencies that were not shipped inside `app.asar`
- Any files that existed outside the packaged app at development time
