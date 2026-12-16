# Contributing to Heliview

Thank you for helping map human knowledge. Before submitting a Pull Request, please ensure your changes strictly follow the [Heliview Manifesto](data/meta/README.md) and match one of the canonical blueprints: [Full Node Template](data/meta/full-node-template/README.md), [Branch Node Template](data/meta/branch-node-template/README.md), or [Leaf Node Template](data/meta/leaf-node-template/README.md).

## Checklist for New Nodes

1. **Uniform Directory Nodes:** Every node inside `data/` must be a directory containing `README.md` (`node-name/README.md`). Standalone `.md` files outside `README.md` are prohibited so terminal nodes can gain children without breaking paths.

2. **Canonical Schema & No Dead Ends:** Every node without exception must follow the exact structure: `# Node Title`, `↑ [Parent Node Title](../README.md)` (or `README.md` at the graph root), followed immediately by `## Nodes`, `## Core Concepts`, `## Connections`, and `## Search Anchors` with no introductory paragraphs. `## Core Concepts` must always be populated, and every node must populate either `## Nodes` or `## Search Anchors` (use `* None` only for empty optional sections).

3. **English Only:** All graph nodes must be written in clear, concise English.

4. **Double Enter:** Always leave a single blank line between paragraphs, headings, and list items. Never use single `Enter` line breaks or multiple consecutive blank lines.

5. **Relative Hierarchy & Root-Anchored Connections:** Use `↑ [Parent Node Title](../README.md)` for the parent link and `child-node/README.md` for children in `## Nodes`. All cross-domain links in `## Connections` must use graph-root paths ending with `/README.md` (for example, `/data/other-branch/node/README.md`).

6. **ASCII Minus Only:** Use only the standard ASCII minus (`-`) for separators and compound words. Non-ASCII typographic dashes and hyphens (`em-dash`, `en-dash`, minus signs) are prohibited.

7. **Zero URIs & Brands:** Never include external URIs (any protocol schemes such as HTTP, HTTPS, FTP, etc.), domain names, or specific commercial platform names inside graph files. Use semantic search triggers: `[Query Label](?search=url+encoded+query)`.

8. **Respect the Boundary Law:** Stop branching when reaching a specific tool or discipline. Do not write tutorials, API references, or step-by-step guides.

9. **Red Links (`🔴`):** When creating a node listed as `🔴` in its parent, remove the `🔴` marker from the parent file in the same commit.

10. **Commit Convention:** Prefix commits that add or modify knowledge graph nodes inside `data/` with `data:` (for example, `data: add formal sciences branch`). Use standard prefixes (`feat:`, `fix:`, `chore:`, `docs:`) for mirror site and CI changes.

## Mirror Site & Translation

The repository renders live via GitHub Pages (`index.html`). Built-in translation, side-by-side comparison, and search engine selection work client-side without modifying repository files.

## Local Preview

Opening `index.html` directly from a file manager (`file:`) blocks loading Markdown nodes due to browser security restrictions (CORS). To preview the graph locally, serve the repository root over HTTP:

1. Open a terminal in the `heliview` root directory.

2. Run `python3 -m http.server 8000` (or use any local HTTP server).

3. Open `localhost:8000` in your browser.
