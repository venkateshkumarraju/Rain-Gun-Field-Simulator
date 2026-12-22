# Rain Gun Field Simulator

A dependency-free, browser-based rain-gun irrigation planner for rectangular, square, and custom polygon fields. It combines guided field setup, automatic coverage planning, manual position editing, boundary-safety checks, and an animated operating sequence in one portable HTML file.

![Rain Gun Field Simulator](docs/app-preview.png)

## Demo

- [One-minute tutorial video](docs/Rain-Gun-How-To.mp4)
- [Animated GIF preview](docs/Rain-Gun-Preview.gif)
- [Installation guide](INSTALL.md)

## Features

- **Guided setup:** choose rectangle, square, or a hand-drawn polygon and enter field dimensions.
- **Position constraints:** allow guns anywhere, on the left boundary, right boundary, or both side boundaries.
- **Position count:** let the planner add positions as needed or choose a fixed count from 1–8.
- **Water-source routing:** enter source X/Y coordinates, display the supply route, and minimize travel from the source through all positions.
- **Automatic planning:** search position, aim, and arc combinations for high coverage without forbidden overspray.
- **Manual planning:** drag guns, edit X/Y coordinates, aim direction, and arc width.
- **Add/remove controls:** insert a non-duplicate position with a boundary-safe arc or remove the selected position.
- **Polygon dimensions:** display side lengths, vertex labels, and calculated land area.
- **Animated simulation:** play, pause, reset, change throw radius, and advance through positions.
- **Responsive interface:** works on desktop and mobile without external libraries, accounts, or network access.
- **Optimized runtime:** cached land geometry, exact dynamic-programming travel ordering, 30 FPS canvas rendering, and throttled status updates.

## Quick Start

### Open directly

Open `index.html` in a modern browser. No installation or build command is required.

### Run a local server

From this directory:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

Node.js users can alternatively run:

```bash
npx serve .
```

## How to Use

1. **Configure the land.** Select Rectangle, Square, or Draw Polygon. Enter dimensions in feet.
2. **Set gun constraints.** Choose the allowed position area and automatic or fixed position count.
3. **Locate the water source.** Enter X distance from the left and Y distance from the top. Negative X places the source outside the left boundary.
4. **Choose a planning mode.**
   - **Automatic planning** searches for a high-coverage layout.
   - **Manual planning** creates editable positions with boundary-safe starting arcs.
5. **Refine the layout.** Select a position, drag it, edit its coordinates or arc, and use **+ Add position** or **− Remove position** when needed.
6. **Run the simulation.** Press **Play**, adjust speed or throw, and use **Next position** to inspect the operating sequence.

For polygon land, click each vertex, then click the first vertex again or use **Close polygon**. Use **Show dimensions** to toggle side-length labels.

## Coordinates and Boundary Rules

- The field origin `(0, 0)` is the **top-left** corner.
- X increases toward the right; Y increases toward the bottom.
- Aim is measured in degrees using canvas coordinates: `0°` right, `90°` down, `180°` left, and `270°` up.
- Left-side overspray is allowed by design.
- Top, right, bottom, and outside-polygon spray is reported as forbidden.
- Coverage and boundary results are calculated on a regular field grid. Arc-safety checks also inspect spray paths through custom polygons.

## GitHub Pages

1. Create a GitHub repository and upload this folder's contents, including `index.html`.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose your default branch and `/ (root)`, then save.
5. Open the published URL after GitHub completes deployment.

See [INSTALL.md](INSTALL.md) for detailed local, GitHub Pages, and troubleshooting instructions.

## Project Structure

```text
Rain-Gun-Field-Simulator/
├── index.html                    # Complete application: HTML, CSS, and JavaScript
├── README.md                     # Project overview and usage
├── INSTALL.md                    # Installation and deployment guide
└── docs/
    ├── app-preview.png           # Application screenshot
    ├── Rain-Gun-How-To.mp4       # One-minute tutorial
    └── Rain-Gun-Preview.gif      # Short animated preview
```

## Browser Requirements

Use a current version of Chrome, Edge, Firefox, or Safari with JavaScript and Canvas 2D enabled. The application has no third-party runtime dependencies, cookies, analytics, backend, or build step.

## Planning Notes

This is a geometric planning and visualization tool, not a complete hydraulic design. Before field implementation, verify pump flow and pressure, rain-gun nozzle requirements, pressure losses, pipe sizing, elevation, wind, soil infiltration, crop needs, and manufacturer operating limits. Actual field coverage may differ from the simulated radius and grid-based estimates.

## Validation

The release is checked for rectangle and polygon coverage, forbidden-boundary samples, left/right position constraints, fixed and automatic counts, safe manual arcs, add/remove behavior, animation, and mobile overflow.
