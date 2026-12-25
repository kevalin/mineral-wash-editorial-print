---
name: mineral-wash-editorial-print
description: Use when transforming, reimagining, or stylizing any photo, image, or text scene concept into a minimalist mineral-watercolor and sumi-ink editorial print, poetic color-field illustration, or generative p5.js/Canvas printmaking artwork.
license: MIT
metadata:
  author: kevalin
  version: "1.0.0"
---

# Mineral-Wash Editorial Print

## Overview

Transform any input image or text scene concept into a gallery-grade minimalist mineral-watercolor and sumi-ink print through **subtractive semantic re-composition**: discard 75–85% of literal camera clutter, collapse the environment into **one granulated geometric watercolor field** floating inside generous raw cotton rag margins, and distill foreground subjects into **graphic ink, double-exposure botanicals, or micro-scale silhouettes** breaking across the wash's lower threshold.

Encode physical printmaking and generative drafting primitives directly. Do not rely on living artist names (many generators strip or misinterpret them) and do not apply a full-bleed photo-tracing watercolor filter.

---

## Step 0: Normalize Input & Lock Framing

1. **Image Format Pre-Check**: If an image is provided in a format your vision tool cannot read directly (such as iPhone `.heic`, `.avif`, `.tiff`, or `.bmp`), convert a temporary JPEG copy first (`sips -s format jpeg` on macOS, `magick` / `ffmpeg`, or Python `Pillow`) before inspecting. Never guess unseen image contents.
2. **Text-Only Concept Input**: If the user provides only a text scene, poem, or mood with no input image, skip image inspection and derive the 4 Essence Tokens in Step 1 directly from the text's subject, atmosphere, and spatial horizon.
3. **Aspect Ratio (`AspectLock`)**: Default to **`Vertical 2:3`** (`800×1200`). When the user specifies another ratio (`16:9` desktop wallpaper, `1:1` square, `3:4` social card, `9:16` mobile), adapt the color-field orientation accordingly (e.g., wide panoramic slabs or horizontal torn bands for `16:9`, centered block/orb for `1:1`) while keeping an `8%–12%` uneven bare `#F4EEE2` paper border on all four sides.
4. **Typography Rule**: Default to **zero text, zero letters, zero signage** (strip street signs, shop banners, QR codes, and printed napkin text). **Exception**: Only if the user explicitly asks to keep a title, date, or shop name, render it as understated archival pencil marginalia or clean editorial serif outside the wet wash.

---

## Step 1: Deconstruct into 4 Essence Tokens

Extract only these 4 structural decisions (discarding literal background clutter, complex lighting, and camera depth-of-field):

1. **`ScaleRoute`** (choose by subject framing and likeness need):
   - **Wide / Landscape / Architecture / Street** → **`Micro-Anchor (<3%–5% area)`**: compress people, animals, boats, or houses into **1 solitary figure or a quiet pair (`1–2` max; distill crowds into a lone figure)** rendered as crisp sumi-black silhouettes (`#181715`) or tiny terracotta-roofed accents along the lower horizon, letting the mineral wash dominate 75%+ of the sheet.
   - **Close-Up Object / Pet / Floral / Still-Life** → **`Threshold-Hero (18%–34% area)`**: anchor the simplified ink-and-wash hero across the lower wash boundary so its upper form sits against the mineral slab while its base, saucer, stems, or folds spill outward onto bare cotton paper. Preserve core silhouette and untouched paper catchlights.
   - **Close-Up Human Portrait / Couple / Group** → **`Portrait-Hero (20%–38% area, Facial Safety Mode)`**: anchor heads and upper shoulders against a calm mineral wash block while lower garments dissolve into sparse dry-brush contours on bare paper. **Facial Safety Guardrail**: model faces with translucent warm sienna/peach glazes and untouched bare-paper highlights; **never** draw dark sumi-ink lines across noses, teeth, philtrums, or cheek shadows (use delicate warm sepia-graphite hairline accents strictly on eyelashes, glasses, hair strands, and collars). Route drafting chords cleanly around faces and eyes.
2. **`FieldGeometry`** — select 1 of the 5 color-field structures in Step 2 matching the scene's spatial rhythm.
3. **`MineralPalette`** — select 1 of the 6 low-count mineral pigment systems in Step 2 matching emotional temperature (at most 2 wet-in-wet wash pigments + 1 sumi/sepia ink + 1 focal accent under `5%` area).
4. **`GroundGrammar`** — translate the lower foreground into 1 graphic ground motif from Step 2.

---

## Step 2: Select Visual Primitives

### A. 5 Background Color-Field Geometries (Framed by `8%–14%` Bare Paper `#F4EEE2`)

