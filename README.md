# Baguio Explorer

An interactive Baguio City guide with a Google Maps map, searchable place markers, landmark photos, and mobile-friendly place cards.

## GitHub Pages setup

The site is deployed by `.github/workflows/deploy-pages.yml`. Before the first successful deployment:

1. In Google Cloud Console, enable the **Maps JavaScript API** and billing for the project.
2. Create a browser API key. Restrict it to the **Maps JavaScript API** and the website referrer `https://qjaagustin-bit.github.io/*`.
3. In the GitHub repository, open **Settings > Secrets and variables > Actions** and add a repository secret named `GOOGLE_MAPS_API_KEY`.
4. In **Settings > Pages > Build and deployment**, set **Source** to **GitHub Actions**.
5. Push to `main` or run **Deploy Baguio Explorer** from the Actions tab.

The workflow inserts the secret only into the deployed Pages artifact; the key is not stored in the repository source. Google Maps browser keys are visible to site visitors, so referrer and API restrictions are essential.
