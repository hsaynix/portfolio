# Hsayni Abdelaziz — Portfolio

Static portfolio website in English, French, and Arabic.

## Pages
- English: `index.html`
- Français: `fr/index.html`
- العربية: `ar/index.html`

## Structure
```text
portfolio/
├── index.html
├── fr/index.html
├── ar/index.html
├── assets/
├── robots.txt
├── sitemap.xml
├── Documentation/
├── CHANGELOG.txt
└── LICENSE-CREDITS.txt
```

## Publish on GitHub Pages

This package is configured for `https://hsaynix.github.io/portfolio/`.

1. Open the `hsaynix/portfolio` repository.
2. Upload the **contents of this folder** to the repository root. `index.html` must be at the root.
3. Commit to the branch configured in **Settings → Pages**.
4. Wait for GitHub Pages to finish deploying.
5. Test the English, French, and Arabic URLs.

## Publish on regular hosting

Extract this ZIP and upload its **contents** to `public_html` (or your hosting document root). The `index.html`, `assets/`, `fr/`, `ar/`, `robots.txt`, and `sitemap.xml` paths should be directly inside the document root.

If you use a different domain or URL path, update canonical, hreflang, Open Graph, Twitter, JSON-LD, `robots.txt`, and `sitemap.xml` URLs before publishing.

## Local preview

No build process or package installation is required. Run this command from the project folder:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/`.

## Implementation notes

- Existing page design, content, and interactive behavior are preserved.
- Local image and page paths remain relative, so the site works under the `/portfolio/` GitHub Pages path.
- Google Fonts are loaded externally; all project images are included locally.
