# AETHERIS

A journey beyond the visible — an interactive, five-chapter WebGL experience rendered live in Three.js and layered with cinematic generated imagery. Step beyond the familiar into a world shaped by light, motion, and atmosphere.

![AETHERIS preview](assets/aetheris-preview.png)

## What it does

- Moves a live WebGL camera through an ethereal nocturnal world as the page scrolls.
- Combines procedural architecture, lantern light, fog, drifting particles, a vast luminous moon, and a restrained bloom pipeline.
- Layers editorial typography, generated scene plates, and alpha-preserving WebP foreground elements over the 3D world, with section-specific fade and blur transitions.
- Includes chapter navigation, a responsive mobile layout, reduced-motion behavior, and a custom cursor for precise pointer devices.

## How it is made

AETHERIS is a deliberately small static site. `index.html` contains the document structure, CSS, procedural scene construction, scroll choreography, and interaction logic. A vendored Three.js r149 build provides WebGL rendering without a package manager or build step.

The architecture, gateways, lanterns, moon, terrain, fog, drifting particles, and post-processing are constructed at runtime. Optimized WebP scene plates and foreground cutouts sit in normal HTML layers, giving the page its collage-like depth while keeping the camera path and lighting live.

Display type is set in Cormorant Garamond and the interface in Inter, both self-hosted as latin-subset woff2 files so the experience carries no runtime network dependency.

## Build or remix it

The portable implementation brief in [PROMPT.md](PROMPT.md) describes the scene structure, layout system, motion language, and quality constraints needed to rebuild or reinterpret the experience.

## Run locally

From the repository root, run:

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

Then visit [http://127.0.0.1:4173/](http://127.0.0.1:4173/).

There is no build step, environment variable, analytics script, or runtime network dependency. Python is used only to serve the static files locally; any equivalent static server will work.

## Project structure

```text
aetheris/
├── index.html
├── PROMPT.md
├── README.md
├── assets/
│   └── kage-preview.webp
└── secret-pathways-assets/
    ├── fonts.css
    ├── aetheris-fonts.css
    ├── fonts/
    ├── three.min.js
    ├── generated/
    └── foreground/png/
```

## Design and attribution

AETHERIS is an original, independent design study: an ethereal, cinematic exploration of light, motion, and atmosphere. It is not affiliated with any organization or institution.

The cinematic scene plates and foreground artwork were generated for this project, then art-directed and composed with the live Three.js scene. The vendored Three.js r149 build retains its MIT license notice and copyright attribution.

## License

No license is currently granted for reuse or redistribution of the original AETHERIS code or artwork. The third-party Three.js runtime remains covered by its included MIT license notice.
