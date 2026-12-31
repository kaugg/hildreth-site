# hildreth.io

Business card site for Kemble and Joe Hildreth. Plain HTML and CSS, no build step.

- `index.html`: hildreth.io, served by GitHub Pages from `main`
- `kemble/`, `joe/`: the cards for kemble.hildreth.io and joe.hildreth.io
- `assets/`: styles, font, portraits, contact files and link previews
- `assets/work/`: portfolio thumbnails, 960 by 640 WebP. The same six tiles appear on all three pages, so change each one in three places
- `privacy.html`: privacy policy. Keep it at this address, because the Mission Control Google sign-in points to it.
- `render.yaml`: serves each card on its own subdomain through Render, updated on every push to `main`
