# Add-in icons

Drop NodeFox-branded PNG icons here. They are served from the Vite `publicDir`,
so `assets/icon-32.png` is reachable at `https://localhost:3000/icon-32.png`
(matching the URLs in `manifest.xml`).

Required sizes:

- `icon-16.png` — 16×16
- `icon-32.png` — 32×32
- `icon-80.png` — 80×80

You can derive these from `public/resources/NodeFoxMasterLogo.svg` in the main app.
Until you add them, Word shows a generic add-in icon (the add-in still works).
