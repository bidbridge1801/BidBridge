# BidBridge Consulting — Corporate Website

A premium, production-ready marketing website for **BidBridge Consulting**, an
Indian government tender and business compliance consultancy. Built with
semantic HTML5, vanilla CSS/JS, Bootstrap 5 utilities, AOS scroll animations,
GSAP for the hero/signature motion, and Swiper for the testimonial slider.

## 1. Folder Structure

```
BidBridge/
├── index.html              Home
├── about.html               About the company, mission, team
├── services.html            Full service catalogue (tender, GeM, registration, CA)
├── industries.html          Sectors served
├── resources.html           Guides, checklists, timeline reference
├── blog.html                Insights / articles listing
├── faq.html                 Full FAQ library (grouped by topic)
├── contact.html              Enquiry form, map, contact details
├── privacy-policy.html
├── terms.html
├── robots.txt
├── sitemap.xml
├── README.md
└── assets/
    ├── css/
    │   ├── style.css         Design system: tokens, layout, components
    │   ├── responsive.css    Breakpoints (desktop → mobile)
    │   └── animations.css    Reveal/hover/hero motion + reduced-motion support
    ├── js/
    │   ├── main.js           Nav, mega menu, counters, FAQ accordion, sliders
    │   ├── animations.js     AOS init + GSAP hero/bridge-line motion
    │   └── form.js           Contact & newsletter validation (mock submit)
    ├── img/                  Place local imagery here (icons/, vendor/ included)
    └── fonts/                Reserved — site currently loads Poppins/Inter via
                               Google Fonts CDN; drop local font files here if
                               you switch to self-hosted fonts.
```

## 2. Design System

| Token             | Value      | Usage                          |
|--------------------|-----------|---------------------------------|
| `--c-primary`       | `#0F4C81` | Brand blue — buttons, nav, hero |
| `--c-secondary`     | `#F4B400` | Gold accent — CTAs, highlights  |
| `--c-dark`           | `#1F2937` | Body text, dark sections        |
| `--c-bg`             | `#F8FAFC` | Page background                 |
| `--c-white`          | `#FFFFFF` | Cards, navbar                   |

Typography: **Poppins** (headings/display) + **Inter** (body), loaded from
Google Fonts. All tokens live at the top of `assets/css/style.css` — change
them once and the whole site updates.

The recurring visual signature is the **bridge motif** — a thin gold arc
connecting two nodes — used in the hero background, the "Why Choose Us"
illustration and the logo mark, echoing the tagline "Bridging Businesses to
Government Opportunities."

## 3. Running Locally

No build step is required — everything is static HTML/CSS/JS.

1. Open the `BidBridge` folder in any local web server (recommended, so the
   contact map `iframe` and relative asset paths behave correctly):
   ```bash
   cd BidBridge
   python3 -m http.server 8080
   ```
2. Visit `http://localhost:8080`.

Opening `index.html` directly via `file://` also works for browsing, but a
local server is recommended for consistent behavior across browsers.

## 4. Third-Party Libraries (loaded via CDN)

- Bootstrap 5.3 (utility classes only — no Bootstrap components/JS bundle
  besides collapse/dropdown primitives)
- AOS 2.3 — scroll reveal animations
- Swiper 11 — testimonials slider
- GSAP 3.12 + ScrollTrigger — hero float and bridge-line draw-in
- Font Awesome 6.5 — iconography
- Google Fonts — Poppins & Inter

Swap any CDN link in the `<head>` / before `</body>` of each page for a
self-hosted copy in `assets/vendor/` if you need to work offline or meet a
stricter CSP.

## 5. Forms

`assets/js/form.js` validates the contact form and newsletter signups
client-side and currently **simulates** a successful submission. Before
launch, connect it to a real endpoint — e.g. a serverless function, Formspree,
or your CRM's API — by replacing the `setTimeout` mock in the `submit`
handler with an actual `fetch()` call.

## 6. SEO Checklist Already Implemented

- Unique `<title>`, meta description & keywords per page
- Open Graph + Twitter Card tags per page
- `schema.org` `ProfessionalService` structured data on the homepage
- Canonical URLs on every page
- `robots.txt` and `sitemap.xml`
- Descriptive `alt` text on all images, `loading="lazy"` on below-the-fold images
- Semantic landmarks (`header`, `nav`, `main` sections via `<section>`, `footer`)

**Before going live:** update the placeholder domain
(`https://www.bidbridgeconsulting.in`) throughout the canonical tags,
`sitemap.xml` and structured data to your real production domain, and replace
the placeholder phone/email/address with verified company details.

## 7. Accessibility & Performance Notes

- Visible focus states (`:focus-visible`) on all interactive elements
- `prefers-reduced-motion` respected — animations are disabled for users who
  request it
- Images are lazy-loaded; hero/above-the-fold graphics are inline SVG (no
  network request)
- Mobile navigation is fully keyboard- and screen-reader-reachable

## 8. Customizing Content

Every page's editorial content (copy, service names, testimonials, blog
entries) is plain HTML — no templating engine — so search-and-replace or
direct editing in any code editor is sufficient. Shared structural
regions (navbar, mega menu, footer) are duplicated per page by design, since
the site ships as static HTML with no server-side includes; update all pages
together if you change the navigation or footer.
