# SONORA — World Radio

A static, mobile-friendly world radio directory for GitHub Pages.

## Features
- Full country grid (ISO country list) with live station counts where the Radio Browser directory has entries.
- Country selection and live station search.
- Filters by genre and sorting.
- HTML audio player, favorites saved in the browser, pagination.
- Uses the community-maintained Radio Browser API; no API key required.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Upload `index.html` to the root of your SONORA repository (or replace the current `index.html` after saving a backup).
3. Commit the change.
4. In GitHub: Settings → Pages → deploy from the `main` branch, root folder.
5. Open the published Pages URL and test several stations on mobile and desktop.

## Important limitations
- The country grid contains a broad ISO country/territory list; some places will show 0 stations if the directory has no entries.
- Radio Browser is community-maintained and provided without an uptime guarantee. Station streams can go offline, geo-block, require HTTPS, or be blocked by browser/network policies.
- “Hide broken” filters stations whose latest directory check failed, but does not guarantee that a stream is playing at this exact moment.
- SONORA indexes station metadata and plays the station's own stream URL. It does not host or redistribute the broadcasts.
- The API mirrors are currently configured with two documented public servers and a fallback. For production, follow Radio Browser's server discovery guidance.

## Sources
- https://docs.radio-browser.info/
- https://api.radio-browser.info/howto
