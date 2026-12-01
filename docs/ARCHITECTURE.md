# Technical Architecture — `oscarbit.github.io`

## 1. Design Philosophy (Zero-Build, Single-File Reliability)

The portfolio is engineered as a **single self-contained `index.html`** file so that it runs identically in local browsers, Canvas previews, and GitHub Pages without bundler fragility or broken asset paths:

- **Styling:** Tailwind CSS `3.4.17` loaded via official CDN plus Google Fonts (`Inter` and `JetBrains Mono`).
- **Media & Logos:** The profile headshot is embedded as a Base64 data URI, all 16+ technology logos are rendered as inline SVGs, and `favicon.png` serves as the browser tab and Apple touch icon.
- **Static Serving:** The `.nojekyll` file instructs GitHub Pages to serve files directly without running Jekyll.

---

## 2. State & Internationalization Engine (`EN / ES`)

All visible copy lives in structured bilingual dictionaries (`i18n`, `experiences`, `projects`, `skillGroups`, `aiPillars`, `aiCapabilities`, and `educationItems`) inside an IIFE script block:

- **Language toggle (`applyLanguage(lang)`):** Updates `document.documentElement.lang`, re-hydrates all `[data-i18n]` nodes, and re-renders dynamic sections while preserving expanded accordion states (`expandedExpIds`, `expandedProjIds`) and active category filters (`currentFilter`).
- **Clipboard utility:** Uses `navigator.clipboard.writeText` with a `document.execCommand('copy')` fallback and a non-blocking in-page toast notification.

---

## 3. Conway's Game of Life (`#life`)

An interactive HTML5 `<canvas>` simulation implementing John Horton Conway's `B3/S23` cellular automaton on a toroidal grid:

- **Controls:** Play/Pause, single-step execution, Randomize (25% density), Clear, Speed slider (2–20 FPS), and Pattern presets (`Gosper Glider Gun`, `Pulsar`, `Glider Fleet`, `R-Pentomino`).
- **Pointer interaction:** Unified `pointerdown` / `pointermove` / `pointerup` handlers allow mouse and touch drawing directly on the grid.
- **Lifecycle safety:** `restartLoop()` always clears any active `setInterval` before scheduling a new frame rate, and `resizeLifeCanvas()` recalculates grid dimensions cleanly on viewport resize.

---

## 4. AI-Augmented Engineering & Governance Standards

The portfolio reflects Oscar's documented practices with **Google Antigravity**, **Gemini**, **SDD (Spec-Driven Development)**, and **KDD (Knowledge-Driven Development)**:

- **Empirical Verification First:** Auditing raw schemas, encodings, and edge cases before code generation.
- **Human-in-the-Loop Security:** Running `pip-audit` to catch vulnerable packages suggested by LLMs, pruning unused dependencies, masking PII in memory, and enforcing CIS Docker Benchmark / ISO 27001 container hardening.
- **Deterministic vs. AI Separation:** Keeping financial, inventory, and data-integrity logic strictly deterministic while using AI agents for exploration, scaffolding, testing, and documentation.
