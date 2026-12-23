# MeraKhata

A responsive, installable PWA wrapper for your Google Apps Script account app.

## Run locally

Serve this folder over HTTP (service workers do not run from `file://`), for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, set the source to **GitHub Actions**.
3. Pushes to `main` deploy the site using `.github/workflows/pages.yml`.

The deployed page embeds the configured Apps Script URL. If the deployment does not allow embedding, use the built-in **Open in new tab** link or update its Apps Script deployment to allow iframe access.

## Install on mobile

Open the published HTTPS URL in Chrome or Safari and choose **Add to Home Screen** / **Install app**. The page shell is cached for offline launch; the embedded account itself still requires an internet connection.
