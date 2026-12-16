# Heliview Manifesto

↑ [Heliview](../README.md)

## Nodes

* [Full Node Template](full-node-template/README.md) - Canonical four-section blueprint showing all sections populated.

* [Branch Node Template](branch-node-template/README.md) - Minimal valid node with child nodes and `* None` in optional sections.

* [Leaf Node Template](leaf-node-template/README.md) - Minimal valid terminal node (`## Nodes` set to `* None`) with mandatory core concepts and search anchors.

## Core Concepts

* **Core Purpose:** Defines the architectural principles, structural guidelines, and evolution rules of the Heliview (`hv`) knowledge graph.

* **Pure Topology Principle:** Heliview stores exclusively the map and structure of knowledge - never textbooks, tutorials, or media files - and remains decoupled from external services.

* **The 3-7 Branching Guideline:** To respect human cognitive limits (Miller's Law, 7 +- 2 items), nodes should aim for 3 to 7 child nodes, triggering semantic grouping on overflow (> 7) or merging on underflow (< 3).

* **Unified Node Schema:** Every node without exception follows a strict header sequence (`# Node Title`, `↑ [Parent Node Title]`) followed immediately by four sections (`Nodes`, `Core Concepts`, `Connections`, `Search Anchors`) with no introductory paragraphs, keeping `Core Concepts` and at least `Nodes` or `Search Anchors` populated.

* **Uniform Directory Topology:** Every node in the graph is represented as a directory containing a `README.md` (`node-name/README.md`), eliminating standalone leaf files and preventing path breakage when a terminal node later expands with children.

* **Relative Hierarchy and Root-Anchored Connections:** Every non-root node uses `↑ [Parent Node Title](../README.md)` for its parent and relative paths (`child-node/README.md`) for its children, while horizontal `Connections` use graph-root paths (`/data/.../README.md`).

* **The Boundary Law (Depth Limit):** Branching stops at a Handoff Point when a topic shifts from domain essence and cross-domain utility to step-by-step tutorials, syntax details, or specific implementations.

* **Site-Agnostic Search Anchors:** External protocol URIs and commercial platform names are strictly prohibited; nodes point outward via timeless semantic search triggers (`?search=...`).

* **Unresolved Links (`🔴`):** Planned but uncreated child nodes are declared with `🔴` and a reserved path (`planned-node/README.md`), acting as a transparent, self-contained backlog.

* **Formatting Standard:** English only, using standard Markdown, strictly double `Enter` between all elements, and standard ASCII minus (`-`) instead of typographic dashes.

## Connections

* [Heliview](/data/README.md) - Top-level entry point of the knowledge map governed by these rules.

## Search Anchors

* [Knowledge graph ontology and taxonomy design principles](?search=Knowledge+graph+ontology+and+taxonomy+design+principles)

* [Miller's law cognitive load information architecture](?search=Miller%27s+law+cognitive+load+information+architecture)
