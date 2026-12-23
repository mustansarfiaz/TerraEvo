# TerraEvo project page

Project page for **TerraEvo: Skill-Guided Self-Evolution of Earth Observation Vision-Language Models** (ICLR 2027).

This is a static page for GitHub Pages. There is no build step.

## Files

```
index.html                    the page (styles are inside this file)
README.md                     this file
assets/IntroFigure.png        teaser figure
assets/main_framework.png     method overview figure
assets/Socrative_example.png  spatial question example
assets/Socrative_example2.png counting question example
assets/skill_distribution.jpg skill distribution figure
```

File names are case sensitive on GitHub Pages, so keep them exactly as written above.

## Publish

1. Keep `index.html` and the `assets/` folder in the root of the repository.
2. On GitHub open Settings, then Pages, choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
3. After a minute or two the page appears at `https://YOUR-ORG.github.io/TerraEvo/`.

## Before you share the link

Search `index.html` for `TODO` and fill in:

- the canonical address (replace `YOUR-ORG.github.io/YOUR-REPO` with the real link)
- the Paper, Code, Data and Models buttons (replace each `<span class="btn soon">` with `<a class="btn" href="...">`)
- the paper link in the BibTeX entry once it is public

## Local preview

```
python3 -m http.server 8000
```

Then open http://localhost:8000
