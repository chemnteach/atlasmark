# AtlasMark

An interactive, privacy-first world travel map built as a single self-contained HTML file. Select every country and territory you have visited, switch between five creative map styles in real time, track detailed regional statistics, and export your custom map as a high-resolution PNG.

**Live Site:** [https://chemnteach.github.io/atlasmark/](https://chemnteach.github.io/atlasmark/)

---

## Privacy First — No Data Collected

AtlasMark runs **100% locally in your browser**.
- **No accounts, logins, analytics, or tracking scripts.**
- **No servers or external databases.** Your travel history never leaves your device.
- Your selections, chosen map theme, and display preferences are automatically saved to your browser's `localStorage` so you can pick up where you left off. You can also export or import your list as a local `.json` file at any time.

---

## Features

- **Complete 245-Destination Dataset**: Covers all **195 sovereign states** plus **50 territories and dependencies** across 8 regions—including all 30 Caribbean destinations (Saba, Sint Eustatius, Bonaire, Saint Barthélemy, etc.), European territories, Pacific islands, and Antarctica.
- **Two-Way Interactive Map & Sidebar**: Click directly on countries or scaled island/microstate pins on the map, or check them off in the sidebar. Includes instant alias search (e.g., *England*, *Holland*, *Tahiti*, *Statia*) and region filters.
- **Quick-Zoom Navigation**: Jump straight to **World**, **Europe**, **Caribbean**, or **Oceania**, with smooth pan-and-zoom up to 16× for dense island chains.
- **5 Creative Map Styles**:
  1. **Vintage Atlas** — Warm parchment tones and classic cartographic framing
  2. **Midnight Neon** — Deep dark canvas with glowing electric accents
  3. **Blueprint** — Crisp architectural schematic styling
  4. **Watercolor** — Soft painted textures and organic palettes
  5. **Minimalist Gold** — Matte obsidian background with champagne gold highlights
- **Live Numerical Feedback**: Real-time counters for total destinations visited, world percentage, regions covered, a dedicated Caribbean tracker, region-by-region progress bars, and an optional stats badge rendered directly on the map.
- **Export & Backup**:
  - One-click **Download Map (PNG)** for sharing or printing
  - **Export / Import JSON** (`atlasmark-selections.json`) to back up or move your selections between devices
  - **Safe Clear All** with a 6-second **Undo** toast

---

## Running Locally

No build tools, package managers, or backend required:

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser.

---

## Built With

- Vanilla HTML, CSS, and JavaScript (single-file architecture)
- [D3.js](https://d3js.org/) & TopoJSON for vector map rendering and projections
