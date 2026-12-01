# Nanoleaf Wall Manager

**Live version: https://hypnxt1c-gx.github.io/nanoleaf-wallmanager/**

An interactive, to-scale planner for arranging Nanoleaf Shapes, Blocks and Lines on a wall with a TV and two cabinets. Runs entirely in the browser, no install, no account.

## Features

- Supports Nanoleaf Shapes, Blocks and Lines:
  - **Shapes** on one shared triangular grid (11.5 cm edge): Hexagons (23 × 20 cm), Triangles (23 × 20 cm, pointing up or down), Mini Triangles (11.5 × 10 cm)
  - **Blocks** on a square grid: Squares (23.1 × 23.1 cm), Small Squares (11.55 × 11.55 cm)
  - **Lines** with 60° and 90° connectors: 28 cm light bars, about 31 cm from connector to connector
- Adjustable wall: niche width, cabinet width and height, distance to the ceiling, TV width, gap above the TV
- Set how many pieces of each type you own; the status panel counts them separately
- Checks whether panels and lines are connected (separately, since Lines use their own controller) and flags pieces hidden behind a cabinet, reaching past the ceiling or covering the TV
- Prevents overlapping pieces; shows the total size of the layout in cm
- Presets: Tree, Honeycomb, Mountain, Swarm, Triangle pyramid, Mix, Blocks pyramid, Lines hexagon, Lines frame
- Undo (also Ctrl/Cmd + Z), clear, copy layout as JSON
- Layout and measurements are saved in your browser (localStorage)

Lines spacing is approximate (bar length plus connector), and the connection check for panels counts any two panels sharing an edge as linked.

## Usage

Open the live version above, or download the repo and open `index.html` in any modern browser. It works offline.

- Pick a shape, then click or tap on the wall to place it. Drag to place several.
- Click a placed piece to remove it, or use the eraser.

The interface is in German.

## License

[MIT](LICENSE)
