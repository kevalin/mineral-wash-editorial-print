# Generative Printmaking Visual Grammar & `p5.js` Physics Reference

This reference documents the compositional archetypes and procedural rendering equations behind `mineral-wash-editorial-print`, synthesizing traditional East Asian *shin-hanga* woodblock negative space, European mineral watercolor physics, and contemporary algorithmic pen-plotter drafting.

---

## Part 1: 12 Compositional Archetypes for Scene Translation

Use these universal structural archetypes to map messy real-world inputs onto disciplined 2D editorial prints:

| Archetype | Color-Field Structure | Threshold Foreground & Graphic Tension | Ideal Source Scenes |
| :--- | :--- | :--- | :--- |
| **A1 · Solar Orb & Thicket** | Giant warped coral-vermilion orb above a soft mint-sage dry-brush horizon strip | Double-exposure black + paper-cream thicket rising across lower orb; wide Bézier chords; `<2%` lone motion silhouette | Open meadows, runners, cyclists, horses, sunset horizons |
| **A2 · Teal Monolith & Poppies** | Tall rounded smoky-teal slab with internal salt-bloom mottling | 3–5 flat paper-cut crimson poppies with offset velvet-black seed heads + woody shrub framed by a `1px` angular polygonal halo | Garden close-ups, floral portraits, botanical parks |
| **A3 · Torn Bands & Wind Filaments** | 6–7 torn emerald watercolor bands; open misty central gap carrying 40 curved blue/rust contour threads | Rolling ochre/olive hill bands, tiny terracotta-roofed cottage with cypresses, white-blossom tree with bare-paper sunlit path behind trunk | Countryside vistas, vineyards, terraced hills, villages |
| **A4 · Wet-in-Wet Frost Thicket** | Rounded block diffusing dusty steel-blue seamlessly into lichen-sage green | Pale silver snow drift; intertwined black + thick cream stems lower-left with ice-blue berry spheres; swaying golden-olive oat grasses lower-right | Winter woods, misty mornings, lakeside reeds |
| **A5 · Rain-Streaked Indigo & Twin Trees** | Ragged storm-indigo block with sweeping diagonal curved rain/brush streaks | Twin white-blossom trees linked canopy-to-canopy by hanging blue/violet thread arcs; bold horizontal violet dry-marker cast shadows | Rainy days, two friends/trees, melancholic dusk |
| **A6 · Mist Monolith & Pebble Shore** | Crisp tall slate-blue slab above 5 horizontal dry-brush lagoon bands | Slender coastal reeds with cream/coral seed tips; translucent ice-blue dew orbs; bell-curve stippled charcoal pebble drift fading into bare paper | Beaches, lakeshores, harbors, calm seascapes |
| **A7 · Furrow Ridge & Solitary Gazer** | Tall ragged celadon-sage monolith slab | Double-exposure thicket lower-left; flowing broken black contour-furrow hill lines on bare paper; `<2%` solitary standing human silhouette facing the wash | Mountain summits, lone travelers, desert dunes |
| **A8 · Dual-Cloud Night & Flat Sun** | Asymmetric Prussian-blue cloud bleeding into viridian-moss on the right | Crisp flat vermilion sun disc nested inside dark wash and sliced by ruled chords; swirling blue-green canopy tree with `1px` angular halo; violet grass hatching | Night skies, eclipses, campfires, twilight parks |
| **A9 · Lunar Cutout & Winter Canopy** | Tall oval slate-blue dome with a crisp **bare-paper full moon cutout** | Swirling ochre-violet tree crown + bare winter bush dotted with white snow spheres; sienna cross-hatched meadow | Moonlit nights, autumn-to-winter transitions |
| **A10 · Stacked Wet-Seam Slabs** | 4 rounded horizontal slabs (slate → celadon → olive → sand) overlapping `12px` to create dark wet glaze seams | White-blossom tree or wild poppy meadow spanning slabs 2–4; horizontal blue/charcoal marker shadow bars | Stratified cliffs, fjords, layered valleys, layered beverages |
| **A11 · Tea-Stained Diagonal Sunbeam** | Damp rectangular slab with burnt-sienna capillary rim; warm coral-terracotta light blooming diagonally into slate-blue shadow | Architectural perspective drafting chords overshooting margin; bare-paper lamp/window cutouts; dry-brush ochre counter/ledge with 1 quiet reader silhouette | Cafe interiors, sunlit rooms, window architecture |
| **A12 · Sculptural Light-Shaft Monolith** | Storm-indigo architectural slab carved by a curved bare-paper skylight arch and a sharp diagonal bare-paper floor sunbeam | Smooth blank architectural column; backlit striding silhouette with hatched bar shadow balanced against a still silhouette in shadow; 1 minuscule vermilion glint dot | Brutalist architecture, museum halls, street light-and-shadow |

