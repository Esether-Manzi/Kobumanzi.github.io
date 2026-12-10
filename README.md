# Kobumanzi Esether: portfolio

My portfolio website, live at **https://kobumanzi.github.io**.

It is a single static page (`index.html`) with my projects, skills, experience, education and contact details. There is no build step: open `index.html` in a browser to view it.

## Versions

| Branch | What it holds |
|---|---|
| `main` | The current site (2026), published by GitHub Pages on every push |
| `v2-combined` | The same 2026 version, kept as its own branch |
| `v1-2023` | My first portfolio from my first year of university (December 2023) |

The old `about.html`, `portfolio.html` and `contact.html` addresses redirect to the matching section of the new page.

## Editing content

Projects, skills and jobs are arrays near the bottom of `index.html`, inside the `<script>` tag (`projects`, `more`, `skills`, `jobs`). The photo is `assets/img/esse.jpeg`.

## Deployment

- **GitHub Pages:** published straight from the `main` branch (Settings → Pages → Deploy from a branch, `/ (root)`). Every push to `main` goes live within a minute or two. `.nojekyll` tells GitHub to serve the files as they are, without running Jekyll.
- **Docker:** the site can also be served from an Nginx container.

```bash
docker build -t portfolio-website .
docker run -p 8080:80 portfolio-website
# open http://localhost:8080
```

- **Kubernetes:** `k8s/deployment.yaml` runs the image as a 3-replica Deployment behind a LoadBalancer Service.
