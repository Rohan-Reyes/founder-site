# Founder site

Source for [founder.aten-systems.site](https://founder.aten-systems.site), my portfolio.

Plain HTML and CSS with no JavaScript and no build step. Animations use CSS scroll timelines and turn off for visitors who prefer reduced motion.

- `index.html`, `site.css`: the site
- `cv.html`: source for the CV; print it to `Eros-Rohan-Torres-CV.pdf` at A4
- `nginx-founder.conf`: web server config

## Preview

    python -m http.server 8000

## Deploy

Copy the site files to the web root. When `site.css` changes, raise the `?v=` number in `index.html` so browsers load the new version.
