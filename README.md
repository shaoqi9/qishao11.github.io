## Deploy

GitHub Pages publishes `main` to https://qishao.cc about one minute after every push.

## Files

- `index.html` — the whole site: header, Biography, Education, News, Selected Publications, Projects, Industry Experience, Selected Honors, Academic Service
- `home.css` — the only stylesheet; when it changes, bump the `home.css?v=` query in `index.html` so browsers fetch the new file
- `images/` — profile photo (`Personal.jpg`) and one cover image per paper
- `fonts/` — Source Serif 4 (roman and italic) with its license
- `about.html`, `publications.html`, `projects.html` — redirects from old addresses to sections of `index.html`
- `sitemap.xml`, `robots.txt` — for search engines

## Adding a paper

1. Put the cover image in `images/`, about 1600–2200 px wide.
2. Copy an existing `<div class="pub" id="...">` block in `index.html` and give it its own `id`, such as `mags-slam`.
3. In News, link the paper name to that id (`<a href="#mags-slam">MAGS-SLAM</a>`); arXiv, code and project links go in the entry's own links line.
4. When a paper is accepted, add it to the `application/ld+json` block in the `<head>` of `index.html`.

## Fonts

The site uses Source Serif 4 under the SIL Open Font License, kept at `fonts/Source-Serif-4-OFL.txt`.
