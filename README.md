# muhammadhamdi19.github.io

My personal site: one page, plain HTML, CSS and a few lines of JavaScript. No build step, no framework, no dependencies.

## Structure

```
index.html                      the whole page
styles.css                      all styling (light and dark themes)
script.js                       sets the footer year; the page works without it
favicon.svg                     the monogram icon
inter.woff2                     Inter typeface, self-hosted so the page loads no third-party requests
Muhammad-Hamdi-Bakr-CV.pdf      the CV linked from the page
```

## Editing

- Text lives in `index.html`. Each project is an `<article class="card">` block: name in `<h3>`, description in `.card-desc`, tech in the `.tags` list, links in `.card-links`.
- Colours, spacing and type are CSS custom properties at the top of `styles.css`. The dark theme is the `prefers-color-scheme: dark` block in the same place.
- Replace `Muhammad-Hamdi-Bakr-CV.pdf` with a new CV of the same file name and the download links keep working.

## Preview locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Deploying

The site is served by GitHub Pages from the `main` branch of this repository. Push to `main` and the change is live at https://muhammadhamdi19.github.io/ in about a minute.
