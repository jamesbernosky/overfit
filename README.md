# Overfit

Open `index.html` directly in a browser. No installation or build step is required.
Alternatively, run `python3 -m http.server 8000` in this directory and visit http://localhost:8000.

## Files

- `index.html`: the introduction post link.
- `archive.html`: posts grouped by year.
- `about.html`: editable biography and contact information.
- `posts/introduction.html`: introduction title and date, with an empty body.
- `styles.css`: shared layout, dark colors, responsive and print rules.

## Editing

Blog: **Overfit**. Author: **James Bernosky**. Email: **jamesebernosky@gmail.com**.

Identity details are repeated in each HTML header, page title, and footer. Keep changes consistent across all four pages.

Write your introduction in `posts/introduction.html` at the `Write your introduction here` comment. Add its homepage excerpt separately in `index.html` when ready.

The site uses a shared dark background, responsive Georgia serif typography, left-aligned text, and a wide reading area. Edit these rules in `styles.css`. The beliefs list in About has a two-column layout that stacks on mobile; its unused content remains commented out.

No JavaScript, external fonts, dependencies, or build step is required. Print rules switch to black text on white paper.
