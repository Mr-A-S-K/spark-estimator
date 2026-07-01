# Spark Estimator

Mobile-first repair cost estimator for Spark Homes acquisition walkthroughs. Agents can create projects, check repair scope by section/room, enter quantities and unit overrides, attach photos, run a deal analysis, and export a field-ready package.

## Run Locally

Open `spark-estimator.html` directly in Chrome, Safari, or a mobile browser. No backend, API key, build step, or install is required.

## Core Features

- Multiple saved projects using `localStorage`
- Project info fields for address, inspector, inspection date, occupancy, and notes
- Repair checklist grouped by Interior, Kitchen, Bathrooms, Systems, Exterior, and Deal Analyzer
- Multiple bathroom/room instances with room-specific line items
- Quantity inputs, unit cost overrides, custom items, and deleted items
- Group-level "No Action Needed"
- Photo upload/capture with manual serial, model, manufacture date, and note metadata
- Autosave status and destructive-action confirmations

## Export Behavior

Excel exports include project metadata, repair line items, section subtotals, grand total, Deal Analyzer data when entered, and a Photo Metadata sheet when photos exist.

When photos exist, the app exports a ZIP containing the Excel workbook, the photo files, and `photo-manifest.csv` with the related repair item, photo filename, serial/model/date/note metadata.

## Known Assumptions

- Data is stored locally in the browser. Clearing site data or using a different browser/device will not carry projects over.
- XLSX and JSZip are loaded from CDNs for export. The estimator and saved project data remain usable if those libraries are slow to load, but export requires them.
- The app avoids backend services and external AI/API calls, so serial/model details are entered manually by the field user.

## Spark Workflow Fit

Spark Homes acquisition agents need fast, consistent repair estimates while walking distressed properties. This app turns the walkthrough into a structured mobile checklist, reduces missed line items, keeps supporting photos attached to the relevant repairs, and exports a package the team can review when deciding whether a deal works.
