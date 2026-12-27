# Promotional slider layout

Inspect [index.html](index.html), [main.css](main.css), and [script.js](script.js) to review the hero and promotional banner.

## Name each social link independently of its icon

The social anchors in the advertising section contain only font-icon elements. When Font Awesome fails to load or a screen reader does not announce the icon, a link may have no usable name. In a future markup pass, give each anchor its own accessible name based on its actual destination and mark the decorative glyph appropriately. Test with keyboard focus and the accessibility inspector; this does not require changing slideshow timing.
