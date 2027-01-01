# hildreth.io

Personal site for Kemble and Joe Hildreth. Plain HTML and CSS, no build step.

- `index.html`: hildreth.io, served by GitHub Pages from `main`
- `kemble/`, `joe/`: the personal pages for kemble.hildreth.io and joe.hildreth.io
- `assets/`: styles, font, portraits, background artwork, QR codes, contact files and link previews. Links to them end in `?v=`; raise the number on every page (and in `site.css`) when a file changes, so browsers fetch the new one.
- `404.html`, `favicon.ico`, `favicon.svg`, `robots.txt`, `sitemap.xml`: shared by all three addresses (the sitemap lives on hildreth.io only)
- `privacy.html`: privacy policy. Keep it at this address, because the Mission Control Google sign-in points to it.
- `render.yaml`: serves each page on its own subdomain through Render, updated on every push to `main`, with the cache and security headers
