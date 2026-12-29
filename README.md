# Pin & Pixel

Pin & Pixel is a static showcase site for a local web studio. It is built with plain HTML, CSS, and JavaScript, so it can be hosted directly on GitHub Pages with no build step.

## Run locally

Open `index.html` in a browser, or serve the folder with any static web server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a GitHub repository and upload this folder.
2. Make sure the default branch is named `main`.
3. In the repository, open **Settings → Pages**.
4. Set **Source** to **GitHub Actions**.
5. Push to `main` or run **Deploy static site to GitHub Pages** from the **Actions** tab.

The workflow in `.github/workflows/pages.yml` publishes the repository root as-is.
