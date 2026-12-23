# TerraEvo project page

Static page for GitHub Pages. No build step.

## Publish
1. Create a repository and copy these files into the repository root (keep `index.html`, `assets/` and `.nojekyll`).
2. On GitHub open Settings, then Pages, choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
3. The page appears at `https://YOUR-ORG.github.io/YOUR-REPO/` after a minute or two.

## Before you make it public
Search `index.html` for `TODO` and fill in:
- the author list and affiliation
- the Paper, Code, Data and Models buttons (replace each `<span class="btn soon">` with `<a class="btn" href="...">`)
- the canonical address and the BibTeX entry

## Local preview
`python3 -m http.server 8000` then open http://localhost:8000
