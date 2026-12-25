# Sakura Crossing

▶ **Live:** https://thirteenhere.github.io/SakuraCrossing/

Pixel-art sakura railroad crossing by the ocean.

Made with ❤️ by Thirtéèn

---

A pixel-art sakura railroad crossing by the ocean, drawn dot-by-dot in one
standalone HTML file — no libraries, no build step, works offline.

**Live page:** https://thirteenhere.github.io/SakuraCrossing/

## What's in the scene

- A green train passes the crossing every ~15 seconds — lights flash, barrier drops
- The sky cycles day → sunset → day; train windows and lanterns light up at sunset
- Petals fall continuously — tap the scene for a gust, drag for wind
- A code editor below types out `sakura_crossing.py` with a live terminal

## 11 graphics techniques, applied

Tap **✨ FX 11** in the page for the checklist overlay.

1. **Displacement mapping** — noise-displaced cliffs with cracks carved in
2. **Fractal trees** — sakura branches recursively split into smaller twigs
3. **Alpha masking** — ferns and vines cut out of flat cards
4. **Procedural textures** — bark, deck wood grain and cliff moss from code
5. **Soft shadows (PCSS)** — the railing shades the deck with soft penumbra stripes
6. **Ambient occlusion** — darker where cliff meets water, under canopies, pool rim
7. **Planar reflection** — the waterfall pool mirrors the cliffs and sakura
8. **Flow map** — ripples and foam follow the current outward from the falls
9. **Particle system** — mist and spray rising under the waterfall
10. **Volumetric lighting** — sun shafts catching the haze
11. **Bloom** — lanterns with flickering additive halos

## Run it locally

Just open `index.html` in any browser. Optional URL params:
`?sky=sunset`, `?sky=day`, `?fx=1` (open the techniques checklist).
