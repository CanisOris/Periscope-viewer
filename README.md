# Periscope Viewer

The published Periscope viewer. This repository contains the compiled website
and its published JSON content. The editable application source is kept separately.

## GitHub Pages

In Settings > Pages choose Deploy from a branch, main, and / (root).
Keep index.html, assets/, data/ and .nojekyll at the repository root.
No npm install or build step is required in this repository.

## Content updates

Replace data/periscope.json with an export from the Periscope editor and commit
the change. After Pages deploys, refresh the viewer to load the new content.
The same static files can also be uploaded to another web host.

The published JSON and browser JavaScript are downloadable by site visitors.
This repository does not contain TypeScript/React source files or source maps.
