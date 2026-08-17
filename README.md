# Solar System — Interactive Orrery

A single self-contained HTML file (`solar-system.html`) that renders an interactive,
visually rich simulation of the Solar System using only the HTML5 Canvas API.
No frameworks, no CDN, no server — just open the file in a browser.

![topics](https://img.shields.io/badge/canvas-2D-blue) ![deps](https://img.shields.io/badge/dependencies-none-green)

## What's inside

- **Real ephemeris-bound motion** — planets and comets move on JPL Keplerian
  elements (J2000 + centennial rates; comets and moons via JPL Horizons), so the
  configuration matches the actual sky for any date. Earth's Moon uses a truncated
  Meeus lunar-longitude series.
- **Time control −100× … +100×** (1× = 1 simulated day per second) — run time
  forward *or backwards* from the start date (15 Aug 2026) and watch the sky unwind.
- **9 planets + Pluto**, the Galilean moons, Saturn's major moons
  (Enceladus, Rhea, Titan, Iapetus), and three famous periodic comets
  (1P/Halley, 2P/Encke, 67P/Churyumov–Gerasimenko) with Sun-driven ion and dust
  tails that grow near perihelion.
- Sun with pulsing corona, asteroid belt, 300 twinkling stars, Saturn's rings
  (Cassini division included), Great Red Spot, polar caps, Pluto's heart.
- **Camera**: scroll zoom (0.2×–20×), drag pan, click-to-focus any body,
  double-click to re-center on the Sun, top-down ↔ 3D perspective toggle,
  minimap, hover tooltips and info cards with live portraits for every body.
- **Spacing compromise**: logarithmically compressed orbits that blend toward
  true relative spacing as you zoom out.

## Controls

| Action | Effect |
| --- | --- |
| Mouse wheel / + − | zoom (0.2×–20×) |
| Drag | pan |
| Click a body | focus + info card |
| Double-click | re-center on the Sun |
| Slider | time speed, negative rewinds |
| LABELS / ORBITS / VIEW | toggle labels, orbit rings, perspective |

## Accuracy notes

Positions are accurate to arcminutes-to-degrees for 1800–2050 (JPL approximate
elements) and remain usable to about ±3000 years. Verified against real events:
the 2020 great Jupiter–Saturn conjunction, the 2024 total solar eclipse,
Halley's perihelia (1986 / 2061) and 67P's 2002 / 2021 perihelia.

Everything lives in one file so the body data structure at the top of the script
is easy to tweak.
