# Heliview Manifesto

This document defines the architectural laws, structural topology, and evolution rules of the Heliview (`Helicopter view`, `hv`) knowledge graph.

## 1. Philosophy & Topology

* **1.1. Pure Topology Principle:** Heliview stores exclusively the map and structure of knowledge - never textbooks, tutorials, or media files - and remains decoupled from external services.

* **1.2. Uniform Directory Topology:** Every node in `data/` is represented exclusively as a directory containing a `README.md` (`node-name/README.md`). All other files inside `data/` (including standalone `.md` files, assets, or hidden files) are strictly prohibited so any terminal node can expand with children without breaking paths.

* **1.3. The 3-7 Branching Guideline:** To respect human cognitive limits (Miller's Law, 7 +- 2 items), branches should aim for 3 to 7 child nodes, triggering semantic grouping on overflow (> 7) or merging on underflow (< 3).

* **1.4. Unified Node Schema:** Every node without exception follows a strict header sequence (`# Node Title`, `↑ [Parent Node Title](../README.md)`, or `↑ [Heliview](README.md)` at root) followed immediately by four sections (`## Child Nodes`, `## Core Concepts`, `## Connections`, `## Search Anchors`) with no introductory paragraphs.

* **1.5. Mandatory Core Concepts:** The `## Core Concepts` section must always be populated in every node (`* None` is strictly prohibited) to define the domain's fundamental pillars and essence.

* **1.6. No Dead Ends (Inclusive OR Rule):** Every node must populate at least one of `## Child Nodes` or `## Search Anchors` so no navigation route ends in a dead end. If either of these sections is empty, mark it with `* None`.

* **1.7. Optional Connections:** The `## Connections` section is fully optional without restrictions; mark it with `* None` if empty.

* **1.8. The Boundary Law (Depth Limit):** Branching stops at a Handoff Point when a topic shifts from domain essence and cross-domain utility to step-by-step tutorials, syntax details, or specific implementations.

## 2. Links, Connections & Search Anchors

* **2.1. Relative Hierarchy & Root-Anchored Connections:** Every non-root node uses relative paths (`../README.md` and `child-node/README.md`) for vertical parent/child navigation, while horizontal `Connections` use graph-root paths (`/data/.../README.md`).

* **2.2. Connection Hygiene Law (Strict):** To prevent cross-domain noise, `Connections` are strictly limited to up to 7 items per node and obey two mandatory rules: **Asymmetry** (applied domains point to foundational prerequisites, never vice versa) and **Abstraction Climbing** (when linked to three or more children of a single branch, link to their common parent instead).

* **2.3. Search Anchor Structure (Recommended):** To avoid redundant queries across skill levels, nodes should strongly aim for 3 to 5 orthogonal search anchors covering three distinct roles: **Taxonomy & Overview** (domain map), **Foundations & Learning Path** (universal entry), and **Reference & Standards** (formal specifications).

* **2.4. Site-Agnostic Search Anchors:** External protocol URIs (HTTP, HTTPS, FTP, etc.) and commercial platform names are strictly prohibited; nodes point outward via timeless semantic search triggers (`?search=...`).

* **2.5. Unresolved Links (`🔴`):** Planned but uncreated child nodes are declared with `🔴` and a reserved path (`planned-node/README.md`). Each `🔴` marks an open, unfulfilled task in a transparent backlog and serves as a direct call to contributors to create and populate that node.

## 3. Formatting Standards

* **3.1. English Only:** All graph nodes must be written in clear, concise English.

* **3.2. Double Enter:** Strictly double `Enter` (a single blank line) must separate all Markdown elements (headings, paragraphs, list items).

* **3.3. ASCII Minus Only:** Only the standard ASCII minus (`-`) is allowed for separators and compound words; non-ASCII typographic dashes and hyphens (`em-dash`, `en-dash`, minus signs) are prohibited.

