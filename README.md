<div align="center">

<a href="https://vedantmadne.pages.dev"><img src=".github/assets/banner.jpg" alt="Vedant Madne portfolio: Builds like a PM. Sells like a marketer. Scales with AI." width="100%"></a>

# Vedant Madne · Portfolio

**Product · Growth · AI**

My personal site: experience, case studies, short video walkthroughs and notes on how I approach problems.

<a href="https://vedantmadne.pages.dev"><img alt="Live site" src="https://img.shields.io/badge/Live-vedantmadne.pages.dev-E5301F?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
<a href="https://www.linkedin.com/in/vedantmadne/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-vedantmadne-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
<a href="https://vedantmadne.pages.dev/Vedant_Madne_Resume.pdf"><img alt="Resume" src="https://img.shields.io/badge/Resume-PDF-0E0E0C?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"></a>

<img alt="HTML" src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white">
<img alt="CSS" src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white">
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
<img alt="Cloudflare Pages" src="https://img.shields.io/badge/Cloudflare%20Pages-F38020?style=flat-square&logo=cloudflarepages&logoColor=white">
<img alt="No framework" src="https://img.shields.io/badge/framework-none-555?style=flat-square">

</div>

---

## Contents

- [Preview](#preview)
- [A tour of the site](#a-tour-of-the-site)
- [On mobile](#on-mobile)
- [What's inside](#whats-inside)
- [How it's built](#how-its-built)
- [Project structure](#project-structure)
- [Run locally](#run-locally)
- [Deployment](#deployment)
- [Contact](#contact)

---

## Preview

The page opens on the headline. As you scroll, a tilted 3D video frame flattens into a full-screen showreel.

<p align="center">
  <img src=".github/assets/scroll-demo.gif" alt="Scrolling from the hero into the full-screen showreel" width="90%">
</p>

---

## A tour of the site

<table>
  <tr>
    <td width="50%" valign="top">
      <img src=".github/assets/cinematic.jpg" alt="Full-screen showreel">
      <p><b>Showreel</b><br><sub>Real footage: the podcast, talks, and walkthroughs of things I've built.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src=".github/assets/about.jpg" alt="About section">
      <p><b>About</b><br><sub>Who I am, what I've worked on, and what I focus on.</sub></p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src=".github/assets/experience.jpg" alt="Experience section">
      <p><b>Experience</b><br><sub>PanSas Intelligence, AIRIS and Finanza Club, each expandable for details.</sub></p>
    </td>
    <td valign="top">
      <img src=".github/assets/work.jpg" alt="Case studies section">
      <p><b>Work</b><br><sub>Three case studies, each split into problem, context, approach, execution, outcome and learnings.</sub></p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src=".github/assets/inside-my-head.jpg" alt="Inside My Head section">
      <p><b>Inside My Head</b><br><sub>Working notes and simple frameworks taken from those projects.</sub></p>
    </td>
    <td valign="top">
      <img src=".github/assets/live-work.jpg" alt="Live Work reel strip">
      <p><b>Live Work</b><br><sub>Short clips you can tap to watch, each with the story behind it.</sub></p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src=".github/assets/video-popup.jpg" alt="Video popup with description">
      <p><b>Video popup</b><br><sub>Full clip with sound, plus context and links.</sub></p>
    </td>
    <td valign="top">
      <img src=".github/assets/testimonials.jpg" alt="Testimonials section">
      <p><b>Testimonials</b><br><sub>Original messages, shown as screenshots and linked to each person's LinkedIn.</sub></p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src=".github/assets/toolkit.jpg" alt="Toolkit section">
      <p><b>Toolkit</b><br><sub>Ad platforms, tools and skills in scrolling rows, plus certifications you can verify.</sub></p>
    </td>
    <td valign="top">
      <img src=".github/assets/footer.jpg" alt="Footer sign-off">
      <p><b>Sign-off</b><br><sub>A small animated bell curve that ends on the outlier.</sub></p>
    </td>
  </tr>
</table>

---

## On mobile

<p align="center">
  <img src=".github/assets/mobile.jpg" alt="The site on mobile" width="90%">
</p>

The layout is designed for phones first. Phones also get a vertical cut of the hero video.

---

## What's inside

| Section | Contents |
|---|---|
| **About** | Background and focus areas |
| **Experience** | PanSas Intelligence (Product & Growth), AIRIS (Head of Marketing), Finanza Club (Market Research) |
| **Work** | Deepa's Vision (AI astrology platform), an AI-powered B2B SDR system, a Rapido cancellation analysis |
| **Inside My Head** | Notes on product, growth, AI & automation, and business |
| **Live Work** | The podcast pitch, a TravClan product feature, the SDR walkthrough, UNESCO and IPL hackathons |
| **Testimonials** | Surendar VP, Aparna Patel, Apurva Mittal |
| **Toolkit** | Ad platforms, growth and analytics tools; HubSpot, Google Analytics and McKinsey Forward credentials |
| **Contact** | Email, LinkedIn, resume and a contact form |

Figures on the site are labelled as actual results or estimates.

---

## How it's built

- **No framework, no build step.** One `index.html` with plain HTML, CSS and JavaScript.
- **Motion with restraint.**
  - A scroll-driven 3D hero, scrolling logo rows and count-up numbers.
  - Every animation switches off when the visitor has reduced-motion turned on.
- **Video that doesn't slow the page.**
  - Compressed MP4 and WebM; preview clips play only while they're on screen.
  - Full clips load only when someone clicks one.
- **Fast by default.**
  - Self-hosted fonts and lazy-loaded media.
  - Parts of the page that aren't on screen skip rendering work.
  - Cache rules live in `_headers`.
- **SEO basics.** Meta and Open Graph tags, JSON-LD (Person, WebSite, ProfilePage), `sitemap.xml` and `robots.txt`.
- **Accessible.** Semantic headings, keyboard-friendly tabs and accordions, and alt text on images.

---

## Project structure

```
.
├── index.html                  # the whole site: markup, styles, scripts
├── media/                      # images, logos, video clips
│   └── reels/                  # short preview loops for Live Work
├── fonts/                      # self-hosted web fonts (SIL OFL)
├── Vedant_Madne_Resume.pdf
├── _headers                    # cache rules for Cloudflare Pages
├── robots.txt
├── sitemap.xml
└── .github/assets/             # images used in this README
```

---

## Run locally

```bash
git clone https://github.com/vedant-valid/vedantmadne-portfolio.git
cd vedantmadne-portfolio
python3 -m http.server 8000
# open http://localhost:8000
```

---

## Deployment

Hosted on **Cloudflare Pages**. Every push to `main` goes live in about 20 seconds.

| Setting | Value |
|---|---|
| Framework preset | None |
| Build command | *(empty)* |
| Output directory | `/` |

---

## Contact

**Vedant Madne** · Delhi, India
[vedantmadne555@gmail.com](mailto:vedantmadne555@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vedantmadne/) · [vedantmadne.pages.dev](https://vedantmadne.pages.dev)

<sub>© Vedant Madne. The code may be used for reference; the content, images and videos are personal and not licensed for reuse. Fonts are used under the SIL Open Font License.</sub>
