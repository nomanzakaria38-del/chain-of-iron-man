# CHAIN of Ironman Gym – Website (Demo)

Static website: plain HTML, CSS and JavaScript. **No build step and no dependencies** – the folder itself is the production build.

## Structure
```
index.html        page markup
css/style.css     all styles
js/main.js        English/Urdu switch, menu, animations, form validation
assets/           logo.jpg, hero.jpg, favicon.png (cropped from the gym's Facebook page)
robots.txt        blocks search engines while this is a demo
```

## Run locally
- Quickest: double-click `index.html`.
- Local server (recommended): `npm start` (needs Node.js) or `python3 -m http.server 8000`, then open http://localhost:8000

## Deploy (only when approved by the client)
Upload the **contents of this folder** to any static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages, or cPanel `public_html`). Build command: none. Publish directory: `.` (root).

## Before going live
1. Replace placeholders with real data: trainers, membership prices (`PKR 0,000`), timings (`--:--`), facilities. Remove the SAMPLE / PLACEHOLDER tags and the yellow DEMO bar (`.demo` in index.html).
2. Remove `<meta name="robots" content="noindex, nofollow">` from index.html and delete `robots.txt` (or allow crawling).
3. Replace `assets/logo.jpg` and `assets/hero.jpg` with higher-resolution originals from the gym.
4. The registration form is a demo: it validates but sends and stores nothing. A real backend or form service is needed to collect registrations.
5. Fonts load from Google Fonts and the map from Google Maps, so an internet connection is needed for those.
