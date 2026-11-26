# Design Rationale — The Timeline Pyramid

**Deliverable:** Tier 2 wireframe/mockup + tooling and interaction plan
**Course:** PY-SECTION 2 · Mission 02
**Team:** David Okwe & Chidom Nwoke · November 2026

---

## 1. The visual narrative

The pyramid is not decoration; it is the argument. The wide base represents the **accumulated foundations** — mythology, philosophy, early computing, and the first symbolic programs. Each narrowing layer above represents a **stage of progress**, with the field becoming more specialised and more powerful. The apex is not a finish line; it is the **open question** — generative AI, large language models, and AGI.

The five layers are:

| Layer | Name | Year range | Milestones |
|---:|---|---|---:|
| 1 | Foundations | Pre-1950 – 1958 | 5 |
| 2 | Symbolic AI & Early NLP | 1966 – 1997 | 4 |
| 3 | Machine Learning & Deep Learning | 1986 – 2012 | 6 |
| 4 | Generative AI & LLMs | 2014 – 2022 | 4 |
| 5 | Future | Tomorrow | 1 |

**Why thematic layers rather than strict chronological bands?** The mission's suggested scheme groups milestones by subfield and stage of progress, not by equal time slices. The pyramid makes the *conceptual* structure visible; the chronological filmstrip below the pyramid gives the *strict* order. The legend explains this so the audience does not read the overlap as a mistake.

## 2. Layout grid

- **Desktop (≥1080px):** a two-column stage. Left column = the pyramid (about 60% of the width). Right column = a fixed detail panel (about 40%). The timeline filmstrip and the legend sit below the stage.
- **Tablet / small laptop (760–1080px):** the stage collapses to one column. The pyramid is centred at a maximum width of 780px; the detail panel stacks below it.
- **Mobile (<760px):** the pyramid becomes a **720px swipeable scene** inside a horizontally scrolling viewport. This keeps the year labels and tap targets readable instead of shrinking the whole pyramid to 360px. The detail panel stacks below; a `scroll-margin-top` keeps it clear of the sticky header.
- **Vertical rhythm:** hero → stage → timeline → legend → footer. The pyramid is the first interactive element after the hero, and the "Start the journey" button jumps straight to it.

## 3. Tooling choice

**Choice:** a single self-contained HTML page (inline CSS + inline JavaScript + inline SVG).

**Why:**
- It works offline, which matters for a classroom defense with unreliable Wi-Fi.
- It is one file to share by email, WhatsApp, or USB — no account, no deployment, no dependencies.
- It can still be hosted on GitHub Pages or Netlify in one step if a permanent link is needed.
- It gives full control over the pyramid geometry, the 3D tilt, the glow, and the clickable detail panel.
- It is testable with a headless browser at desktop and mobile sizes.

Canva, Prezi, and Figma are excellent for static or presentation-first artefacts, but they make the "each event is clickable and reveals a four-part note" requirement harder to deliver as a shareable, responsive experience. The HTML approach keeps the interaction and the content in one file.

## 4. Interactions

| Interaction | What happens | Why |
|---|---|---|
| Hover a node | The node glows, the layer lifts, and a tooltip shows the year, title, and subfield. | Preview before committing to a click. |
| Click a node | The right-hand panel updates in place with the four-part note. | The pyramid stays visible; the story stays in context. |
| Click a layer chip | The other layers dim; the panel shows a layer overview with its milestones. | Explains the structure and gives a second navigation path. |
| Click a subfield chip | Matching nodes and timeline chips stay lit; the panel lists the matching milestones. | Shows how subfields cut across layers. |
| Search | Filters the pyramid and the filmstrip; Enter opens the first match. | Fast access for a 20-item dataset. |
| Timeline filmstrip | Click a chip to open it; the active chip scrolls into view. | Strict chronological order. |
| Guided tour | Auto-advances every 7 seconds with a progress bar. | A hands-free demo for the defense. |
| Copy link / hash | Each milestone has a deep link (`#m=transformer`). | Shareable, testable, and lets the presenter jump to a specific node. |
| Keyboard | ← → navigate, Home/End jump, `/` focuses search, Esc closes. | Accessibility and presenter control. |

## 5. Colour and type

- **Background:** deep navy/black with slow-moving cyan, violet, and magenta orbs; a subtle grid and noise layer.
- **Layers:** blue (Foundations) → violet (Symbolic AI) → amber (Machine Learning) → fuchsia (Generative AI) → gold (Future). The spectrum reads as a progression from cool foundations to warm, open possibility.
- **Nodes:** glassy dark orbs with a coloured ring and a glow; the year sits inside the orb. The ring colour is the **primary subfield**, which is explained in the legend.
- **Type:** system sans-serif for UI and body; an italic serif for the big year numerals and the hero's "Timeline"; monospace for years, counts, and technical labels.
- **Glass panels:** semi-transparent dark surfaces with a thin border and a soft inner glow. The detail panel uses a solid sticky footer so the navigation is always legible.

## 6. Accessibility and resilience

- Every node is a real `<button>` with an `aria-label`; the SVG bands are decorative and hidden from assistive technology.
- Visible focus states, keyboard navigation, and a reduced-motion media query.
- The panel is `aria-live="polite"` so screen readers announce updates.
- The page works without external fonts, images, or network requests.
- The layout was tested at 1440×960 and 390×844 with no console errors and no horizontal body overflow.

## 7. Wireframe

The wireframe below is the Tier 2 deliverable: it shows the layer placement, the clickable detail area, the legend, the timeline, and the numbered interactions. The final visual styling is intentionally richer; the structure is the same.

![Timeline Pyramid wireframe](Timeline_Pyramid_Wireframe.png)

**Files:** `Timeline_Pyramid_Wireframe.svg` (vector) · `Timeline_Pyramid_Wireframe.png` (high-resolution export).
