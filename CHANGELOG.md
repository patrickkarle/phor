# phor.io — CHANGELOG

Reverse-chronological record of significant changes to the phor.io landing page.

## [2026-05-29] v0.3.0 — Discovery + verification polish

- Added `.nojekyll` to disable Jekyll processing (allows serving `.well-known/` paths)
- Added `llms.txt` (proposed AI-crawler discovery standard) with structured Phor overview + ASHE Protocol pointers
- Added `.well-known/security.txt` (RFC 9116) with security contact
- Added `humans.txt` (humanstxt.org)
- Added CHANGELOG.md (this file)

## [2026-05-29] v0.2.0 — Email identity update

- Updated all contact references from `patrickkarle@gmail.com` to `patrick.karle@phor.io`
- JSON-LD Person + ProfessionalService schemas updated
- 4 mailto: links updated (Continuum access, Consulting, Implementation, Advisory)
- Contact section text updated

## [2026-05-29] v0.1.1 — SEO + machine-readability pass

- Added 5 JSON-LD structured-data blocks (Organization, Person, WebSite, SoftwareApplication for ASHE, ProfessionalService)
- Expanded OpenGraph + Twitter Card meta tags
- Added `sitemap.xml`, `robots.txt`
- Added `favicon.svg`, `apple-touch-icon.svg` (SVG monogram)
- Expanded About section with target keywords used naturally
- Added "What we work on" section with H2s targeting search-query patterns
- Cross-link footer to ASHE spec + GitHub + site source

## [2026-05-29] v0.1.0 — Initial publication

- Single-page static landing site
- PHOR mark + tagline + About / Products / Services / Contact / etymology footer
- IBM Plex Sans typography
- Mobile-responsive (no JavaScript dependency)
- CNAME file for `phor.io` custom domain on GitHub Pages
- Apache 2.0 implied via source-available

## License

Source available at https://github.com/patrickkarle/phor under no formal license (single-page landing site for the Phor brand). Phor and PHOR are trademarks of Patrick Karle.
