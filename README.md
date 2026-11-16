# pre-listings — Phillips Real Estate property websites

Master listings site on GitHub Pages: `https://tvhoa93942.github.io/pre-listings/`
(target custom domain: phillipsremonterey.com, once DNS is pointed).

Built by the **Listing Launch** skill.

- `index.html` — listings directory (one card per active or showcase page)
- `sale/<community>-<unit>/` — for-sale pages
- `rent/<community>-<unit>/` — rental pages (e.g. `rent/golden-oaks-1206/`)
- `communities/<community>/img|media/` — shared community photos and films, referenced by every unit page in that complex
- `cma/`, `2107-golden-oaks-buyer-cma/` — earlier CMA pages

Each listing folder holds `index.html`, `img/`, `qr.png`, `qr.svg` and the `site.json` it was built from.
Change `site.json` and rebuild rather than hand-editing numbers in the HTML.
