# Baguio Explorer

An interactive Baguio City guide using Leaflet and OpenStreetMap, with searchable landmarks, multiple map layers, place details, saved spots, location, and traced walking, cycling, and driving routes.

## GitHub Pages

The `Deploy Baguio Explorer` workflow publishes `index.html` from `main`. In the repository's **Settings > Pages > Build and deployment**, set **Source** to **GitHub Actions**, then push to `main` or run the workflow from the **Actions** tab. No Google Maps API key is needed. The map uses OpenStreetMap tiles and Esri terrain/satellite layers; route tracing uses the FOSSGIS OSRM demo service for light, occasional use.
