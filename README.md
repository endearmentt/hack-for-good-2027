# Hack for Good 2027 — web preview

Built from the Figma file "blueprint hackathon website" (page "marketing 1 (illustration)", frame "home", 1512 × 6177).

How it's put together:
- Everything is positioned in Figma pixels inside `.page` (1512px wide). A small script sets CSS `zoom` so the page scales to the window width, like the Figma prototype.
- `assets/hero-bg.jpg` is the flattened illustration (sky, meadow, stickers, HACK 4 GOOD title, About card background, grey placeholder box). Text, nav, button, sponsors, FAQ and footer are real HTML/CSS.
- FAQ items are generated from the `faqs` array in the script at the bottom of `index.html`.
- Fonts: Poor Story, Open Sans, Inter (Google Fonts); SF Pro via system font; Helvetica Neue via local font.

Known placeholders: FAQ answers 3–5, sponsor logos box, grey box in the meadow, "Team" link has no section yet. Not a mobile layout yet.
