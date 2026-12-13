# vergauwen.me

Source code for the personal CV website of **Bob Vergauwen**, live at **[vergauwen.me](https://vergauwen.me)**.

## Highlights

- **Zero dependencies** — pure semantic HTML and CSS with system font fallbacks
- **Light & dark themes** — respects `prefers-color-scheme` with a persistent manual toggle
- **Print / PDF ready** — dedicated `@media print` A4 layout for clean PDF export

## Structure

- `index.html` — CV content, metadata, and theme toggle script
- `styles.css` — Responsive layout, light/dark themes, and print stylesheet
- `favicon.svg` — `BV` monogram icon
- `CNAME` — Custom domain configuration (`vergauwen.me`)
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `robots.txt` — Crawler configuration

## Local Preview

Open `index.html` directly in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

Hosted via **GitHub Pages** from the `main` branch. Pushing changes to `main` automatically updates [vergauwen.me](https://vergauwen.me).
