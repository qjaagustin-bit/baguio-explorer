# Baguio Explorer

An interactive Baguio City guide using Google Maps, with local and nearby place search, visit details, route links, traffic overlay, saved places, and a mobile-friendly place list.

## GitHub Pages

The `Deploy Baguio Explorer` workflow publishes `index.html` from `main`. In the repository's **Settings > Pages > Build and deployment**, set **Source** to **GitHub Actions**. Add a no-cost Maps Demo Key as the `GOOGLE_MAPS_DEMO_KEY` repository Actions secret, then push to `main` or run the workflow from the **Actions** tab to deploy. The key is injected during deployment and is not stored in the source file.
