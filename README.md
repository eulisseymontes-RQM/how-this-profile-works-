# How This Profile Works

## Motivation & Origin

This profile focuses on Actuarial Science, statistical modeling, and Data Engineering—centered on the languages I actually write and work with daily: **Python, R, SQL, and minimal HTML**.

Building complete end-to-end data products often requires interactive web interfaces, PWAs, edge gateways, and deployment workflows. Storing all of that frontend, styling, and infrastructure code directly inside public analytical repositories creates two problems:

1. **Distorted Profile Languages**: Standalone JavaScript, CSS, configuration, and workflow files dominate GitHub's language breakdown, obscuring the Python, R, and SQL work behind the analysis.
2. **Exposed Infrastructure**: Serverless workers, database schemas, and application internals become trivial to copy wholesale rather than showcasing the analytical design.

To solve both without giving up rich visual interfaces, this profile separates **private build/infrastructure sources** from **public analytical showcases**.

---

## Generative AI as a Visual Enabler

Analytical pipelines produce tables, models, and metrics—but stakeholders and users experience them through interfaces. Generative AI is used intentionally across these projects as a force multiplier for **visual presentation**: accelerating layout design, interactive charts, offline-first PWAs, and custom web wrappers around Python, R, and SQL outputs.

By keeping the AI-assisted frontend source code and edge infrastructure inside a private hub and publishing only compiled HTML shells alongside real analytical code, the public profile stays faithful to core data science work while still delivering live, interactive GitHub Pages.

---

## Generalized Two-Repository Architecture

All web-enabled repositories follow a single-workspace, two-tier pattern:

```mermaid
flowchart LR
    Priv["Private Hub (pages-priv)"] -->|"push to develop or main"| Builder["Python Compiler and Sync"]
    Builder -->|"Scoped update (HTML and PWA assets)"| Pub["Public Repository (main)"]
    Ana["Analytical Tooling (e.g. Databricks)"] -->|"Direct notebook and SQL sync"| Pub
    Pub -->|"GitHub Pages (main)"| Page["Live Visual Page"]
    Page <-->|"Optional API"| Edge["Private Edge Backend"]
```

### How It Works

- **One Folder per Public Repo**: A private monorepo (`pages-priv`) contains one folder per public project, matching the public repository name. Each folder declares a `project.json` manifest specifying its target repository, source directory, and `owned_paths`.
- **Single-Branch Pages (`develop` / `main` $\rightarrow$ Public `main`)**: Feature previews on `develop` and stable releases on `main` in the private hub trigger GitHub Actions automatically, compiling the web page via a standard-library Python script and pushing the result directly to the public repository's `main` branch. GitHub Pages never needs branch switching.
- **Safe Analytical Coexistence**: The sync script replaces **only** declared `owned_paths` (such as `index.html`, `sw.js`, `pwa/`, and `.gitattributes`), leaving notebooks (`.ipynb`), Python/R/SQL scripts, and `README.md` untouched so tools like Databricks Git Folders can sync directly with `main`.
- **Language Hygiene (`.gitattributes`)**: Compiled `index.html` files keep scripts/styles inline so GitHub Linguist classifies them as HTML, while `.gitattributes` marks auxiliary offline assets (`*.js`, `*.css`, `*.json` needed by Service Workers and manifests) as `linguist-detectable=false`.

---

## Visual Projects Powered by This Architecture

- **[DataBricks-solutions-taqueria](https://github.com/eulisseymontes-RQM/DataBricks-solutions-taqueria)**: Multi-tenant Databricks Medallion Lakehouse (`Python`, `PySpark`, `SQL`) paired with a compiled offline-first POS, real-time floor map, and financial control PWA.
- **Airbnb Market Research Visualizer** *(Planned)*: Interactive web presentation of spatial, pricing, and statistical findings from a Python-based Airbnb data analysis study.
- **Personal Portfolio & Custom Web Pages** *(Planned)*: Static personal site and analytical project showcases built and published through the same automated pipeline.
