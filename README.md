<div align="center">

<img src="./public/assets/readme-banner.svg" alt="Rashmi Pathak — Editorial Developer Portfolio" width="100%" />

<br />

<a href="https://github.com/Rashmi-Pathak/portfolio-2">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=18&duration=2600&pause=900&color=B51F2B&center=true&vCenter=true&width=940&lines=HI%2C+I'M+RASHMI+PATHAK+%E2%80%94+SOFTWARE+ENGINEER+%C2%B7+AI+%2F+ML+%C2%B7+FINTECH;17-VOLUME+INTERACTIVE+3D+ARCHIVE+%C2%B7+22+STATICALLY+GENERATED+ROUTES;NEXT.JS+15+%C2%B7+REACT+19+%C2%B7+THREE.JS+%2F+R3F+%C2%B7+GSAP+SCROLLTRIGGER+%C2%B7+LENIS" alt="Rashmi Pathak Portfolio Telemetry" />
</a>

<br />

![Next.js 15](https://img.shields.io/badge/NEXT.JS_15-11100F?style=for-the-badge&logo=nextdotjs&logoColor=F0E4C9&labelColor=211C18)
![React 19](https://img.shields.io/badge/REACT_19-11100F?style=for-the-badge&logo=react&logoColor=F0E4C9&labelColor=211C18)
![TypeScript 5](https://img.shields.io/badge/TYPESCRIPT_5-11100F?style=for-the-badge&logo=typescript&logoColor=F0E4C9&labelColor=211C18)
![Three.js + R3F](https://img.shields.io/badge/THREE.JS_%2B_R3F-B51F2B?style=for-the-badge&labelColor=11100F)
![GSAP 3 + Lenis](https://img.shields.io/badge/GSAP_3_%2B_LENIS-B51F2B?style=for-the-badge&labelColor=11100F)
![Tailwind CSS 4](https://img.shields.io/badge/TAILWIND_CSS_4-11100F?style=for-the-badge&logo=tailwindcss&logoColor=F0E4C9&labelColor=211C18)

<br />

### *I build intelligent products from data to deployment.*

[Art Direction & Tokens](#-1-art-direction--design-token-architecture) · [3D WebGL & Procedural Covers](#-2-3d-webgl-bookshelf--procedural-cover-pipeline) · [60fps Motion & Cursor Engine](#-3-60fps-scroll-motion--target-cursor-engineering) · [Page Transitions & Case Studies](#-4-route-transitions--17-ssg-case-study-pages) · [17-Volume Archive](#-5-the-17-volume-project-archive) · [Repo Map](#-6-repository-architecture)

</div>

---

> **Author's Note:** I designed and engineered this portfolio as an **art-book / manga editorial publication** rather than a conventional SaaS card grid. Every section is numbered sequentially (`CHAPTER 01` → `CHAPTER 08`), every project is treated as a physical volume on a 3D library rack (`VOL. 01` → `VOL. 17`), and every interaction—from the 60fps bracket cursor to the slanted manga-panel cuts and procedural Three.js book covers—is built from scratch in **Next.js 15 App Router**, **TypeScript**, **GSAP**, **Lenis**, and **React Three Fiber**.

---

## 🎨 1. Art Direction & Design Token Architecture

Instead of hardcoded Tailwind utility colors, the entire visual system is driven by CSS custom properties in [`src/app/globals.css`](src/app/globals.css) and synchronized by [`PortfolioContext.tsx`](src/components/PortfolioContext.tsx):

| Token | Value | Role |
| :--- | :--- | :--- |
| `--paper` | `#EFE8D8` | Warm aged ivory canvas |
| `--paper-alt` | `#E7DEC8` | Secondary paper surface |
| `--ink` | `#11100F` | Primary ink typography & `1.5px` editorial rules |
| `--charcoal` | `#211C18` | Dark chapter panels (`04 THE STACK`, hover spreads) |
| `--charcoal-deep` | `#171411` | Interstitial, Contact & Colophon surface |
| `--cream-ink` | `#F0E4C9` | High-contrast cream typography on dark panels |
| `--accent` | `#B51F2B` (default) | Dominant crimson ink accent |

### Live 4-Swatch Theme Engine (`data-accent`)
Clicking any swatch in [`Navbar.tsx`](src/components/Navbar.tsx) updates `document.documentElement.dataset.accent`, swapping `--accent`, `--accent-bright`, and `--accent-dark` across **DOM rules, SVG strokes, CSS cursor brackets, and Three.js procedural book textures** simultaneously:
- `crimson` (`#B51F2B` / `#E03A3E`)
- `terracotta` (`#9E3528` / `#C84B3B`)
- `cobalt` (`#1D498F` / `#2E67C2`)
- `forest` (`#226142` / `#2F855A`)

### Custom `@font-face` Typography Stack
All 5 typefaces are self-hosted in `public/assets/fonts/` and declared with `font-display: swap`:
- `DisplayCondensed` (`NotoSans-CondensedBlack.ttf`) — oversized uppercase chapter titles & `RASHMI` / `PATHAK` hero wordmark
- `DisplayInter` (`InterDisplay-Black.otf`) & `BodyInter` (`InterDisplay-Regular.otf`) — clean UI & technical copy
- `MonoTech` (`NotoMono-Regular.ttf`) — uppercase letter-spaced metadata, volume indices, and tech chips
- `EditorialSerif` (`EBGaramond-Italic.otf`) — italic editorial statements and quotes

---

## 🧊 2. 3D WebGL Bookshelf & Procedural Cover Pipeline

The 3D library rack ([`BookShelfCanvas.tsx`](src/components/BookShelfCanvas.tsx)) and 360° footer edition ([`SingleBookCanvas.tsx`](src/components/SingleBookCanvas.tsx)) load **one rigged `.glb` asset** (`public/assets/books/book_glb_source/source/book.glb`) and clone it across all **17 volumes** + footer without duplicating geometry payloads.

### A. Rigged `SkinnedMesh` Cloning & Exact Axis Alignment
Inspecting the binary vertex accessors of `book.glb` revealed that the raw model lies flat on the `XZ` plane with an armature (`book_u_ARM` → `book_main`, `half_1`, `half_2`, `page_1..3`):
- `X ∈ [-0.101, 0.108]` → book cover width (`0.21`)
- `Y ∈ [0.0005, 0.0415]` → spine / page thickness (`0.041`)
- `Z ∈ [-0.138, 0.138]` → book height (`0.276`)

Because standard `.clone()` breaks `SkinnedMesh` bone bindings, every book instance is cloned with **`SkeletonUtils.clone(scene)`**:
1. **Standing Upright on the Closed Spine**: An inner group applies `rotation={[Math.PI / 2, 0, Math.PI / 2]}` so `Z` (height) maps to world `+Y` and `Y` (thickness) maps to world `+X`.
2. **Spine-Out Resting Orientation**: Setting resting `baseRotY = Math.PI + (index - center) * 0.015` faces the **closed spine** toward the camera (`+Z`) rather than the open page edges.
3. **Aesthetic Rack Stagger (`SHELF_STAGGER`)**: All 17 volumes are spaced along `X` via `(index - 8) * 0.185` at `scale={4.6}` with curated `y`, `z`, and `rotZ` offsets—mixing upright volumes with subtly recessed and leaning books (ending with a `-0.15 rad` lean on `VOL. 17`).
4. **Hover / Tap Front-Cover Pull-Out**: Hovering any 3D book (`onPointerOver`) or any archive row slides that volume forward (`z: 0.78`, `y: 0.04`) and rotates it to `Math.PI - 1.15` to showcase its front cover with a gentle sine-wave float.

### B. Procedural `1024×1024` Canvas Cover Textures ([`bookCoverTexture.ts`](src/lib/bookCoverTexture.ts))
Rather than shipping 17 static texture PNGs, I built an offscreen HTML5 Canvas generator (`getBookCoverTexture(vol, accentHex)`) cached by `${vol.id}-${accentHex}`:
- Paints onto all three `book_u` UV islands (`[16, 16, 470, 385]`, `[530, 16, 470, 385]`, and `[16, 420, 990, 585]`) with `flipY = false`, `SRGBColorSpace`, and `anisotropy = 4`.
- Renders each volume's variant (`ivory`, `black`, `crimson`), halftone dot matrix, `RASHMI PATHAK` imprint, `VOL. XX` badge, accent stripe, stack footer bar, and custom geometric motif (`provenance`, `markets`, `forecast`, `fraud`, `kanban`, `crm`, `author`).

### C. 60fps WebGL Performance Architecture
- **Baked Ground Shadows**: `<ContactShadows frames={1} resolution={256} />` bakes the shadow map once on mount instead of re-rendering 17 skinned meshes into a blur FBO every frame.
- **Offscreen Canvas Gating**: Both canvases wrap `<Canvas>` in an `IntersectionObserver` (`rootMargin: "200px"`) controlling `frameloop={inView ? "always" : "never"}`, dropping GPU usage to `0%` when scrolled out of view.
- **Zero-Allocation `useFrame` Gating**: Matrix lerping skips untouched resting books once deltas fall below `0.001`.
- **360° Interactive Footer Edition**: [`SingleBookCanvas.tsx`](src/components/SingleBookCanvas.tsx) renders an enlarged (`scale={6.4}`) `RASHMI PATHAK` book with continuous Y-axis rotation (`delta * 0.45`) and `@react-three/drei` `<OrbitControls enableZoom={false} enablePan={false} enableDamping />` so visitors can drag to inspect both covers.
- **WebGL Fallback**: If WebGL is unavailable, [`BookVolumesSection.tsx`](src/components/BookVolumesSection.tsx) automatically renders a touch-accessible 2D vertical spine rack.

---

## ⚡ 3. 60fps Scroll, Motion & Target Cursor Engineering

### Lenis + GSAP `ScrollTrigger` Synchronization ([`SmoothScrollController.tsx`](src/components/SmoothScrollController.tsx))
- Initializes `Lenis` (`lerp: 0.12`, `smoothWheel: true`, `touchMultiplier: 1.4`) and binds `lenis.on("scroll", ScrollTrigger.update)` directly to `gsap.ticker` with `gsap.ticker.lagSmoothing(0)`.
- Registers ScrollTrigger chapter observers (`01 / 08 — OPENING` through `08 / 08 — CONTACT`) that drive the active indicator in [`Navbar.tsx`](src/components/Navbar.tsx) and the rotated vertical progress bar in [`SideChrome.tsx`](src/components/SideChrome.tsx).
- Awaits `document.fonts.ready` before calling `ScrollTrigger.refresh()` so pinned/sticky calculations never drift after condensed webfont load.

### Zero-Thrash GSAP `TargetCursor` ([`TargetCursor.tsx`](src/components/TargetCursor.tsx))
- Idle state rotates 4 CSS corner brackets around the pointer using direct `style.transform = translate3d(...) rotate(...)` inside `gsap.ticker`.
- **Cached `DOMRect` Snapping**: `getBoundingClientRect()` and `gsap.to()` are triggered **only** when the hovered target (`a`, `button`, `[role='button']`, `.cursor-target`) changes or on scroll—eliminating per-frame layout thrashing and tween allocation.

### Section-by-Section Alignment & Choreography
| Chapter | Component | Alignment & Motion Mechanics |
| :--- | :--- | :--- |
| `01` **OPENING** | [`HeroSection.tsx`](src/components/HeroSection.tsx) | Staged GSAP entrance (`clipPath: inset(0 100% 0 0)` brushstroke sweep, solid `RASHMI` + outlined `PATHAK`, radial-masked halftone field, manga character crop) + continuous `sine.inOut` yoyo float & scroll scrub parallax. |
| `—` **TICKER** | [`CrossedTicker.tsx`](src/components/CrossedTicker.tsx) | Counter-rotating diagonal marquee bands (`±1.8deg`) bridging Hero → Work and Volumes → Stack. |
| `02` **SELECTED WORK** | [`SelectedWorkSection.tsx`](src/components/SelectedWorkSection.tsx) | 2-column manga-cut panels using `.work-slant-left` (`polygon(0 0, 100% 0, 95.5% 100%, 0 100%)`) and `.work-slant-right` (`polygon(4.5% 0, 100% 0, 100% 100%, 0 100%)`) nested inside `p-[1.5px]` ink wrappers so even the diagonal seam carries a crisp `1.5px` border; hovering transitions the panel to `--charcoal`. |
| `03` **PROJECT VOLUMES** | [`BookVolumesSection.tsx`](src/components/BookVolumesSection.tsx) | 17-volume 3D library rack + full-DOM 17-row archive with independent `ExternalLink` (Live), `Github`, and Case-Study navigation controls (`e.stopPropagation()`). |
| `04` **THE STACK** | [`EveryLayerSection.tsx`](src/components/EveryLayerSection.tsx) | Progressive `position: sticky` stack (`top: 56px + idx * 56px`) from `00 LANGUAGES` through `06 SHIP` (crimson final band) so every layer's `56px` header docks cleanly at the top as you scroll. |
| `—` **SLOGAN** | [`SloganInterstitial.tsx`](src/components/SloganInterstitial.tsx) | Horizontal manga eye-crop band over scrubbed `NO FLUFF ✦ REAL SHIP` display type (`xPercent: 8 → -10`). |
| `05` **THE AUTHOR** | [`AuthorSection.tsx`](src/components/AuthorSection.tsx) | 5-panel asymmetrical numbered manga grid (`1`–`5`) with `mix-blend-multiply` artwork and `SHIPPING > SCROLLING` accent block. |
| `06` **RECEIPTS** | [`ReceiptsSection.tsx`](src/components/ReceiptsSection.tsx) | Sharp-edged bordered grid for Bluestock internship, XIE B.Tech IT (2024–2028), hackathon awards, and Ethical Hacking certification. |
| `07` **FOR HIRE** | [`ForHireSection.tsx`](src/components/ForHireSection.tsx) | Full-width crimson band with skewed `EMAIL RASHMI` CTA, GitHub, and LinkedIn links. |
| `08` **CONTACT** | [`ContactSection.tsx`](src/components/ContactSection.tsx) | Deep charcoal spread with `YOUR PROJECT.`, `mailto:`, and clipboard copy with `aria-live="polite"` feedback. |

### Accessibility & Reduced Motion
- Persistent `MOTION ON/OFF` button in [`Navbar.tsx`](src/components/Navbar.tsx) + automatic `prefers-reduced-motion` detection pauses ticker keyframes, Lenis smoothing, Three.js floats, and GSAP timelines while preserving final visible states.
- Skip-to-content link (`.skip-link`), high-contrast `:focus-visible` outlines (`3px solid var(--accent-bright)`), single `<main>` landmark, and native `<dialog>` `.showModal()` lightbox.

---

## 🔀 4. Route Transitions & 17 SSG Case-Study Pages

Clicking any Selected Work panel or Volume Archive row invokes `navigateWithTransition(href, { index, title })` in [`PortfolioContext.tsx`](src/components/PortfolioContext.tsx):
1. A full-screen editorial curtain (`--charcoal-deep` + `4px` `--accent` edge) wipes horizontally across the viewport (`xPercent: 100 → 0`).
2. `router.push(href)` navigates to `/work/[slug]`.
3. Watching `usePathname()` triggers the exit wipe (`xPercent: 0 → -100`), revealing the incoming case study without layout jump.

All **17 routes** are statically pre-rendered at build time (`generateStaticParams` + route-specific `generateMetadata` in [`src/app/work/[slug]/page.tsx`](src/app/work/%5Bslug%5D/page.tsx)), and [`CaseStudyView.tsx`](src/components/CaseStudyView.tsx) renders each project in its **own visual identity** (`study.theme` palette, bespoke architecture nodes, verified feature breakdown, real screenshots/walkthrough `<video>` demos or clearly labeled illustrative schematics, native `<dialog>` lightbox, top + bottom Live/GitHub CTAs, and circular `NEXT VOLUME` navigation).

---

## 📚 5. The 17-Volume Project Archive

| Vol. | Project | Focus | Live Demo | Source |
| :---: | :--- | :--- | :---: | :---: |
| `01` | **VERIDEX** | C2PA Media Provenance Recovery (TrustMark + PDQ + pgvector HNSW) | [Live ↗](https://veridex-ruddy-xi.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/Veridex) |
| `02` | **INVESTRA** | Salary & SIP Stock Market Learning OS (4 Terminals, 350 Case Studies) | [Live ↗](https://investra-ruby.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/Investra) |
| `03` | **AEGIS** | AI Business Risk & Decision Intelligence (LightGBM + SARIMAX + Digital Twin) | [Live ↗](https://aegis-xi-coral.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/Aegis) |
| `04` | **FRAUDSHIELD AI** | Real-Time Transaction Monitoring (XGBoost + RF + Isolation Forest + SHAP) | [Live ↗](https://fraud-shield-beta.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/Fraud-Shield-) |
| `05` | **FLOWGRID** | Multi-Tenant Collaborative Kanban & Realtime Chat Workspace | [Live ↗](https://flowgrid-gules.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/FlowGrid) |
| `06` | **SUPPORTDESK CRM** | Support & Order CRM over 14 Normalized Google Sheets + LLaMA 3.3 | [Live ↗](https://support-desk-beta.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/SupportDesk) |
| `07` | **NTRO AI CYBER FORECAST** | Network Attack Forecasting & MITRE ATT&CK SOC Decision Support | [Live ↗](https://ntro-ai-cyber-forcast.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/NTRO_AI_CYBER_FORCAST) |
| `08` | **BLUESTOCK MF CAPSTONE** | Mutual Fund ETL Pipeline, SQLite Star Schema & Risk Analytics | — | [GitHub ↗](https://github.com/Rashmi-Pathak/bluestock_mf_capstone) |
| `09` | **NEURAMESH AI** | 6-Agent Parallel AI Research Swarm (Groq) + Browser RAG | — | [GitHub ↗](https://github.com/Rashmi-Pathak/NeuraMesh-AI) |
| `10` | **EDUSPHERE** | Multi-Role School Management, Online Exams & Gemini-Assisted Grading | — | [GitHub ↗](https://github.com/Rashmi-Pathak/EduSphere) |
| `11` | **KEYBOARD BREAKER** | Neon Synthwave Arcade with 13 Playable 60fps Browser Games | [Live ↗](https://keyboardbreaker.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/Keyboard_Breaker) |
| `12` | **BUDDY AI** | Visual Coding & Learning Companion (Monaco, Judge0, ChromaDB) | — | [GitHub ↗](https://github.com/Rashmi-Pathak/BUDDY-AI-Coding-Learning-Companion) |
| `13` | **VEDA** | Research-Oriented Ayurveda Knowledge Platform with pgvector RAG | [Live ↗](https://veda-drab.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/Veda) |
| `14` | **ATTENDLINK** | Haversine Geofenced Classroom Attendance Verification & PDF/CSV Export | [Live ↗](https://attendlink.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/AttendLink) |
| `15` | **OBSIDIAN** | Real-Time Technology Intelligence across 15 Clusters & 16 Live APIs | [Live ↗](https://obsidian-lilac-mu.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/obsidian-) |
| `16` | **GHAR KA TASTE** | Full-Stack Home-Cooked Food Delivery with Chef Profiles (React + LibSQL) | [Live ↗](https://ghar-ka-taste-sooty.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/ghar-ka-taste) |
| `17` | **DESIGN PORTFOLIO** | Interactive 3D WebGL Hallway & Spatial Rooms (R3F + Three.js + GSAP) | [Live ↗](https://surabhichaudhary.vercel.app/) | [GitHub ↗](https://github.com/Rashmi-Pathak/Design-Portfolio) |

---

## 🗂️ 6. Repository Architecture

```text
src/
├── app/
│   ├── icon.png                     # Custom RP book browser tab icon
│   ├── globals.css                  # CSS tokens, 4 accent themes, slanted polygons & cursor styles
│   ├── layout.tsx                   # Root metadata, skip link & PortfolioProvider
│   ├── page.tsx                     # Main 8-chapter editorial portfolio
│   └── work/[slug]/page.tsx         # 17 statically generated (SSG) case-study routes
├── components/
│   ├── AuthorSection.tsx            # Chapter 05 — 5-panel asymmetrical manga bio grid
│   ├── BookShelfCanvas.tsx          # 17-book R3F rack, SkeletonUtils.clone & offscreen gating
│   ├── BookVolumesSection.tsx       # Chapter 03 — 17-row archive with Live + GitHub + Case Study
│   ├── CaseStudyView.tsx            # 10-section bespoke case study + native <dialog> lightbox
│   ├── ContactSection.tsx           # Chapter 08 — Mailto + clipboard copy with live status
│   ├── CrossedTicker.tsx            # Counter-rotating diagonal marquee strips
│   ├── EveryLayerSection.tsx        # Chapter 04 — 56px sticky progressive tech stack
│   ├── FooterSection.tsx            # Colophon footer with 360° draggable RP book
│   ├── ForHireSection.tsx           # Chapter 07 — Full-bleed crimson availability spread
│   ├── HeroSection.tsx              # Chapter 01 — Staged GSAP entrance + floating art layers
│   ├── Navbar.tsx                   # Persistent nav, 4 ink swatches, Motion toggle & mobile drawer
│   ├── PortfolioContext.tsx         # Theme, reduced-motion & GSAP route-wipe curtain state
│   ├── ReceiptsSection.tsx          # Chapter 06 — Experience, Education, Hackathons & Certs
│   ├── SelectedWorkSection.tsx      # Chapter 02 — Slanted manga-cut 6-project showcase
│   ├── SideChrome.tsx               # Left-edge scroll progress bar & chapter marker
│   ├── SingleBookCanvas.tsx         # 360° OrbitControls rotating footer book
│   ├── SloganInterstitial.tsx       # Scrubbed NO FLUFF ✦ REAL SHIP transition band
│   ├── SmoothScrollController.tsx   # Lenis + GSAP ticker sync & chapter ScrollTriggers
│   └── TargetCursor.tsx             # 60fps GSAP bracket cursor with cached DOMRect snapping
├── data/
│   ├── caseStudies.ts               # Central typed source of truth for all 17 volumes
│   └── portfolio.ts                 # Profile, Selected Work, Stack Layers & Receipts
└── lib/
    └── bookCoverTexture.ts          # 1024×1024 procedural UV canvas cover generator & cache
```

---

## 🚀 7. Local Development

```bash
git clone https://github.com/Rashmi-Pathak/portfolio-2.git
cd portfolio-2
npm install
npm run dev
```

Production build & local server:

```bash
npm run build
npm start
```

---

## 📬 Connect

- **GitHub**: [github.com/Rashmi-Pathak](https://github.com/Rashmi-Pathak)
- **LinkedIn**: [linkedin.com/in/rashmi-pathak-3a1a77240](https://www.linkedin.com/in/rashmi-pathak-3a1a77240)
- **Email**: [rashmipathak2006@gmail.com](mailto:rashmipathak2006@gmail.com)
