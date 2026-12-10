# WALTERDCT — Bilingual Personal Training Platform

Live production website for **WALTERDCT**, an online and in-person (Madrid) personal training business by ISSA-certified trainer Walter Carrillo.

**Live Site:** [walterdct.com (ES)](https://walterdct.com/) · [walterdct.com/en/ (EN)](https://walterdct.com/en/)

---

## Overview

Built from scratch as a lightweight, fast-loading static web application focused on conversion, clean mobile usability, and international reach across Spain and the United States. The architecture avoids unnecessary frameworks and third-party bloat while implementing real-world production workflows: bilingual localization, asynchronous form handling, multi-currency Stripe checkout, technical SEO, and resilient DNS hosting.

---

## Key Features & Engineering Highlights

- **True Bilingual Architecture (`ES` / `EN`)**
  - Dedicated `/en/` directory with relative asset routing (`../`) and culturally localized US English copy tailored to the fitness industry.
  - Persistent `ES | EN` language switcher positioned outside the collapsible navbar so mobile visitors can toggle languages immediately without opening the menu, preserving the current page context across all routes.
- **Multi-Currency Onboarding & Checkout Flow**
  - Custom onboarding forms per membership tier connected to **Web3Forms** via asynchronous Vanilla JavaScript (`fetch` + `FormData`).
  - Seamless client-side redirect to **Stripe Payment Links** in **EUR** (Spain/Europe) and **USD** (US/International), bypassing generic third-party confirmation screens and returning users to localized confirmation pages.
- **Mobile-First Responsive Design**
  - Handcrafted **Mobile-First CSS3** (`min-width` breakpoints at `768px` and `992px`) combined with **CSS Grid** (`grid-template-areas`) and **Flexbox**.
  - Minimal **Bootstrap 5.3** integration used selectively for the responsive navbar toggler and interactive carousel, without overriding custom typography (`Cinzel` & `Montserrat`) or brand styling.
- **Technical SEO & International Indexing**
  - Reciprocal `hreflang` (`es`, `en`, `x-default`) and self-referencing `canonical` tags across all indexable pages.
  - Multilingual `sitemap.xml` using `xhtml:link` annotations, clean `robots.txt`, and `noindex, nofollow` directives on post-conversion pages (`gracias.html`).
- **Resilient Hosting & DNS Setup**
  - Deployed via **GitHub Pages** (Fastly CDN) with **Cloudflare** managing DNS in *DNS-only* mode and enforced HTTPS, ensuring 100% uptime in Spain by avoiding regional ISP IP blocks affecting proxied shared CDNs.

---

## Tech Stack

- **Markup & Styling:** Semantic HTML5, CSS3 (Mobile-First, Flexbox, CSS Grid), Bootstrap 5.3.3
- **Scripting:** Vanilla JavaScript (ES6+, `fetch` API, DOM manipulation, scroll listeners)
- **Integrations:** Web3Forms (form backend), Stripe Payment Links (recurring EUR/USD subscriptions)
- **Infrastructure & SEO:** Git & GitHub, GitHub Pages, Cloudflare DNS, Google Search Console

---

## Project Structure

```text
walterdct-web/
├── index.html              # Spanish landing page
├── entrena-facil.html      # Entry tier (EUR)
├── entrena-pro.html        # Mid tier — 1-on-1 weekly coaching (EUR)
├── entrena-elite.html      # Full VIP coaching (EUR)
├── contacto.html           # Contact & inquiry page (ES)
├── gracias.html            # Post-submission page with interactive animation (ES)
├── en/                     # Localized US English version (USD)
│   ├── index.html
│   ├── entrena-facil.html
│   ├── entrena-pro.html
│   ├── entrena-elite.html
│   ├── contacto.html
│   └── gracias.html
├── css/
│   └── styles.css          # Mobile-First custom stylesheet
├── img/                    # Optimized visual assets
├── CNAME                   # Custom domain config for GitHub Pages
├── robots.txt              # Crawler directives
├── sitemap.xml             # Bilingual XML sitemap
└── favicon-walterdct.png

