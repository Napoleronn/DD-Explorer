# DD Explorer

An independent static progressive web app prototype for recording clinical findings on an interactive anatomical body map.

## Current prototype
- Interactive anatomical regions with hover and focus highlighting
- Add, edit and delete clinical findings linked to a region
- Patient age, age unit, sex, and previous diagnoses
- Browser-local case persistence
- Export current case as JSON
- Responsive desktop and mobile layout
- Basic offline caching through a service worker

## Diagnostic matching
No disease database, synonym mapping, or diagnostic ranking is connected yet. The differential panel is intentionally inactive until a curated database is added. This prototype is not a clinical decision-support system.

## Privacy
Case information is stored in this browser's local storage. It is not sent to a server. Export the case JSON to transfer data between devices.

## Deploy with GitHub Pages
In repository Settings > Pages, select Deploy from a branch, choose main and /(root), then save.
