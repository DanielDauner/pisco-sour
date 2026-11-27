# Pisco Sour project page

Source of <https://danieldauner.github.io/pisco-sour/>, the project page of
"Pisco Sour: Blending Distillation and Demonstrations for End-to-End Driving".

Plain HTML and CSS, no build step. GitHub Pages serves the `main` branch from the repository root.

```
index.html              the page
static/css/style.css    styles
static/img/             logo, teaser figure, video poster, social preview (og.png), icons
static/pdf/             supplementary material
static/video/           supplementary video
static/fonts/           Inter (latin subset, SIL Open Font License, see OFL.txt)
```

Preview locally:

```bash
python3 -m http.server 8000
```

then open <http://localhost:8000>.
