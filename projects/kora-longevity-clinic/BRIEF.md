# KŌRA Longevity Clinic · Architectural & Scroll-Craft Brief

## Identity & Positioning
- **Brand:** KŌRA Longevity Clinic (Zurich · New York)
- **Domain:** Private preventive longevity, cellular medicine & 140+ biomarker diagnostics
- **Language:** English (100% client-facing production site; zero portfolio, Webflow, or engine mentions)
- **Visual Direction:** Inspired by high-craft Framer longevity architecture (Longeva rhythm & surface cadence) combined with KŌRA's signature Swiss architectural warmth:
  - **Surfaces (3-state inversion):** Warm Limestone `#F3F1EC` → Tinted Travertine `#E9E4DA` → Matte Obsidian `#131210` (elevated surface `#1D1B18`)
  - **Accent:** Oxidised Bronze `#8B5E2A` & Warm Gold `#C89B5B`
  - **Typography:** `Bodoni Moda` (upright + italic bronze emphasis) + `Archivo` (clean geometric grotesque) + `Azeret Mono` (sparingly for clinical values/units only)
  - **Geometry:** Tasteful refined rounded corners (`16px–22px` editorial cards & architectural photography frames, `10px–999px` buttons, snug frosted-glass pill navbar `width: fit-content; max-width: 760px`).

## Scroll-Craft Choreography (5 Acts)
1. **Act 1 (`pin`, `span 1.35`) — Sanctuary Entrance & 4-KPI Strip:**
   - Compact floating frosted-glass pill header (`KŌRA` single-ink monogram + 4 links + `Book Consultation`).
   - Centered high-contrast serif hero (`Aging is optional. / Extend your healthspan.`) with `data-sc-cue="0 0.9 0"` (immediately visible at `y=0`), dual refined pill CTAs, and an architectural rounded sanctuary photograph (`kora-hero-sanctuary.jpg`, `20px` radius) framed cleanly in the viewport fold, followed by a 4-column hairline KPI strip (`140+` biomarkers, `96%` 12-month adherence, `8.4yr` mean Pace-of-Aging gain, `2` sanctuaries).
2. **Act 2 (`pin`, `span 2.3`) — Engineered Peak (Sanctuary Architecture → Cellular Precision Wipe):**
   - Full-bleed scroll-driven `data-sc-reveal="wipe"` transitioning seamlessly from the sunlit Zurich limestone sanctuary (`kora-longevity-interior.jpg`) into the clinical diagnostics & cellular recovery lab (`kora-biomarker-lab.jpg`), accompanied by unclipped sibling copy overlays and an elevated floating telemetry card (`Biological Age 34.2 · 8.4 yrs younger than chronological`).
3. **Act 3 (`pan`, `span 2.2`) — Clinical Protocols Horizontal Rail:**
   - Lateral `data-sc-act="pan"` gallery showcasing 6 signature clinical protocols (`Executive Baseline`, `Epigenetic Clock & Methylation`, `VO2 Max & Metabolic Flex`, `Neuro-Cognitive Mapping`, `NAD+ & Peptide Optimization`, `Whole-Body Preventive MRI`) inside `18px` rounded cards with photography, duration metadata, and interactive protocol detail modal.
4. **Act 4 (Surface Alternation: Limestone + Obsidian) — Interactive Biomarker Report & 3-Tier Memberships:**
   - Interactive **140+ Biomarker Report Explorer** (Cardiometabolic, Longevity & Epigenetic, Endocrine, Neuro-Inflammatory tabs) displaying live optimal-range progress bars + inset Obsidian Biological Age card.
   - **3-Tier Annual / Quarterly Membership Selector** on Tinted Travertine `#E9E4DA` with the center recommended tier (`KŌRA Longevity`) inverted to Matte Obsidian + bronze pill CTA.
5. **Act 5 — Private Consultation Booking & Obsidian Sanctuary Footer:**
   - Clean Zurich / New York private consultation request form with real validation & instant confirmation + architectural obsidian footer with board-certified clinical credential badge.

## Strict Craft & Guardrail Checklist
- `window.ScrollCraft.mount(document)` invoked at script startup.
- Zero visible em dashes (`—`), zero `01 / 06` section counters, zero "scroll to explore" prompts, zero `transition: all`.
- Zero portfolio/Webflow/tech copy anywhere visible on the page.
- Viewport-safe pinned Act 1 at both `1440×900` and `1280×720`.
