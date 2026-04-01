# TOPSIS Model Data Table Implementation Plan

## Objective
Add a slide-out overlay panel containing a sortable table of model data. The table will display Euclidean distances of each model to the "Ideal Solution" (Utopia Point) using TOPSIS multi-objective optimization. It will feature color-coded distance cells, sortable columns, and a capability to export the full table as an image.

## Key Files & Context
- `index.html`: Contains the existing UI, model data, and D3 visualization. We will append the slide-out panel, button, and table logic here.

## Implementation Steps

### 1. UI & CSS Updates (HTML structure & Styling)
- **Toggle Button:** Add a button in the header (e.g., "📊 TOPSIS Table") next to the existing PNG export button to open the slide-out panel.
- **Slide-out Panel:** Create a `<div id="table-panel">` that uses CSS for a sliding effect (`position: fixed`, `right: 0`, `top: 0`, `bottom: 0`, `transform: translateX(100%)`, `transition: transform 0.3s ease`). 
- **Panel Content:** Inside the panel, add a header, a close button, an "Export Table as PNG" button, and a scrollable `div` containing the `<table>`.
- **Table Styling:** Add CSS rules for the table (`border-collapse`, `padding`, `text-align`, sticky headers for scrolling).
- **Cell Color Coding:** Set up styles so the background color of distance cells dynamically shifts from green (best/lowest) to red (worst/highest).

### 2. TOPSIS Calculation Logic
- In the JavaScript section, prior to or during table rendering, compute the min and max for Accuracy, Cost, and Latency from the visible dataset (or the full `MODELS` dataset, depending on filter state).
- Calculate the normalized values per model (0 to 1, where 0 is perfect):
  - `normAcc = (maxAcc - currentAcc) / (maxAcc - minAcc)`
  - `normCost = (currentCost - minCost) / (maxCost - minCost)`
  - `normLat = (currentLat - minLat) / (maxLat - minLat)`
- Calculate the four Euclidean distance metrics for each model:
  - `distAccCost = Math.sqrt(normAcc**2 + normCost**2)`
  - `distAccLat = Math.sqrt(normAcc**2 + normLat**2)`
  - `distCostLat = Math.sqrt(normCost**2 + normLat**2)`
  - `composite3D = Math.sqrt(normAcc**2 + normCost**2 + normLat**2)`
- Attach these computed values to each model object.

### 3. Table Rendering & Sorting
- **Rendering:** Create a function `renderTable(models, sortCol, sortAsc)` to dynamically generate the `<tbody>` rows using D3 or vanilla JS template literals.
  - Columns: Rank, Name, Provider, Accuracy, Cost, Latency, Dist: Acc vs Cost, Dist: Acc vs Lat, Dist: Cost vs Lat, 3D Composite Score.
  - Format distance columns to 3 decimal places using `.toFixed(3)`.
- **Color Coding:** Use D3's color interpolators (e.g., `d3.interpolateRdYlGn`) to calculate background colors for the distance cells. Lower values (closer to 0) map to green, while higher values map to red. (Note: d3.interpolateRdYlGn returns red at 0 and green at 1, so we map the distance such that distance=0 gives 1, distance=max gives 0).
- **Sorting Logic:** 
  - Add event listeners to the `<th>` elements to trigger sorting.
  - Clicking a column header toggles between Ascending and Descending.
  - **Default State:** Sort by "3D Composite Score" in Ascending order upon first render.

### 4. Image Export for the Table
- Include a lightweight CDN script for `html2canvas` (`<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>`) in the `<head>` to reliably snapshot the HTML table layout and styles.
- Add an event listener to the "Export Table" button to invoke `html2canvas(document.querySelector('#table-panel .table-container'))`.
- Convert the resulting canvas to a Blob and trigger a download of the `table-export.png` file.

## Verification & Testing
1. Load `index.html` and verify the new toggle button is visible.
2. Click the toggle button to ensure the panel smoothly slides in and out.
3. Review the table data: verify that distance calculations match the TOPSIS logic (values should range between 0 and ~1.732 for 3D).
4. Verify the color gradient correctly identifies low values as green and high values as red.
5. Click column headers to verify that sorting works for all base metrics and distance metrics (Ascending/Descending).
6. Verify the table defaults to "3D Composite Score" Ascending.
7. Click the "Export Table as PNG" button and verify the resulting image accurately captures the full table.