| Geometry | Visual Structure | Best Input Match |
| :--- | :--- | :--- |
| **1. Monolith Slab** | Single rounded or ragged-edge watercolor block occupying 70–82% of the frame; bottom edge often tilts or curves up on one side to open a bare-paper wedge (or carves a negative-space light shaft). | Portraits, pets, still-lifes, cliffs, architectural columns |
| **2. Organic Orb / Cloud** | Giant slightly irregular hand-painted circle or asymmetric dual-pigment cloud mass floating above a low horizon wash. | Sunlit/moonlit moods, centered icons, animals in motion |
| **3. Stacked Wet-Seam Slabs** | 3–4 rounded color-field blocks stacked sequentially; adjacent wet edges overlap by `8–16px` to form a darker wet-on-wet glaze seam. | Layered mountains, meadows, sea-to-sky horizons, stratified drinks |
| **4. Torn Horizontal Bands** | 5–8 brush-pulled watercolor strips separated by ragged bare-paper gaps; middle gap carries 20–50 parallel curved blue/rust wind filaments. | Rolling hills, farmland, coastal waves, venetian-blind light |
| **5. Tea-Stained Bloom Frame** | Damp wash block with a burnt-sienna capillary stain rim, inside which a warm coral-terracotta pigment cloud blooms diagonally inside a cool slate-blue field. | Slanted window light, sunsets, autumn trees, storm-light interiors |

### B. 6 Mineral Pigment Systems (Transparent Flocculation on `#F4EEE2` Cotton Rag)

| System | Primary & Wet-in-Wet Companion Wash | Ground / Secondary Note | Focal Pop (`<5%` area) |
| :--- | :--- | :--- | :--- |
| **Vermilion & Sage** | Coral-vermilion `#D85830` + burnt sienna `#BC4222` | Pale mint-sage dry wash `#B4D4C6` | Velvet sumi `#1A1816` |
| **Mineral Teal & Poppy** | Smoky turquoise-teal `#40868A` + sea-sage `#609892` | Moss-olive grass wash `#6E8E74` | Crimson `#CF2E2A` or amber `#BC4222` |
| **Prussian Night & Sun** | Deep Prussian indigo `#103A68` bleeding into moss-viridian `#467458` | Violet-grey dry pen hatch `#5A5478` | Flat vermilion sun `#E45A30` |
| **Frost Blue & Lichen** | Dusty steel-blue `#6286A6` diffusing into lichen-sage `#82B290` | Pale silver snow streak `#C6CED8` | Ice-blue berry dots `#8EA8C6` |
| **Tuscan Emerald** | Malachite emerald `#2E8258` + celadon `#589E74` | Straw-ochre `#CCB882` & olive `#969C6C` | Terracotta roof `#C25636` |
| **Slate Mist & Shore** | Atmospheric slate `#4E7690` + storm indigo `#2C4C66` | Dry-brush sea/mist `#7CA69A` | Charcoal `#1E2022` + glint `#D85830` |

### C. Foreground Motifs & Generative Drafting Devices (Include 2–4 per Artwork)

- **Capillary Deckle & Flocculation (REQUIRED)**: Heavy cold-press granulation (`paper valleys` darker, `cotton peaks` luminous), coffee-ring wet-edge darkening, cloudy water-bloom backruns, and tiny detached micro-spatter droplets just outside the ragged wash edge.
- **Etched Hairline Drafting Chords (REQUIRED)**: 6–18 ultra-fine (`0.35–1.0px`) ruled graphite lines and wide-radius Bézier arcs slicing diagonally across the watercolor mass and overshooting `15–40px` onto the bare paper margin (never crossing human faces/eyes).
- **Double-Exposure Intertwined Stems**: Recursive sumi-black twigs interwoven with thicker **paper-cream (`#F4EEE2`) negative-space twigs** rising across the lower wash boundary.
- **1px Angular Polygonal Contour Halo**: A loose, hand-drafted 1px geometric ink polyline hovering `8–16px` outside the silhouette of a tree, shrub, vessel, or organic focal mass.
- **Negative-Space Paper Cutouts**: Crisp untouched `#F4EEE2` cutouts inside the wash for moons, pendant lamp domes, sunlit pathways, or diagonal shafts of light.
- **Graphic Ground Vocabulary** (pick 1):
  - *Broken contour-furrow ink arcs* sketching rolling ridges, saucers, or minimal furniture directly on bare paper;
  - *Multi-directional dry-pen grass cross-hatching* paired with **horizontal stacked violet or charcoal dry-marker bars** for flat cast shadows;
  - *Paper-cut crimson poppies* (flat scalloped red petal fan + bold offset solid-black seed head on hair-thin stems);
  - *Bell-curve stippled charcoal pebble drift* + *translucent ice-blue/cream dew circles (`3–18px`)* fading into bare paper.

