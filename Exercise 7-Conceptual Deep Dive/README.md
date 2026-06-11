# Exercise 7: Conceptual Deep Dive

1. If HTML is the walls, floors, and framework of a house, and CSS is the paint, furniture, and curtains, then trying to build a house using only CSS would be like trying to paint and decorate nothing. There’s no structure to attach the paint to, no room to place furniture. In web terms, CSS has nothing to style without HTML elements. So it’s impossible – CSS alone can’t create content, only change how existing content looks.

2. Changing a button color across 500+ pages is a nightmare with inline CSS (edit every page, risk missing some, inconsistent UI, lost conversions). With external CSS, one line change updates all pages instantly, reliably.

3. Because a class selector (.highlight) is more specific than an element selector (p). Even though the p rule comes first, the class wins because CSS gives higher priority to more precise selectors.

4. - Hex – Super compact; design tools export it by default. Great for quick copy/paste.

- RGB – Easy to understand color mixing (0–255). Clean support for opacity with rgba().

- HSL – Human‑friendly: adjust lightness or hue easily. Perfect for creating color variations (e.g., button hover states).

- Named colors – No memorization needed for common colors. Ideal for quick prototyping or teaching beginners.
