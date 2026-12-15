# Baguio Explorer

An interactive Baguio City guide using Google Maps, with searchable landmarks, photos, custom map pins, and a mobile-friendly place list.

## GitHub Pages

The `Deploy Baguio Explorer` workflow publishes `index.html` from `main`. In the repository's **Settings > Pages > Build and deployment**, set **Source** to **GitHub Actions**. Add a no-cost Google Maps Demo Key as the `GOOGLE_MAPS_DEMO_KEY` Actions secret under **Settings > Secrets and variables > Actions**, then push to `main` or run the workflow from the **Actions** tab to deploy.

The Maps Demo Key is for testing and prototyping. Google currently limits it to 100 requests per day for each supported API. See Google's [Maps Demo Key guide](https://developers.google.com/maps/documentation/javascript/demo-key) for eligibility and details.
