# Little Useful Apps

The site is a static app portfolio with a link to the Little Useful Apps YouTube channel. GitHub Pages serves it from `main` at [littleusefulapps.com](https://littleusefulapps.com/).

## Site structure

- `index.html` contains the homepage, the Apps grid, and the Built in public section.
- `tabfair/` contains Tabfair’s product page, privacy policy, terms, early-access page, and prompt reference.
- `assets/paper.css` defines the shared palette and typography. `assets/styles.css` styles the homepage and app grid. `assets/tabfair.css` styles the Tabfair pages.
- `assets/lua-favicon-16.png` and `assets/lua-favicon-32.png` are the shared website icons.

## Add an app

1. Create a product page at `/<app-slug>/index.html`. Use the app’s own icon and product artwork on the page, and include the two shared Little Useful Apps favicon links in its head.
2. Add one `article.app-card` inside the homepage’s `.app-grid`. Use the Tabfair card as a template for the app icon, availability, name, description, product page link, and any live store or web app links. Include app-specific legal links where applicable.
3. Give the product page its own title, description, and Open Graph metadata. Check the product route and links at desktop and mobile widths.

## Preview locally

Run this from the repository root, then open [the local preview](http://127.0.0.1:8766/).

```sh
python3 -m http.server 8766 --bind 127.0.0.1
```
