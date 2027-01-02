# Promotional slider layout

## Handle an empty slide collection

In [script.js](script.js), `showSlides()` increments `sliderIndex` and then writes `slides[sliderIndex - 1].style` even when there are no `.slider-item` elements. If the slider markup is removed or loaded later, this dereferences `undefined` before the next timer is scheduled. A future implementation should return early for an empty collection; test zero, one, and four items in a local copy. The existing [index.html](index.html) contains four slides, so this is a defensive integration check, not a claim of a current runtime failure.
