# dedealan.github.io

Personal portfolio of **Dede Alan** — Senior Web Developer & Software Engineer at
[Solusi Rekan Pintar](https://rekanpintar.id).

Static site, no build step, no dependencies:

- `index.html` — one-page portfolio (hero, about, expertise, selected projects, contact)
- `assets/styles.css` — design tokens + dark/light themes, responsive layout
- `assets/app.js` — theme toggle, mobile nav, scroll reveal, active section
- `404.html` — GitHub Pages not-found page
- `.nojekyll` — serve files as-is (no Jekyll)

Served by GitHub Pages from the `main` branch root: <https://dedealan.github.io>

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```
