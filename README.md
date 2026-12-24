# MetroWeaver · City Metro Line Designer

An interactive browser-based metro network planner built for **Mumbai's Western Suburbs (Andheri to Borivali)**. MetroWeaver generates 3 color-coded metro lines within a configurable track budget, computes transfer-aware shortest routes using State-Space Dijkstra, and recalculates network metrics live when stations are dragged or geographical barriers (rivers, railways, protected parks) are added.

---

## Tech Stack & Engineering Decisions

| Tool / Technology | Purpose | Why This Tool Was Chosen |
| :--- | :--- | :--- |
| **HTML5 & CSS3** | Application structure, responsive dashboard, and side-by-side layout comparison view | Lightweight native layout (Flexbox/Grid) with zero external UI framework overhead |
| **Vanilla JavaScript (ES6 Modules)** | Graph engine, State-Space Dijkstra router, 3-line search-and-improve designer, live metrics | Avoids build tooling/bundlers; fast execution and direct deployment on GitHub Pages |
| **SVG (Scalable Vector Graphics)** | Interactive 2D neighborhood map, draggable stations, barrier polylines, and color-coded lines | Each station and track is an inspectable DOM element—enabling smooth pointer drag-and-drop, hover states, and crisp scaling at any resolution |
| **JSON** | Hand-curated city dataset (20+ Western Suburbs neighborhoods, population, scale rules, barriers) | Human-readable, easy to inspect/edit, and natively parsed in browser JS |
| **State-Space Dijkstra (`(station, line)`)** | Shortest-path calculation with transfer penalties | Standard BFS/unweighted shortest path ignores distance, barrier costs, and transfer penalties; state-space Dijkstra optimizes total commute time honestly |
| **GitHub Pages** | Static web hosting | Free, reliable HTTPS hosting directly from the repository |

---

## Core Architecture Modules

- `state.js` — Holds loaded city JSON, dragged station positions, custom barriers, track budget, active 3 lines, and saved **Layout A / Layout B** snapshots.
- `graph.js` — Converts pixel distances to km, tests 2D line-segment intersections against barriers (`penalty` multiplier or `blocked` zone), and builds the weighted adjacency list.
- `router.js` — Runs State-Space Dijkstra `(stationId, lineId)` incorporating ride time, station dwell time (`0.5 min`), and transfer penalties (`5.0 min`).
- `designer.js` — Proposes 3 color-coded lines within budget using greedy corridor seeding followed by a search-and-improve loop.
- `metrics.js` — Computes average commute time (served pairs), average transfers, track used vs. budget, unserved neighborhood count, and Layout A vs. B deltas.
- `ui.js` — Renders the interactive SVG map, handles dragging/barrier placement, and updates the metrics & comparison dashboard live.

---

## Network Rules Summary

- **Scale & Speed:** `40 px = 1 km`, train speed `36 km/h` (`1.67 min/km`), `0.5 min` dwell per intermediate stop.
- **Transfer Cost:** `5.0 minutes` per line change.
- **Barriers:** Rivers (`2.0x` track cost), Railways/Highways (`1.5x` track cost), Protected Areas like SGNP (`blocked`).
- **Good Commute Target:** `<= 30 min` average commute with `<= 1` average transfer within a `45 km` default track budget.

---

## Planned Repository Structure

```text
MetroWeaver/
├── index.html
├── styles.css
├── data/
│   └── mumbai-western.json
├── src/
│   ├── state.js
│   ├── graph.js
│   ├── router.js
│   ├── designer.js
│   ├── metrics.js
│   └── ui.js
├── Documentation/
│   ├── MetroWeaver_Stage1_Architecture_Doc.md
│   └── diagrams/
│       ├── system_architecture.svg
│       ├── user_flow.svg
│       └── data_flow.svg
└── README.md
```
