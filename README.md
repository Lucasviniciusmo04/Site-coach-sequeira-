# Coach Sequeira — Official Coaching Platform & Athlete Portfolio

Zero-build multi-page web platform engineered for high-conversion client acquisition, scroll-driven visual storytelling, Core Web Vitals performance, and automated E2E UI/UX verification with Playwright.

**Live Demo:** [https://lucasviniciusmo04.github.io/Site-coach-sequeira-/](https://lucasviniciusmo04.github.io/Site-coach-sequeira-/)

---

## Project Overview

Developed end-to-end as a real-world production platform for **Diogo Sequeira** — BSc in Sports Science (*Faculdade de Motricidade Humana — Universidade de Lisboa*) and **WNBF Pro Natural Bodybuilder** (`@sequeirawnbfpro`).

The platform serves as the central digital ecosystem for Diogo Sequeira's coaching practice, engineered to establish scientific and competitive authority, showcase verified client transformations and stage history, and convert prospects into structured 1:1 online coaching across both **Lifestyle** and **Natural Competition** tracks.

---

## Key Features

- **Bilingual Engine (PT / EN):** Instantaneous client-side language switching via `data-i18n-pt` and `data-i18n-en` DOM attributes (`toggleLanguage()`) with zero page reloads, dynamically updating copy, navigation, and interactive timeline labels.
- **Adaptive Dark / Light Mode:** Dynamic theme toggling (`toggleTheme()`) persisted in `localStorage`, preserving contrast ratios, adaptive SVG brand marks, and visual identity across light and dark surfaces.
- **Scroll-Driven Animations (GSAP):** Pointer-driven 3D multi-layer parallax in the Hero (`gsap.quickTo`), pinned clip-path wipe reveals, horizontal-scroll client transformation gallery, interactive 5-milestone physical evolution timeline, and infinite marquees powered by **GSAP & ScrollTrigger**.
- **Multi-Page Architecture:** Dedicated deep-dive pages covering the three core coaching pillars (`Training`, `Nutrition`, `Mindset`) alongside four categorized athlete archives (`Competition`, `Preparation`, `Off-Season`, `Training`).

---

## Tech Stack

- **Frontend:** Semantic HTML5, Tailwind CSS (CDN), Custom CSS3, Vanilla JavaScript (ES6+), GSAP (`ScrollTrigger`), Font Awesome
- **Automated QA & Tooling:** Python 3, Playwright, Requests (`test_ui_ux.py`), CLI batch image optimization (`sips`)
- **Version Control & Hosting:** Git, GitHub, GitHub Pages

---

## Engineering Highlights & Technical Review

### 1. Automated E2E UI/UX & Stress Testing (`test_ui_ux.py`)
To guarantee production reliability across interactive state changes, animations, and conversion funnels, the repository includes an automated end-to-end QA suite written in **Python 3 + Playwright (Chromium) + Requests**, configurable for both local development (port `5502`) and production deployment:

1. **Runtime Console & Exception Monitoring:** Attaches listeners to `console` (`error`) and `pageerror` events during `networkidle` page load to enforce zero unhandled JavaScript exceptions.
2. **Internal Link & DOM Anchor Audit:** Crawls internal `a[href]` routes via `requests` to guarantee `HTTP 200` responses (zero `404` dead links) and verifies in the live DOM that every `#anchor` navigation link maps to an existing target element `id`.
3. **External Conversion Funnel Verification:** Audits all external CTAs — verifying that the Google Forms application link is publicly accessible (`HTTP 200` without redirecting to `accounts.google.com` login walls), validating WhatsApp links against malformed or placeholder phone numbers, checking social profile URLs, and asserting `target="_blank"` behavior.
4. **Functional UI State Testing:** Programmatically triggers `#lang-btn` and `toggleTheme()`, asserting live language state mutations and `html.dark` class toggling on `document.documentElement` without runtime errors.
5. **UI Concurrency & Spam Stress Test:** Executes **50 consecutive zero-delay clicks** on the language switcher (`#lang-btn`), measuring total execution time and average per-click latency in milliseconds while asserting main-thread responsiveness (`document.readyState === 'complete'`) and zero console regressions.
6. **Mobile Viewport Emulation & ScrollTrigger Validation:** Spawns an **iPhone 13** device context, performs programmatic smooth-scroll steps to activate GSAP `ScrollTrigger` timelines on touch viewports, and captures visual verification evidence (`teste_mobile.png`).

### 2. Performance & Core Web Vitals Optimization
- **Batch Media Compression (`sips`):** Resized and compressed high-resolution stage and gym photography in batch (`1600px` maximum dimension at `75%` JPEG quality via `sips`), reducing hundreds of megabytes of raw camera exports down to lightweight, web-ready assets.
- **Resource Prioritization:** Applied `fetchpriority="high"` exclusively to the above-the-fold Hero LCP image (`sequeira_experience.jpg`), paired with native `loading="lazy"` and `decoding="async"` across all offscreen transformation galleries and brand vectors.
- **Non-Blocking Rendering & Cache Management:** Configured HTML5 `<video>` reels with `preload="metadata"` and `playsinline` to prevent initial bandwidth contention, added `defer` to GSAP and application scripts, applied CSS `content-visibility: auto` (`contain-intrinsic-size: auto 800px`) to below-the-fold sections, cleaned up unused local `@font-face` rules to eliminate `404` console noise, and handled asset cache invalidation via URL version query parameters.
- **GPU-Composited Animations:** Enforced `gsap.config({ force3D: true })`, passive `mousemove` listeners bound to `gsap.quickTo()` (zero tween allocation per frame), `scaleX` progress bar transforms instead of layout-triggering width animations, and a single shared `IntersectionObserver` instance for scroll-reveal elements.

### 3. Architecture, SEO & Security Hygiene
- **Zero-Build Static Architecture:** Clean, dependency-free static architecture engineered for direct deployment on GitHub Pages without external bundler overhead or fragile build pipelines.
- **Open Graph & Social Metadata:** Configured Open Graph (`og:title`, `og:description`, `og:image`, `og:url`) and Twitter Card (`summary_large_image`) metadata with absolute production URLs for rich link previews on WhatsApp, Instagram, and search engines.
- **Security & Repository Hygiene:** Zero hardcoded secrets or keys in version control, `rel="noopener noreferrer"` enforced on all external `target="_blank"` links to prevent reverse *tabnabbing*, and `.gitignore` rules isolating local workspace metadata and generated QA artifacts.

---

## Project Structure

```text
Site-coach-sequeira-/
├── index.html                  # Main conversion landing page (PT/EN i18n, Dark/Light mode, GSAP)
├── atleta-competicao.html      # WNBF stage & competition archive
├── atleta-preparacao.html      # Contest preparation visual archive
├── atleta-seasonoff.html       # Off-season muscle-building progression archive
├── atleta-treino.html          # Training execution & biomechanics archive
├── service/                    # Dedicated coaching pillar pages
│   ├── mindset.html            # Autonomy, clarity & long-term consistency pillar
│   ├── nutrition.html          # Flexible & evidence-based nutrition pillar
│   └── training.html           # Biomechanics & training volume management pillar
├── assets/
│   ├── css/
│   │   └── style.css           # Modular stylesheet, content-visibility & responsive breakpoints
│   ├── js/
│   │   └── index.js            # Bilingual engine, theme state, IntersectionObserver & GSAP timelines
│   ├── img/                    # Batch-optimized photography & SVG brand assets
│   │   ├── atletas/            # Client transformation case studies
│   │   ├── competicao/         # Natural bodybuilding stage photography
│   │   ├── logos/              # Official SVG monograms, wordmarks & partner logos
│   │   ├── preparacao/         # Contest prep progression records
│   │   ├── sequeira/           # Hero, WNBF Pro Card & 5-stage physical evolution photos
│   │   └── treino/             # Training session photography
│   └── videos/                 # HTML5 MP4 vertical reels & coaching pillar videos
├── test_ui_ux.py               # Automated E2E UI/UX, link audit & stress test suite (Playwright)
└── README.md                   # Project documentation
```

---

## Running Locally & Running Tests

### 1. Clone & Serve Locally
```bash
git clone https://github.com/Lucasviniciusmo04/Site-coach-sequeira-.git
cd Site-coach-sequeira-
```

Start a local static server on port `5502`:
- **VS Code Live Server:** Open the folder in VS Code, configure `liveServer.settings.port` to `5502` (or match `BASE_URL` in `test_ui_ux.py` to your active Live Server port), right-click `index.html`, and select **"Open with Live Server"**.
- **Python HTTP Server (Alternative):**
  ```bash
  python3 -m http.server 5502
  ```
  Access the platform at `http://127.0.0.1:5502/index.html`.

### 2. Run the Automated E2E Test Suite
Ensure your local server is running and `BASE_URL` in `test_ui_ux.py` points to your active local port (`http://127.0.0.1:5502/index.html`) or the live GitHub Pages URL, then run:

```bash
pip install playwright requests
playwright install chromium
python test_ui_ux.py
```