---

## Part 2: Procedural `p5.js` Physical Rendering Architecture

When executing **Branch B** (`p5.js` / Canvas), start directly from [`../assets/p5js-mineral-starter.html`](../assets/p5js-mineral-starter.html). Never stack low-alpha circles (`fill(r, g, b, 15)`), which produce smooth digital airbrush blobs devoid of cold-press grain.

### Core Physical Equations Used in `p5js-mineral-starter.html`

1. **Multi-Scale Cold-Press Cotton Rag Heightmap (`paperTooth`)**:
   - Synthesize per-pixel height `tooth = 0.35 * fbm(x * 0.012, y * 0.012, 3) + 0.38 * noise2(x * 0.095, y * 0.095) + 0.27 * hash2(x, y, seed)` over warm rag `[244, 238, 226]`.
   - Overlay ~300 short curved Bézier cellulose fibers (`4–14px` in pale ochre, umber, and cream) plus ~200 micro mineral flecks.

2. **Signed-Distance Capillary Deckle & Spatter Boundary**:
   - Define any color-field shape via `sdfFn(x, y, fn, fn2)` where `d < 0` is inside the wet wash and `d > 0` is bare paper.
   - Near the boundary (`-3.5 < d < edgeBleed`), perturb `d` by `(tooth - 0.5) * 7.2 + (noise2(x * 0.21, y * 0.21) - 0.5) * 5.8 + (rand - 0.5) * 2.4`.
   - For `0.2 < dPerturbed` while `d < edgeBleed`, deposit detached micro-spatter droplets wherever `rand > 0.85 && tooth < 0.55`.

3. **Flocculation, Backrun Blooms & Beer-Lambert Pigment Absorption**:
   - Compute internal pigment concentration `density` from domain-warped FBM clouds, an exponential perimeter coffee-ring `exp(-abs(d + 1.2) / 5.5) * edgePool`, and paper-valley flocculation `((1 - tooth) * 0.45 + (1 - fineNoise) * 0.35 - 0.42) * granulation`.
   - For radial water blooms, clamp normalized radius `norm = Math.max(0, dist / r + (mottleMid - 0.5) * 0.5)` (clamping `>= 0` prevents dark pinhole artifacts at bloom centers!) and apply `-exp(-norm * norm * 1.55) + exp(-pow((norm - 0.9) / 0.22, 2)) * 0.2`.
   - Composite pigment `(pigR, pigG, pigB)` onto paper `(baseR, baseG, baseB)` nonlinearly via Beer-Lambert transmittance:
     ```js
     const tR = Math.pow(Math.max(0.02, pigR / 255), density * 1.18);
     const tG = Math.pow(Math.max(0.02, pigG / 255), density * 1.18);
     const tB = Math.pow(Math.max(0.02, pigB / 255), density * 1.18);
     const matteLift = density * 0.045;
     outR = baseR * tR + (pigR - baseR * tR) * matteLift;
     outG = baseG * tG + (pigG - baseG * tG) * matteLift;
     outB = baseB * tB + (pigB - baseB * tB) * matteLift;
     ```

4. **Double-Exposure Stems & `1px` Angular Polygonal Halo**:
   - Alternate recursive `curveVertex` botanical stems between sumi-black `[24, 23, 22]` (`strokeWeight 1.4–2.5`) and paper-cream `[246, 240, 229]` (`strokeWeight 2.4–3.6`).
   - To draw the signature `1px` angular contour halo around any tree or focal cluster, bin outer points into 18–24 polar sectors around the cluster centroid, offset each sector's maximum radius outward by `12–16px`, and connect with an unsmoothed `0.95px` `beginShape() / vertex()` polyline.
