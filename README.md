# SEQUEIRA — High-Conversion Coaching Platform & Digital Brand Architecture

Static multi-page web platform engineered for high-conversion lead acquisition, Core Web Vitals performance, and interactive visual storytelling using Semantic HTML5, Modular CSS3, Vanilla JavaScript, and GSAP.

**Live Demo (GitHub Pages):** [https://lucasviniciusmo04.github.io/Site-coach-sequeira-/](https://lucasviniciusmo04.github.io/Site-coach-sequeira-/)  
**Repository:** [https://github.com/Lucasviniciusmo04/Site-coach-sequeira-](https://github.com/Lucasviniciusmo04/Site-coach-sequeira-)

---

## Business Context & Impact

Developed as a real-world production project for **Diogo Sequeira** — BSc in Sports Science (*Faculdade de Motricidade Humana — Universidade de Lisboa*) and **WNBF Pro Natural Bodybuilder** (`@sequeirawnbfpro`).

Prior to this platform, prospect inquiries, service explanations, and athlete screening were handled manually through unstructured direct messages, creating response bottlenecks and high drop-off rates. This application replaces ad-hoc manual outreach with a **structured digital funnel**:

1. **Authority & Methodology Positioning:** Communicates academic credentials (FMH-ULisboa), verified competitive telemetry, and the three coaching pillars (*Training*, *Nutrition*, *Mindset*).
2. **Evidence-Based Social Proof:** Showcases real client case studies and a 5-stage interactive physical evolution timeline.
3. **Structured Lead Qualification:** Guides qualified prospects through a clear 3-step onboarding flow (`Initial Assessment Form` -> `Individual Case Analysis` -> `1:1 Video Strategy Presentation`), filtering high-intent leads for both *Lifestyle* and *Natural Competition* coaching.

---

## Tech Stack & Architecture

### Front-End Core (Zero-Framework Runtime)
- **HTML5 (Semantic Multi-Page Architecture):** Accessible document structure across the main landing page (`index.html`), dedicated coaching pillar views (`service/`), and categorized athlete archives (`atleta-*.html`), complete with Open Graph and Twitter Card metadata.
- **CSS3 & Tailwind CSS (Utility Layer):** Modular custom stylesheet (`assets/css/style.css`) handling layout containment, responsive media queries, CSS keyframe marquees, and dark/light theme overrides (`html.dark`), paired with Tailwind CSS custom design tokens (`graphite`, `charcoal`, `battleship`, `aluminium`) and self-hosted `Eurostile` WOFF2 typography.
- **Vanilla JavaScript (ES6+):** Dependency-free client logic (`assets/js/index.js`) managing instantaneous `PT`/`EN` internationalization (`data-i18n-*` DOM hydration), `localStorage`-persisted Dark/Light theming, interactive timeline state, and custom HTML5 video audio controls.
- **GSAP 3 & ScrollTrigger:** Hardware-accelerated scroll-pinned sequences, horizontal transformation galleries, clip-path reveals, and pointer-driven 3D parallax.
- **Git & GitHub Pages:** Version control, asset refactoring history, and static CDN deployment.

### AI & Workflow Automation Layer (Companion Architecture)
Alongside the front-end conversion funnel, this project was designed to operate in tandem with an automated lead-handling pipeline built in **n8n**:
- **n8n AI Agent Orchestration:** Connects conversational intake channels to an **OpenAI API** model equipped with windowed **conversational memory** to maintain context across multi-turn prospect interactions.
- **Strict Guardrailed System Prompt:** Engineered with deterministic business rules for initial lead triage—identifying prospect goals (*Lifestyle Recomposition* vs. *Contest Prep*), training background, and routine constraints without hallucinating clinical/prescriptive advice—before routing qualified leads into the coach's personal video onboarding queue.

---

## Engineering Decisions & Performance Optimization

### 1. Asset Pipeline & Core Web Vitals
High-resolution stage and training photography originally consisted of raw camera exports (30–43 MB per JPEG, totaling several hundred megabytes), which severely degraded Largest Contentful Paint (LCP) and mobile bandwidth consumption.
- **Media Compression & Resizing:** Batch-optimized and downsampled 110+ high-resolution photographs across six asset categories, reducing total image payload from hundreds of megabytes down to ~40 MB (~350 KB average per asset) while preserving visual sharpness on Retina displays.
- **Prioritized Critical Rendering Path:** Applied `fetchpriority="high"` exclusively to the above-the-fold LCP hero image (`sequeira_experience.jpg`), while enforcing native `loading="lazy"` and `decoding="async"` on all below-the-fold transformation cards, logos, and archive galleries.
- **Deferred Video & Script Loading:** Configured HTML5 `<video>` reels with `preload="metadata"` and `playsinline` to prevent network contention on initial load, and added `defer` to all external and application scripts (`gsap.min.js`, `ScrollTrigger.min.js`, `index.js`) to eliminate render-blocking execution.
- **CSS Layout & Paint Containment:** Applied `content-visibility: auto` and `contain-intrinsic-size: auto 800px` (`assets/css/style.css`) to heavy offscreen sections (`#athlete-life`, `#athlete-telemetry`, `#final-cta`, `#sponsors`), allowing the browser to skip layout and painting work until sections approach the viewport.
- **Main-Thread & GPU Efficiency:** Utilized `gsap.quickTo()` with `{ passive: true }` pointer listeners for the 3D hero parallax (updating transforms on the GSAP ticker without allocating new tweens per `mousemove` event), `force3D: true` GPU compositing, `scaleX` progress bar transforms (avoiding layout thrashing), and a single shared `IntersectionObserver` instance for scroll-reveal elements.

### 2. Codebase Refactoring & Responsive Architecture
- **Scalable Directory Restructuring:** Refactored legacy flat root files into a maintainable, domain-driven hierarchy (`assets/css/`, `assets/js/`, `assets/img/` partitioned by context, `assets/videos/`, and `service/`).
- **Mobile-First Responsive Design:** Engineered fluid layouts from `320px` viewports upward, dynamically recalculating horizontal scroll distances (`invalidateOnRefresh: true`) and adapting multi-column grids, typography scales, and `4:5` / `9:16` media containers across mobile, tablet, and desktop breakpoints.

---

## Project Structure

```text
Site-coach-sequeira-/
├── index.html                  # Main conversion landing page (PT/EN i18n + Dark/Light mode)
├── atleta-competicao.html      # Natural bodybuilding stage archive (WNBF)
├── atleta-preparacao.html      # Contest prep visual log
├── atleta-seasonoff.html       # Off-season progression archive
├── atleta-treino.html          # Training execution & biomechanics archive
├── service/                    # Coaching pillar detail pages
│   ├── mindset.html            # Autonomy & long-term consistency pillar
│   ├── nutrition.html          # Flexible & performance nutrition pillar
│   └── training.html           # Biomechanics & volume management pillar
├── assets/
│   ├── css/
│   │   └── style.css           # Modular styles, content-visibility rules & media queries
│   ├── js/
│   │   └── index.js            # i18n, theme state, IntersectionObserver & GSAP timelines
│   ├── img/                    # Web-optimized photography & brand vectors
│   │   ├── atletas/            # Client transformation case studies
│   │   ├── competicao/         # WNBF stage photography
│   │   ├── logos/              # SVG brand marks & partner logos
│   │   ├── preparacao/         # Contest preparation records
│   │   ├── sequeira/           # Hero, Pro Card & physical evolution milestones
│   │   └── treino/             # Gym & training session photography
│   └── videos/                 # Optimized MP4 vertical reels & pillar videos
└── README.md                   # Technical documentation
```

---

## Running Locally

Because the production runtime relies on native web standards without mandatory build steps, you can run the project immediately in any local environment:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Lucasviniciusmo04/Site-coach-sequeira-.git
   cd Site-coach-sequeira-
   ```

2. **Start a local static server (recommended for accurate asset paths and media streaming):**
   - **VS Code:** Right-click `index.html` and select **"Open with Live Server"**.
   - **Python 3:**
     ```bash
     python3 -m http.server 8000
     ```
     Then open `http://localhost:8000` in your browser.
   - **Direct File Access:** Alternatively, open `index.html` directly in any modern web browser.