---

## Step 3: Compile Output for Target Backend

### Branch A: Image Generation Tool / MCP or Prompt Delivery

Assemble the prompt as clean flowing paragraphs (fill `{slots}` from Steps 0–2; omit section headers so generators never render headings as poster text):

```text
{AspectLock, e.g. Vertical 2:3} archival fine-art print on warm unbleached cold-press cotton rag paper (#F4EEE2) with visible microscopic cellulose fibers and a generous uneven 10% bare paper border on all four sides.

Occupying the {dominant zone, e.g. upper three-quarters}, a {FieldGeometry description} painted in heavily granulated transparent mineral watercolor ({MineralPalette color names + hex codes}), featuring authentic cold-press flocculation, cloudy wet-in-wet water blooms, a crisp ragged capillary deckle edge with coffee-ring pigment pooling, and tiny micro-spatter droplets just outside the boundary. {Optional: negative-space bare-paper cutouts or a small flat hard-edged vermilion sun disc.}

Sliced delicately by {8–14} ultra-fine hairline ruled graphite drafting lines and subtle wide Bézier arcs crossing diagonally through the watercolor field and extending 25px out onto the bare cotton paper margin{, routed cleanly around any faces}.

Anchored across the lower threshold of the watercolor field and spilling outward onto the bare ivory paper below, {Portrait-Hero / Threshold-Hero / solitary Micro-Anchor distilled from input}, accompanied by {GroundGrammar + selected devices such as double-exposure black-and-cream twigs / 1px angular polygonal contour halo / translucent dew circles}.

Flat 2D printmaking scan, poetic minimalist editorial illustration, crisp vector ink linework against organic mineral watercolor granulation. {No text, no typography, no letters,} no 3D desk mockup, no paintbrushes or palette props, no chaotic rainbow paint splashes or drips, no photographic depth-of-field blur, no edge-to-edge full-bleed background.
```

- **Reference-Image Routing**:
  - For **`Threshold-Hero` / `Portrait-Hero`**: pass the source image for subject/facial likeness only and explicitly instruct the generator to **discard 100% of the photo's original background**. (On high-stickiness img2img tools like Flux Redux or Midjourney, crop tightly to the subject or set low image weight such as `--iw 0.65`.)
  - For **`Micro-Anchor`**: generate from text prompt alone (no reference image) so the model constructs abstract color-field slabs rather than tracing camera backgrounds.
- **Text-Only / Prompt Delivery Mode**: When no image-generation tool is connected (or if the generator is temporarily unavailable), output:
  1. **4 Essence Tokens** (`ScaleRoute`, `FieldGeometry`, `MineralPalette`, `GroundGrammar` + `AspectLock`)
  2. **Full Natural-Language Master Prompt** (for Gemini / Nano Banana, OpenAI `gpt-image-1`, Flux)
  3. **Compact Midjourney Prompt** (`<85` words using descriptive mineral pigment names instead of `#HEX` codes, ending with `--ar {W:H} --style raw --no 3d mockup, paintbrush, palette, text, splash, blur`)

### Branch B: Procedural `p5.js` / HTML5 Canvas Code

When the user asks for executable generative code (`p5.js` / Canvas), read [`references/printmaking-and-code-grammar.md`](references/printmaking-and-code-grammar.md) and adapt [`assets/p5js-mineral-starter.html`](assets/p5js-mineral-starter.html) — never approximate watercolor with naive low-alpha circles.

---

## Step 4: 6-Point Visual Verification Gate

When an image or canvas render is produced, inspect the output image visually against all 6 checks before delivering:

1. **Breathing Margin**: All 4 outer edges preserve `8%–14%` bare `#F4EEE2` cotton paper with a ragged capillary wash perimeter (never full-bleed to canvas edges, never a 3D tabletop photo of paper).
2. **80% Background Abstraction**: Camera clutter and unwanted signage are gone, replaced by **one** cohesive mineral color-field geometry.
3. **Mineral Granulation over Airbrush**: Wash interior exhibits cloudy flocculation, water-bloom backruns, and wet-edge pooling rather than smooth digital gradients or stock-art rainbow splatters.
4. **Threshold Breakout**: Foreground subject/botanicals straddle the wash threshold, bridging the mineral field and bare paper.
5. **Drafting & Portrait Discipline**: Hairline ruled/curved drafting chords overshoot the wash edge; any human faces remain warm, clean, and free of harsh black ink lines across noses/teeth or stray chords across eyes.
6. **Palette Discipline**: At most 2 harmonious wash pigments + sumi/sepia ink + 1 restrained focal accent (`<5%` area).
