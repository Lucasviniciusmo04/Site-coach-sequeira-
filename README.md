# Coach Sequeira — Official Coaching Platform & Athlete Portfolio

**Live Demo:** [https://lucasviniciusmo04.github.io/Site-coach-sequeira-/](https://lucasviniciusmo04.github.io/Site-coach-sequeira-/)

## About

Official coaching platform and athlete portfolio developed for **Diogo Sequeira** (BSc in Sports Science at FMH-ULisboa & WNBF Pro Natural Bodybuilder). Built to present his coaching methodology, client transformations, competitive journey, and 1:1 online coaching onboarding for Lifestyle and Natural Bodybuilding athletes.

## Tech Stack

- **Frontend:** HTML5, CSS3, Tailwind CSS (CDN), JavaScript (ES6+), Font Awesome
- **Animations:** GSAP 3 & ScrollTrigger
- **Automated Testing:** Python 3, Playwright, Requests (`test_ui_ux.py`)
- **Hosting:** GitHub Pages

## Key Features

- **Bilingual Support (PT / EN):** Instant client-side language toggle (`data-i18n-pt` / `data-i18n-en`) without page reloads.
- **Dark / Light Mode:** Adaptive theme switcher persisted via `localStorage`.
- **Scroll-Driven Animations:** Interactive 3D hero parallax, horizontal transformation gallery, and 5-stage physical evolution timeline powered by GSAP & ScrollTrigger.
- **Multi-Page Architecture:** Dedicated pages for coaching pillars (`Training`, `Nutrition`, `Mindset`) and athlete archives (`Competition`, `Preparation`, `Off-Season`, `Training`).
- **Automated UI/UX Suite:** End-to-end checks for console errors, broken links (`404`), external CTAs, rapid UI stress clicks, and mobile viewport emulation.

## Project Structure

```text
├── index.html                  # Main landing page
├── atleta-competicao.html      # WNBF competition archive
├── atleta-preparacao.html      # Contest preparation archive
├── atleta-seasonoff.html       # Off-season archive
├── atleta-treino.html          # Training archive
├── service/
│   ├── mindset.html            # Mindset pillar page
│   ├── nutrition.html          # Nutrition pillar page
│   └── training.html           # Training pillar page
├── assets/
│   ├── css/style.css           # Custom styles & responsive rules
│   ├── js/index.js             # i18n, theme toggle & GSAP animations
│   ├── img/                    # Optimized photography & SVG logos
│   └── videos/                 # MP4 reels & service videos
├── test_ui_ux.py               # Automated UI/UX & link validation suite
└── README.md
```

## Getting Started

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Lucasviniciusmo04/Site-coach-sequeira-.git
   cd Site-coach-sequeira-
   ```
2. Open `index.html` directly in your browser or serve it locally with **VS Code Live Server** (`http://127.0.0.1:5500/index.html`):
   ```bash
   python3 -m http.server 5500
   ```

### Run Automated Tests

With the local server running on port `5500` (or after updating `BASE_URL` in `test_ui_ux.py`):

```bash
pip install playwright requests
playwright install chromium
python3 test_ui_ux.py
```
