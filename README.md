# Vedant Madne · Portfolio

Source for my personal portfolio, live at **[vedantmadne.pages.dev](https://vedantmadne.pages.dev)**.

It covers my work across product, growth and AI: roles, case studies, short video walkthroughs and a few notes on how I approach problems.

## What's on the site

| Section | Contents |
|---|---|
| About | Background and what I focus on |
| Experience | PanSas Intelligence, AIRIS (Rishihood University) and Finanza Club |
| Work | Case studies: Deepa's Vision (AI astrology platform), an AI-powered B2B SDR system, and a Rapido cancellation analysis |
| Inside My Head | Working notes and simple frameworks drawn from those projects |
| Live Work | Short clips: a podcast pitch, product and automation walkthroughs, hackathon moments |
| Testimonials | Original messages, shown as screenshots |
| Toolkit | Tools, platforms and certifications |
| Contact | Email, LinkedIn and a contact form |

Figures on the site are labelled as actual results or estimates.

## Tech

- A single static page: plain HTML, CSS and JavaScript, with no framework and no build step
- Self-hosted fonts (Bricolage Grotesque, Instrument Serif, JetBrains Mono; SIL Open Font License)
- Compressed MP4/WebM video, loaded only when it's needed
- SEO basics: meta and Open Graph tags, JSON-LD (Person, WebSite), `sitemap.xml` and `robots.txt`
- Respects reduced-motion settings; keyboard accessible

## Structure

```
.
├── index.html                # the whole site: markup, styles, scripts
├── media/                    # images, video clips, logos
│   └── reels/                # short preview loops for the Live Work section
├── fonts/                    # self-hosted web fonts
├── Vedant_Madne_Resume.pdf
├── _headers                  # caching rules for Cloudflare Pages
├── robots.txt
└── sitemap.xml
```

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deployment

Deployed on **Cloudflare Pages**. Every push to `main` goes live automatically.
Build settings: no framework preset, no build command, output directory `/`.

## Contact

- Email: vedantmadne555@gmail.com
- LinkedIn: [linkedin.com/in/vedantmadne](https://www.linkedin.com/in/vedantmadne/)

---

© Vedant Madne. The code may be used for reference; the content, images and videos are personal and not licensed for reuse.
