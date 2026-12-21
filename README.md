# hw-28-09-23

## Check which Font Awesome stylesheet supplies icons

[index.html](index.html) links Font Awesome 6.4.2, while [main.css](main.css) also contains an import for 5.15.3. When replacing a glyph, check which stylesheet rules are actually applied in DevTools before assuming the selected icon family or version is available.
