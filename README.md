# Promotional slider layout

Source: [index.html](index.html) · [main.css](main.css) · [script.js](script.js).

## Hero backdrop and slideshow have independent asset sources

`#hero` sets a CSS background to `hero-image.jpg`, but that filename is absent from this repository's checked-in tree. The four actual slide images are separate remote image elements. If the hero looks blank, inspect the stylesheet background request separately from the currently visible slide; a missing background file does not by itself prove that the slideshow is broken. Use an original or appropriately licensed local backdrop when packaging a self-contained version. No external imagery was downloaded or tested for this documentation note.
