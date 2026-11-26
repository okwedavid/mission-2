# The Timeline Pyramid — AI Insights

**PY-SECTION 2 · Mission 02 · David Okwe & Chidom Nwoke · November 2026**

A two-person project that tells the story of artificial intelligence as a glowing, clickable pyramid — 20 milestones across five layers, from ancient dreams of artificial beings to generative AI and the open question of AGI.

---

## 1. What to open first

| If you want to… | Open |
|---|---|
| **See the interactive artifact** | `index.html` — double-click it. It works offline, with no internet and no install. |
| Read the 20 four-part notes | `notes/Explanatory_Notes.docx` (or the `.md` copy) |
| Check the research behind the facts | `research/AI_Timeline_Pyramid_Research.xlsx` (sheets: Milestones, Layers, Subfields, Sources, Read me) |
| See the design plan | `design/Timeline_Pyramid_Wireframe.png` + `design/Design_Rationale.md` |
| Read the reflection and role split | `reflection/Reflection_and_Roles.docx` |
| Prepare for the defense | `defense/Defense_Prep_Guide.docx` |

**Share it:** the single file `index.html` is the whole experience — email it, send it on WhatsApp, copy it to a USB stick, or host it on GitHub Pages / Netlify. No account, server, or internet connection is required at the viewing end.

---

## 2. What is inside

```
ai-timeline-pyramid/
├── index.html                 ← THE DELIVERABLE. Self-contained interactive artifact (≈114 KB)
├── README.md                  ← this file
├── research/
│   ├── AI_Timeline_Pyramid_Research.xlsx    research workbook, 5 sheets
│   ├── AI_Timeline_Pyramid_Research.csv     flat table for reuse
│   └── Research_Notes.md                    the research narrative
├── notes/
│   ├── Explanatory_Notes.docx               20 milestones × four-part notes + glossary + sources
│   └── Explanatory_Notes.md
├── design/
│   ├── Timeline_Pyramid_Wireframe.png       labelled layout blueprint (high resolution)
│   ├── Timeline_Pyramid_Wireframe.svg       vector version
│   └── Design_Rationale.md                  the "why" behind the layout and tooling
├── reflection/
│   ├── Reflection_and_Roles.docx            role split, contribution log, individual reflections
│   └── Reflection_and_Roles.md
├── defense/
│   ├── Defense_Prep_Guide.docx              5-minute run sheet, demo script, 14 Q&As, cheat sheet
│   └── Defense_Prep_Guide.md
├── assets/                                  screenshots used in the documents and as a demo backup
└── build/                                   source files and rebuild scripts
    ├── data.json                            single source of truth for all 20 milestones
    ├── template.html                        HTML/CSS/JS source
    ├── build_html.py                        compiles template + data → index.html
    ├── build_research.py / build_notes.py / build_reflection.py / build_defense.py
    ├── build_wireframe.py                   regenerates the wireframe SVG/PNG
    ├── docx_helpers.py                      shared Word styling helpers
    └── test_ui.py                           Playwright smoke test (desktop + mobile)
```

---

## 3. The artifact

**Title:** The Timeline Pyramid — *AI: From Ancient Dreams to Everyday Reality*

**Structure.** Five pyramid layers, 20 clickable milestone nodes, each opening the same four-part note:

1. **What happened** — the event, dated and specific.
2. **Why it matters** — the reason it belongs in the story.
3. **Subfield** — where it sits in the field (machine learning, NLP, computer vision, LLMs…).
4. **Impact** — split into **industry impact** and **everyday-life impact**, as the mission requires.

| Layer | Name | Range | Milestones |
|---:|---|---|---:|
| 1 | Foundations | Pre-1950 – 1958 | 5 |
| 2 | Symbolic AI & Early NLP | 1966 – 1997 | 4 |
| 3 | Machine Learning & Deep Learning | 1986 – 2012 | 6 |
| 4 | Generative AI & LLMs | 2014 – 2022 | 4 |
| 5 | Future | Tomorrow | 1 |

**Interactions**

- **Click any node** → the detail panel updates in place (the pyramid stays visible).
- **Layer chips** → focus one layer and dim the rest; the panel lists that layer's milestones.
- **Subfield filter** → keep only the milestones from one subfield, on the pyramid *and* the filmstrip.
- **Filmstrip timeline** → every milestone in strict chronological order; click to open.
- **Search** (`/` to focus) → filter by title, subfield, or year.
- **Guided tour** → auto-advances every 7 seconds with a progress bar.
- **Keyboard** → ← → navigate, Home/End jump to the ends, Esc closes.
- **Copy link / deep links** → `#m=transformer` opens that milestone directly.
- **Progress** → visited milestones are remembered locally and marked in the timeline.
- **Legend** → every layer and subfield colour is explained, with counts.

