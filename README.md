# Promotional slider layout

Open [index.html](index.html) to inspect the static watch-themed page.

## Why scrolling may not show a parallax effect

The `#parallax` section currently contains only a placeholder comment. [script.js](script.js) changes its `backgroundPositionY` on scroll, but [main.css](main.css) provides neither a background image nor a height for that section. A scroll handler alone cannot make an empty, zero-height panel show a background.

For a later implementation, give the panel a visible height and an authorized image, then check that its background moves independently of the hero slideshow. The current code was inspected, not changed or browser-tested.
