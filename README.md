# Connor Joyce — personal site

Static site (plain HTML + CSS, no build step) for Connor Joyce.

## Pages
- `index.html` — home: intro, proof strip, three claims, selected work, ideas, book, speaking, about and contact
- `work.html` — selected work, ventures, experience; `labs.html` is the Desired Outcome Labs page
- `writing.html` — book, articles, frameworks, journal publications
- `speaking.html` — keynotes, workshops, podcasts
- `about.html` — story, teaching, community, education
- `contact.html` — contact paths
- `404.html`

Styles live in `assets/style.css`. The header and footer are repeated in each page, so change them in every file.

## Preview locally
```
python3 -m http.server 8000
```
then open http://localhost:8000.

## Deploy
GitHub Pages: Settings → Pages → Deploy from branch `main`, folder `/`. To use a custom domain, add a `CNAME` file and update DNS once the site is approved.
