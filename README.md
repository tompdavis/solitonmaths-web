# solitonmaths.co.uk — local site

Static site for Tom Davis: research ideas, interests, and links
(Substack, YouTube, GitHub), plus an interactive information-geometry demo.

## Files

- `index.html` — home page (research ideas, interests, links)
- `style.css` — shared styles
- `information-geometry/index.html` — interactive Poincaré disk of Gaussians
  (drag P₁/P₂; constant-μ geodesics and constant-σ horocycles; KL divergence;
  Fisher–Rao geodesic + midpoint; normalised density mixture)

## Run locally

    cd ~/solitonmaths_co_uk
    python3 -m http.server 8080

Open http://localhost:8080 (from Windows: http://localhost:8080 also works —
WSL localhost is forwarded).

To use the real domain locally, add to your hosts file
(Windows: `C:\Windows\System32\drivers\etc\hosts`, or WSL `/etc/hosts`):

    127.0.0.1  solitonmaths.co.uk

then serve on port 80 (`sudo python3 -m http.server 80`) and browse
http://solitonmaths.co.uk.

## Links

Internal links point at `index.html` explicitly (e.g. `projects/null-cone/index.html`),
so the site also works when the files are opened straight from disk (double-click
`index.html`), not only through a web server.

## Editing

The research-idea cards and interests list on `index.html` are marked with
HTML comments — replace the placeholder text with your own ideas.
The GitHub repo list mirrors `gh api users/tompdavis/repos` (public, non-fork).

## The maths (information-geometry page)

Fisher–Rao metric for N(μ, σ²): ds² = (dμ² + 2dσ²)/σ². With y = √2·σ this is
twice the hyperbolic metric (dμ² + dy²)/y² on the upper half-plane; the Cayley
map w = (z − i)/(z + i), z = μ + iy, gives the Poincaré disk. Boundary =
σ → 0 (infinite precision), plus the single point μ → ±∞. Geodesics are arcs
perpendicular to the boundary; constant-σ lines are horocycles. The displayed
midpoint is the true half-arc-length (Fisher) midpoint; the normalised
geometric mean √(p₁p₂) is shown separately and generally lies off the geodesic.
## Hosting (GitHub Pages)

The site is plain static files, so GitHub Pages can serve it straight from `main`.
`.nojekyll` is in the repo. Until the domain is bought the site lives at
https://tompdavis.github.io/solitonmaths-web/. When you buy solitonmaths.co.uk, add a `CNAME`
file containing `solitonmaths.co.uk` (or set the custom domain in Settings -> Pages).

1. Push `main` to github.com/tompdavis/solitonmaths-web.
2. Repo Settings -> Pages -> Source: Deploy from a branch, `main`, folder `/ (root)`.
3. At your domain registrar, point solitonmaths.co.uk at GitHub Pages:
   A records to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153,
   and a CNAME record for `www` to `tompdavis.github.io`.
4. Back in Settings -> Pages, tick "Enforce HTTPS" once the certificate is issued.
