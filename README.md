# Connor Joyce — personal site

Static site (plain HTML + CSS, no build step) for Connor Joyce and Desired Outcome Labs.

## Pages
- `index.html` — home: who Connor is, credentials, four pillars, book, ventures, research
- `writing.html` — book, AI and behavioral science articles, published research, resources
- `speaking.html` — talks, keynote topics, workshops
- `ventures.html` — businesses; `labs.html` is the Desired Outcome Labs page
- `about.html` — story, experience, research
- `work.html` — work with me: roles, speaking, consulting
- `404.html`

Styles live in `assets/style.css`. The header and footer are repeated in each page, so change them in every file.

## Preview locally
```
python3 -m http.server 8000
```
then open http://localhost:8000.

## Deploy
GitHub Pages: Settings → Pages → Deploy from branch `main`, folder `/`. To use a custom domain, add a `CNAME` file and update DNS once the site is approved.
