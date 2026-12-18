# How This Profile Works

## Motivation & Origin

This profile focuses on Actuarial Science, statistical modeling, and Data Engineering—centered on the languages I actually write and work with daily: **Python, R, SQL, and minimal HTML**.

Building complete end-to-end data products often requires interactive web interfaces, PWAs, edge gateways, and deployment workflows. Storing all of that frontend, styling, and infrastructure code directly inside public analytical repositories creates two problems:

1. **Distorted Profile Languages**: Large HTML/JS web apps, CSS, configuration, and workflow files dominate GitHub's language breakdown on `main`, obscuring the Python, R, and SQL work behind the analysis.
2. **Exposed Infrastructure**: Serverless workers, database schemas, and modular application internals become trivial to copy wholesale rather than showcasing the analytical design.

To solve both without giving up rich visual interfaces, this profile separates **private build/infrastructure sources** from **public analytical showcases**.

---

## Generative AI as a Visual Enabler

Analytical pipelines produce tables, models, and metrics—but stakeholders and users experience them through interfaces. Generative AI is used intentionally across these projects as a force multiplier for **visual presentation**: accelerating layout design, interactive charts, offline-first PWAs, and custom web wrappers around Python, R, and SQL outputs.

By keeping the AI-assisted frontend source code and edge infrastructure inside a private hub and publishing only minified web builds to isolated deployment branches, the public profile stays faithful to core data science work while still delivering live, interactive GitHub Pages.

---

## Generalized Two-Repository Architecture

All web-enabled repositories follow a single-workspace, two-tier pattern:

```mermaid
flowchart LR
    Priv["Private Hub (pages-priv)"] -->|"push to develop or main"| Builder["Python Builder and Minifier"]
    Builder -->|"Publish minified build"| GHP["Public Repo (orphan gh-pages)"]
    Ana["Analytical Tooling (e.g. Databricks)"] <-->|"Direct notebook and SQL sync"| PubMain["Public Repo (main)"]
    GHP -->|"GitHub Pages (pinned to gh-pages)"| Page["Live Visual Page"]
    Page <-->|"Optional API"| Edge["Private Edge Backend"]
```

### How It Works

- **One Folder per Public Repo**: A private monorepo (`pages-priv`) contains one folder per public project, matching the public repository name. Each folder declares a `project.json` manifest specifying its target repository, deployment branch (`gh-pages`), minification flag, and `owned_paths`.
- **Single-Branch Pages (`develop` / `main` -> Public `gh-pages`)**: Feature previews on `develop` and stable releases on `main` in the private hub trigger GitHub Actions automatically, compiling and minifying `index.html` (stripping comments, whitespace, and compacting CSS/JS) and pushing the build to an orphan `gh-pages` branch. GitHub Pages stays permanently pinned to `gh-pages` without ever switching branches.
- **Pure Analytical `main` & Language Hygiene**: Because GitHub Linguist evaluates only the default branch (`main`), isolating compiled web builds on an orphan `gh-pages` branch keeps `main` strictly limited to analytical notebooks (`.ipynb`), Python/R/SQL scripts, and documentation—with zero frontend language bloat and zero risk of colliding with tools like Databricks Git Folders.
- **Offline PWA Support**: Each orphan `gh-pages` branch ships minified `index.html`, root-scoped `sw.js`, `pwa/` assets, and `.nojekyll`, preserving full offline caching and installability.

---

## Visual Projects Powered by This Architecture

- **[DataBricks-solutions-taqueria](https://github.com/eulisseymontes-RQM/DataBricks-solutions-taqueria)**: Multi-tenant Databricks Medallion Lakehouse (`Python`, `PySpark`, `SQL`) on `main`, paired with a minified offline-first POS, real-time floor map, and financial control PWA on `gh-pages`.
- **Airbnb Market Research Visualizer** *(Planned)*: Interactive web presentation of spatial, pricing, and statistical findings from a Python-based Airbnb data analysis study.
- **Personal Portfolio & Custom Web Pages** *(Planned)*: Static personal site and analytical project showcases built and published through the same automated pipeline.
