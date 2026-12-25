# mineral-wash-editorial-print

An open-source AI Agent Skill (`SKILL.md`) that transforms any photograph or text scene concept into a **minimalist mineral-watercolor and sumi-ink editorial print** — combining cold-press cotton rag granulation, abstract geometric color-fields, negative-space cutouts, and hairline algorithmic drafting lines.

Built by [kevalin](https://github.com/kevalin). Compatible with the [Agent Skills](https://agentskills.io) standard across Claude Code, Cursor, Codex, Gemini CLI, Windsurf, Antigravity, and 40+ agent runtimes.

## Gallery

All three prints below were generated directly from everyday smartphone photos using `mineral-wash-editorial-print` on the first pass:

| Sculptural Light-Shaft Monolith | Threshold-Hero Still Life | Tea-Stained Diagonal Sunbeam |
| :---: | :---: | :---: |
| ![Monolith Underpass](examples/monolith-underpass.jpg) | ![Dirty Coffee Print](examples/dirty-coffee-still-life.jpg) | ![Sunlit Cafe Print](examples/sunlit-cafe-interior.jpg) |
| `Micro-Anchor` · Slate Mist & Storm Indigo | `Threshold-Hero` · Mineral Teal & Amber | `Micro-Anchor` · Slate Blue & Coral Terracotta |

---

## Quick Start

### 1. Install via `npx skills` (Recommended)

```bash
npx skills add kevalin/mineral-wash-editorial-print
```

Or clone directly into your agent's local skills directory:

```bash
# Cross-agent standard (~/.agents/skills) or Claude Code (~/.claude/skills)
git clone https://github.com/kevalin/mineral-wash-editorial-print.git ~/.agents/skills/mineral-wash-editorial-print
```

### 2. Use It

Attach any photo (including iPhone `.heic` originals) or describe a scene in plain text:

```text
Use mineral-wash-editorial-print on this photo.
```

```text
Use mineral-wash-editorial-print to create a 16:9 desktop wallpaper of a solitary wooden boat on a snowy winter river, with a tiny pencil note "Winter Solstice" in the bottom-right margin.
```

```text
Use mineral-wash-editorial-print (p5.js code branch) to build an interactive generative print of a frost thicket under a steel-blue and lichen-sage wash.
```

---

## Why Not a Watercolor Filter?

Traditional photo-to-watercolor filters and naive `img2img` prompts fail because they preserve **100% of camera clutter** — turning street signs, trash bins, background buildings, and complex textures into muddy pastel noise.

`mineral-wash-editorial-print` enforces **Subtractive Semantic Re-Composition**:

1. **Discard 75–85% of literal background clutter** and collapse the environment into **1 of 5 disciplined color-field geometries** (`Monolith Slab`, `Organic Orb`, `Stacked Wet-Seam Slabs`, `Torn Horizontal Bands`, or `Tea-Stained Bloom Frame`) floating inside an `8%–14%` uneven `#F4EEE2` cotton rag margin.
2. **Route subject scale intelligently (`ScaleRoute`)**:
   - **`Micro-Anchor (<3%–5%)`** for landscapes, street scenes, and architecture — distills crowds into 1–2 crisp sumi-black silhouettes.
   - **`Threshold-Hero (18%–34%)`** for iconic objects, pets, and botanicals — anchors the hero across the lower wash edge so its base spills onto bare paper.
   - **`Portrait-Hero (Facial Safety Mode)`** for close-up portraits and couples — models faces with translucent warm sienna/peach glazes and paper-white highlights while forbidding harsh dark ink lines across facial features.
3. **Collide organic pigment physics with algorithmic precision**:
   - Cold-press valley flocculation, coffee-ring wet-edge pooling, and micro-spatter droplets;
   - `6–18` hairline ruled graphite drafting chords overshooting the wash edge onto bare paper;
   - Double-exposure black + paper-cream (`#F4EEE2`) botanical stems and `1px` angular polygonal contour halos.
4. **6-Point Visual Verification Gate**: Every generated image or canvas render is audited against margin, abstraction, granulation, threshold breakout, portrait safety, and 2-pigment palette discipline before delivery.

---

## Supported Output Modes

- **Connected Image Generator / MCP** (Gemini / Nano Banana, OpenAI `gpt-image-1`, Flux, Replicate): Automatically routes reference images (`Threshold-Hero` likeness vs. `Micro-Anchor` text-only) and audits the rendered output.
- **Prompt Delivery Mode** (Text-only environments): Outputs the **4 Essence Tokens**, a **Full Natural-Language Master Prompt**, and a **Compact Midjourney v6/v7 Prompt** (`--ar`, `--style raw`, `--iw`, `--no`).
- **Procedural `p5.js` Code Branch**: Includes a standalone, zero-dependency physical watercolor engine in [`assets/p5js-mineral-starter.html`](assets/p5js-mineral-starter.html) implementing multi-octave cotton paper tooth, signed-distance capillary deckle capture, and Beer-Lambert nonlinear pigment absorption.

## Repository Layout

```text
mineral-wash-editorial-print/
├── SKILL.md                                    # Core agent workflow & 6-point verification gate
├── references/
│   └── printmaking-and-code-grammar.md         # 12 compositional archetypes & p5.js optical physics
├── assets/
│   └── p5js-mineral-starter.html               # Standalone runnable 800×1200 p5.js starter template
├── examples/                                   # Sample final outputs (no source photos included)
└── LICENSE                                     # MIT
```

## Lineage & Inspiration

Inspired by the negative-space discipline of Japanese *shin-hanga* woodblock printmaking, physical cold-press mineral watercolor granulation, architectural pen-plotter drafting, and contemporary `p5.js` generative printmakers (including the code-art explorations of Reza Milani). Contains zero third-party copyrighted artwork assets.

## License

[MIT](LICENSE) © 2026 Kevalin
