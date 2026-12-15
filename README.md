# Session 15 — Madrasty school clinic rebuilt with the Bootstrap grid

Session 15: rebuild the school clinic design (t1) using the Bootstrap 6 grid.

## What the page does

The same school clinic page as Session 13, rebuilt on Bootstrap: rows and columns replace the hand-written flex layout, cards come from the Bootstrap component set, and the page keeps its responsive behaviour down to phone width.

## Screenshot

![Session 15 page](screenshot.jpg)

## Tech used

HTML5, Bootstrap 6.0.0-alpha.2 (local CSS and JS bundle), custom CSS, local fonts and images.

## How to open it

Open `index.html` in any modern browser. Nothing to install and no build step.
The Bootstrap stylesheets and scripts are kept inside the repository, so the page also works offline.
Some sessions need an HTTP server instead of a double click (the Bootstrap JavaScript is an ES module, which browsers block on `file://`); in that case run `python3 -m http.server` in the folder and open `http://localhost:8000`.

## File structure

```
index.html — page markup
css/bootstrap.min.css — Bootstrap 6 stylesheet
css/style.css — my own styles
js/bootstrap.bundle.min.js — Bootstrap 6 JS bundle
img/ — icons and photographs
fonts/ — web fonts used by the design
NOTES.pdf — written notes for the session
OUTPUT.pdf — rendered output
```

## Notes

Written as part of the Creativa Front-End course, Bootstrap track.
