# Connor Joyce — personal site

Static site (plain HTML + CSS, no build step) for Connor Joyce and Desired Outcome Labs.

## Pages
- `index.html` — about, experience, book, recent writing, contact
- `labs.html` — Desired Outcome Labs consulting
- `speaking.html` — talks and workshops
- `writing.html` — articles and free resources
- `404.html`

Styles live in `assets/style.css`. The header and footer are repeated in each page, so change them in every file.

## Preview locally
```
python3 -m http.server 8000
```
then open http://localhost:8000.

## Deploy
GitHub Pages: Settings → Pages → Deploy from branch `main`, folder `/`. To use a custom domain, add a `CNAME` file and update DNS once the site is approved.
