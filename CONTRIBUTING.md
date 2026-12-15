# Contributing to Heliview

Thank you for helping map human knowledge. Before submitting a Pull Request, please ensure your changes strictly follow the [Heliview Manifesto](data/meta/README.md).

## Checklist for New Nodes

1. **English Only:** All graph nodes must be written in clear, concise English.

2. **Double Enter:** Always leave a blank line between paragraphs and list items.

3. **Parent Link:** Every node except the root must start with `↑ [Parent Title](../README.md)` (for branch `README.md`) or `↑ [Parent Title](README.md)` (for leaf `.md` files) right below the `# Title`.

4. **Zero URIs & Brands:** Never include external URIs (any protocol schemes such as HTTP, HTTPS, FTP, etc.), domain names, or specific commercial platform names inside graph files. Use semantic search triggers: `[Query Label](?search=url+encoded+query)`.

5. **Respect the Boundary Law:** Stop branching when reaching a specific tool or discipline. Do not write tutorials, API references, or step-by-step guides.

6. **Red Links (`🔴`):** When creating a node listed as `🔴` in its parent, remove the `🔴` marker from the parent file in the same commit.

## Mirror Site & Translation

The repository renders live via GitHub Pages (`index.html`). Built-in translation and search engine selection work client-side without modifying repository files.
