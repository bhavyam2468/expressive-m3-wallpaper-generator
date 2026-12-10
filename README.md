# Kaleido

A wallpaper generator for the Material 3 Expressive look: big squishy cookie shapes, bursts, clovers and blobs on a tonal background, all colored from one seed color.

I made it because most "random M3 wallpaper" tools throw a few shapes at random spots and call it a day, and half the results look broken. Kaleido picks a layout type first, places shapes by rules for that layout, fixes awkward overlaps and edges, then scores the result and keeps the best of a bunch of tries.

![Kaleido with an orbital layout on a dark navy background](docs/screenshots/main.png)

## Running it

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # one self-contained dist/index.html
npm run typecheck
```

The build is a single HTML file with the JS and CSS inlined, so you can open `dist/index.html` straight from disk or drop it on any static host. The only outside request is the Roboto Flex font from Google Fonts.

## How a wallpaper gets made

1. Pick a layout archetype. There are eight: hero + satellites, diagonal flow, triptych, corner anchor, orbital, big-field minimal, modular grid and cluster + void. "Auto" picks one from the seed.
2. Place shapes for that archetype, avoiding the clock safe area if it's on.
3. Assign shapes from the families you enabled. Tension controls how much sharp and round shapes get mixed.
4. Color everything with Material color roles from [material-color-utilities](https://github.com/material-foundation/material-color-utilities). Each shape gets checked against whatever is actually behind it (background or another shape), and swapped to a different role if it would be too low contrast.
5. Nudge shapes apart if they almost touch, and either pull them inside the frame or push them far enough off the edge that the crop looks intentional.
6. Score it on hierarchy, balance, focal point, negative space, spacing, contrast, color area and edges.

Steps 2 to 6 run up to 28 times by default (the "Search effort" slider goes to 80) and the highest score wins. Everything runs off a seeded RNG, so the same seed and settings always give the same wallpaper.

The A/B button (C) puts a plain random scatter next to it with the same seed and palette, which is roughly how the usual random generators work. The guides overlay (G) shows the thirds grid, the balance target and where the visual weight actually landed.

![A/B compare with guides turned on](docs/screenshots/compare.png)

## What you can change

- Color: seed color (or pull up to 5 seeds from an image), scheme variant (TonalSpot, Vibrant, Expressive, Neutral, Content, Fidelity, Monochrome, Rainbow, FruitSalad), 2021 or 2025 spec, light or dark, contrast level.
- Shapes: 34 shapes in six families plus random harmonic blobs, optional outline accents and colored overlap regions.
- Backdrop: surface, container, tinted, deep, gradient glow or AMOLED black, with 11 patterns (dots, waves, seigaiha, topographic, halftone, truchet, flow lines, grain and more). By default the pattern fades down as shapes cover more of the screen.
- Format: desktop ratios from 4:3 up to 32:9, phone, tablet, watch and square, in landscape or portrait. The safe area toggle keeps the lock-screen clock or desktop widget area clear and shows a fake clock over it.

![Phone format with the clock safe area](docs/screenshots/phone.png)

## Export and sharing

- PNG at 1x, 2x or 3x, or SVG.
- A JSON layout where shapes are stored as positions relative to the screen and color role names instead of hex values, plus a `dms://` link with the same data. That's meant for a live wallpaper in a desktop shell that re-colors itself with the system theme. Nothing in this repo reads that format yet.
- The whole setup lives in the URL hash, so copying the URL shares the exact wallpaper.
- Favorites (F) are saved in localStorage, up to 60.

## Keyboard

| Key | Does |
| --- | --- |
| Space | Surprise me (new seed, respects the locks) |
| M | Mutate: new seed, same archetype |
| 1 to 8, 0 | Pick an archetype, 0 for auto |
| G | Guides overlay |
| C | A/B compare |
| F | Save favorite |
| E | Export PNG |
| Ctrl+Z, Ctrl+Shift+Z | Undo, redo |

## Rough edges

The editor UI is dark only (the wallpaper can be light or dark). Big formats like 32:9 at 3x make a very large canvas, and some browsers refuse to export that. There are no automated tests yet.

Built with React 19, TypeScript, Vite and Tailwind CSS 4.
