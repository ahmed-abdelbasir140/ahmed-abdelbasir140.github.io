# Ahmed Abdelbasir — Portfolio

Static site (HTML + CSS + vanilla JS). No build step.

## Structure

- `index.html`
- `assets/css/style.css`, `assets/js/main.js`
- `assets/Ahmed_Abdelbasir_CV.pdf`
- `assets/images/` — screenshots (`speedfleet-1/2`, `hr-1/2/3`, `thiqah-1/2/3`, all `.webp`)

All paths are relative, so it works at `https://<user>.github.io/<repo>/`.

## Deploy on GitHub Pages

1. Push this folder's contents to a GitHub repository (branch `main`, with `index.html` at the repo root).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **main** and folder **/ (root)**, then **Save**.
5. After a minute the site is live at `https://<user>.github.io/<repo>/`.

## Local preview

Open `index.html` in a browser, or run `python -m http.server` in this folder.
