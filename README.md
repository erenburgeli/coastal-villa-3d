# Casa Luma — Coastal Minimalist Villa (3D)

**Live Demo:** https://erenburgeli.github.io/coastal-villa-3d/

A photorealistic, interactive 3D contemporary coastal minimalist two-story villa built as a single self-contained HTML file using **Three.js r170** (ES modules via esm.sh).

## Features
- **Architecture:** Two-story coastal minimalist villa (1 unit = 1 m), flat overhanging concrete roofs, floor-to-ceiling black-framed glass walls (0.25 m real wall thickness, recessed mullions), warm cedar soffits, cantilevered terrace, and a minimalist infinity pool.
- **Walkable interior:** Open-concept living room + kitchen with a low-profile sectional sofa (bevelled cushions), travertine coffee table, kitchen island with pendant lights, and floating wooden stairs.
- **Photorealistic rendering:** ACESFilmic tone mapping, PCF soft shadows (2048), `RoomEnvironment` PMREM IBL for realistic glass/water/metal reflections.
- **Lighting:** Golden-hour `Sky` shader sun (~12°), warm directional sun (`#ffdfb8`, 3.2) + cool hemisphere bounce, warm interior 2700K accents, and cyan underwater pool lights that come alive at night.
- **Procedural PBR materials (no external images):** Board-formed concrete, warm cedar slats, polished travertine/terrazzo, architectural physical glass (transmission/IOR), and animated pool water (custom ripple shader).
- **Controls:** Orbit (damped) + First-Person Walkthrough (`WASD` + mouse look, 1.65 m eye height, collision). Camera presets: *Exterior Hero, Poolside Dusk, Living Room Interior, Master Terrace*. Time-of-day slider (Morning → Golden Hour → Blue Hour/Night) + wireframe/blueprint toggle.

## Run locally
```bash
python3 -m http.server 4173
# open http://localhost:4173/
```
