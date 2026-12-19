# solitonmaths-web

Static site for Tom Davis: research ideas, projects, publications, writing,
video and interactive explorations. Plain files served by GitHub Pages from
`main`; no build step.

Until the domain is bought the site lives at
https://tompdavis.github.io/solitonmaths-web/.

## Files

- `index.html` — home page (research, projects, publications, writing, video, about)
- `style.css` — shared styles
- `assets/` — logos, favicon and `og-image.jpg` (the 1200x630 social card).
  Images are WebP; the original PNG artwork lives in `~/soliton-docs/media/images`.
- `information-geometry/index.html` — interactive Poincaré disk of Gaussians
  (drag P₁/P₂; constant-μ geodesics and constant-σ horocycles; KL divergence;
  Fisher–Rao geodesic + midpoint; normalised density mixture)
- `continued-fractions/index.html` — sunflowers from any turning angle
- `analemma/index.html` + `analemma/app.html` — analemma of an invented world
  (React app, vendored so the site stays build-free)
- `projects/chain-theory/`, `projects/null-cone/` — quantum gravity project pages

## Run locally

    python3 -m http.server 8080

Open http://localhost:8080. Internal links point at `index.html` explicitly,
so the site also works when the files are opened straight from disk
(double-click `index.html`), not only through a web server.

## Editing

- The writing list and publications are hand-maintained HTML. Keep them in
  sync with Substack, and re-check external links before deploying.
- The GitHub repo list mirrors `gh api users/tompdavis/repos` (public, non-fork).

## The maths (information-geometry page)

Fisher–Rao metric for N(μ, σ²): ds² = (dμ² + 2dσ²)/σ². With y = √2·σ this is
twice the hyperbolic metric (dμ² + dy²)/y² on the upper half-plane; the Cayley
map w = (z − i)/(z + i), z = μ + iy, gives the Poincaré disk. Boundary =
σ → 0 (infinite precision), plus the single point μ → ±∞. Geodesics are arcs
perpendicular to the boundary; constant-σ lines are horocycles. The displayed
midpoint is the true half-arc-length (Fisher) midpoint; the normalised
geometric mean √(p₁p₂) is shown separately and generally lies off the geodesic.

## Hosting (GitHub Pages)

1. Push `main` to github.com/tompdavis/solitonmaths-web.
2. Repo Settings → Pages → Source: Deploy from a branch, `main`, folder `/ (root)`.
   `.nojekyll` is in the repo.
3. When solitonmaths.co.uk is bought: add a `CNAME` file containing
   `solitonmaths.co.uk` (or set the custom domain in Settings → Pages), point
   DNS at GitHub Pages (A records 185.199.108.153, 185.199.109.153,
   185.199.110.153, 185.199.111.153, and a CNAME for `www` to
   `tompdavis.github.io`), then tick "Enforce HTTPS" once the certificate is
   issued. The `og:url` and `og:image` meta tags already point at
   solitonmaths.co.uk, so social previews start working the moment the domain
   resolves.