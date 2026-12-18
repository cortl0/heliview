# Contributing to Heliview

All knowledge graph contributions inside `data/` must comply with the laws defined in the [Heliview Manifesto](MANIFESTO.md) and follow the layout of the [Node Template](NODE_TEMPLATE.md).

## 1. Pull Request Checklist

* **1.1. Directory & Schema Compliance:** Create every new node as `data/.../node-name/README.md` matching [Node Template](NODE_TEMPLATE.md) (see Manifesto `1.2`, `1.4`-`1.7`).

* **1.2. Boundary & Connection Hygiene:** Respect the Boundary Law and verify that `## Connections` obeys the optionality rule, the limit of up to 7 items, **Asymmetry**, and **Abstraction Climbing** (see Manifesto `1.7`, `1.8`, `2.1`, `2.2`).

* **1.3. Search Anchors & Red Links:** Structure anchors around the three recommended roles without external URIs or brand names, and remove `🔴` from the parent node in the same commit when creating a planned node (see Manifesto `2.3`, `2.4`, `2.5`).

* **1.4. Text Formatting:** Write in clear English using strictly double `Enter` between elements and standard ASCII minus `-` only (see Manifesto `3.1`, `3.2`, `3.3`).

## 2. Git Workflow & Local Preview

* **2.1. Commit Convention:** Prefix commits that add or modify knowledge graph nodes inside `data/` with `data:` (for example, `data: add chemistry and biology nodes`). Use standard prefixes (`feat:`, `fix:`, `chore:`, `docs:`) for documentation, mirror site, and CI changes.

* **2.2. Automated CI Validation:** Every push and pull request to `main` runs `.github/workflows/validate.yml` to enforce structural and formatting rules inside `data/`. Any file inside `data/` other than `README.md` fails the check immediately, while modifications outside `data/**/README.md` trigger an infrastructure review warning.

* **2.3. Mirror Site & Translation:** The repository renders live via GitHub Pages (`index.html`). Built-in translation, side-by-side comparison, and search engine selection work client-side without modifying repository files.

* **2.4. Local HTTP Preview:** Opening `index.html` directly from a file manager (`file:`) blocks Markdown loading due to browser CORS restrictions. Serve the repository root over HTTP (`python3 -m http.server 8000`) and open `localhost:8000` in your browser.

