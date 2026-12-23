# borked.io

Personal site for Rob Wolff, styled as a status page. Served at [borked.io](https://borked.io) by GitHub Pages from the root of `master`.

- Plain HTML and inline CSS. No build step and no external requests (enforced by a CSP meta tag).
- One inline script counts the years since 2011 for "N years in", the truck's uptime since 1968, and the footer copyright year. It is allowed by its SHA-256 hash in the CSP, so if you edit it, recompute the hash or it will be blocked.
- The Cycling Uptime row (between the `bike-uptime` markers) is rewritten every Monday by a cron job on the homelab, `~/bin/borked-bike-uptime`: one bar per week for the last 52 weeks, from Intervals.icu. Green is 50+ miles, yellow is less, red is none. It pushes straight to `master`, so pull before editing.
- `.nojekyll` makes Pages serve files as-is. `CNAME` holds the custom domain.
- Photo: `assets/photo.jpg`, 400×400 sRGB JPEG with metadata stripped.
- Preview locally: `python3 -m http.server 8000`, then open http://localhost:8000/ (this simple server does not show `404.html` for missing paths; GitHub Pages does).
- Update `<lastmod>` in `sitemap.xml` when the content changes.

The old Jekyll blog is preserved at the `old-blog` tag.