**Design language.** Deep navy background, layered SVG pyramid with perspective and neon glow, floating particles, glass panels, a cinematic reveal, and a slow 3D tilt that responds to the pointer. A `prefers-reduced-motion` fallback removes the animation for users who need it.

---

## 4. How it was tested

`build/test_ui.py` runs a Playwright smoke test in headless Chromium at **1440×960** and **390×844**:

- 20 pyramid nodes, 5 layer chips, 20 timeline chips, 5 legend rows, 11 subfields.
- Panel shows WHAT HAPPENED / WHY IT MATTERS / SUBFIELD / IMPACT / INDUSTRY IMPACT / EVERYDAY LIFE for every opened milestone.
- Keyboard navigation, layer focus, subfield filter, search, and hash deep links all land on the expected milestone.
- Mobile: no horizontal body overflow; panel clears the sticky header.
- Zero console errors and zero page errors.

Latest run: **all assertions passed**. Screenshots are in `assets/`.

---

## 5. Rebuilding

The data lives in one file (`build/data.json`) and feeds the HTML, the research workbook, and the explanatory notes — so the three can never drift apart.

```bash
python3 build/build_html.py        # data + template → index.html
python3 build/build_research.py    # → research/ (xlsx, csv, md)
python3 build/build_notes.py       # → notes/ (docx, md)
python3 build/build_reflection.py  # → reflection/ (docx, md)
python3 build/build_defense.py     # → defense/ (docx, md)
python3 build/build_wireframe.py   # → design/ (svg, png, rationale)
python3 build/test_ui.py           # headless browser test (needs `playwright install chromium`)
```

Requires Python 3.10+ with `python-docx`, `openpyxl`, and `cairosvg` (plus `playwright` for the UI test).

---

## 6. Roles

| | David Okwe | Chidom Nwoke |
|---|---|---|
| **Role** | Squad Leader · Project Manager · Designer · Developer | Researcher · Content Writer · Co-presenter |
| **Owns** | Pyramid design, interactive build, testing, technical Q&A | Source gathering, fact-checking, the 20 notes, presentation narrative |
| **In the defense** | Drives the live demo; answers technical questions | Opens the presentation; tells the story; answers research questions |

Chidom's role is deliberately writing- and speaking-heavy rather than code-heavy: he owns the research and the narrative, and co-presents. Both members reviewed the whole project, so either can explain it.

---

## 7. Defense in one line

**5 minutes:** hook → five-layer arc → six-milestone live demo (Dartmouth 1956, AI winters, AlexNet 2012, Transformer 2017, ChatGPT 2022) → impact → close. Target 4:30 with a 2-minute emergency version in `defense/Defense_Prep_Guide.docx`.

---

## 8. Sources

Every milestone carries a source; the full list (21 references) is in the workbook's **Sources** sheet and at the end of the explanatory notes. Key anchors:

- Our World in Data — *A brief history of AI* and AI timelines.
- Microsoft Learn — *Explore AI basics: AI history*.
- Primary papers: Turing (1950), Rumelhart/Hinton/Williams (1986), Krizhevsky et al. (2012), Goodfellow et al. (2014), Vaswani et al. (2017), Brown et al. (2020).
- Reuters / UBS (2023) for the ChatGPT 100-million-user estimate — cited as an **estimate**, not an audited count.

---

## 9. Submission checklist

- [x] Interactive artifact with ≥15 milestones (20 delivered), covering history, major advances, and subfields (ML, generative AI, LLMs, NLP, computer vision, robotics, game AI, expert systems, field history).
- [x] Each event's explanation states **industry impact** and **everyday-life impact**.
- [x] Clickable, filterable, searchable, keyboard-navigable, and visually engaging.
- [x] Legend for layers and subfield colours.
- [x] Title and a one-paragraph introduction.
- [x] Shareable digitally: one self-contained offline HTML file.
- [x] Four-part note structure for every milestone.
- [x] Research document (workbook + CSV + markdown).
- [x] Pyramid design mockup (wireframe PNG/SVG + rationale).
- [x] Reflection on each member's contribution.
- [x] Role assignment suited to Chidom.
- [x] Defense preparation guide.
