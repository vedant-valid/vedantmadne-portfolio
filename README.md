# vedantmadne.pages.dev

Personal portfolio of **Vedant Madne**: Product, Growth & AI.

A static site with no build step: one `index.html` (HTML, CSS and JS), plus `fonts/`, `media/` and the resume PDF.

## Deploy (Cloudflare Pages, free)
The site deploys from this repo through Cloudflare Pages:

- **Framework preset:** None
- **Build command:** *(leave empty)*
- **Build output directory:** `/`

Every push to `main` redeploys automatically.

## Before going live on a custom domain
If you later buy a domain (e.g. `vedantmadne.dev`), add it in Cloudflare Pages → Custom domains. Then replace `https://vedantmadne.pages.dev` with the new domain in `index.html`, `robots.txt` and `sitemap.xml`.

## Contact form
Messages fall back to `mailto:` by default. To receive them directly, create a free form at Formspree, Web3Forms or Getform, then paste its endpoint into `FORM_ENDPOINT` near the top of the script in `index.html`.

## Media
- Every file is under Cloudflare Pages' 25 MiB per-file limit.
- Long videos load only when a visitor clicks to play them.
- Fonts (Bricolage Grotesque, Instrument Serif and JetBrains Mono) are self-hosted under the SIL Open Font License.
