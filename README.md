# CEYORA — Explore Sri Lanka

A static, informational travel website. No booking, payments, accounts or paid API keys.

## Files
- index.html: page layout
- css/style.css: responsive styling
- js/app.js: search, filters, guides, favorites, language interface, map
- data/destinations.json: destination records
- data/landscape.svg: original illustrative hero artwork

## Publish free on GitHub Pages
1. Create a GitHub account and a public repository named `ceyora`.
2. Upload the contents of this folder (index.html must be at the repository root). Preserve the css, js and data folders.
3. Open Settings > Pages. Under Build and deployment choose Deploy from a branch.
4. Select main and / (root), then Save.
5. Wait for deployment and open the URL displayed in Pages settings, typically https://USERNAME.github.io/ceyora/ .

## Local preview
Run `python -m http.server 8000` in this folder and open http://localhost:8000 . Opening index.html directly with file:// will not load the JSON.

## Notes
The language selector translates the interface; destination descriptions and guides remain in English. Favorites and theme are stored in the browser. The map loads Leaflet and OpenStreetMap tiles from external services only when requested; internet access is required. Map coordinates are approximate. Seasons are general suggestions, not guarantees. Check current conditions, access and official travel advice before travel. The illustrations are original, not destination photographs. To add photos, use properly licensed images and provide required attribution. Review content and emergency information before publishing. The site is not an official government tourism website.
