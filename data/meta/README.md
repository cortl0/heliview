# Heliview Manifesto

↑ [Heliview (Root)](../README.md)

This document defines the core architectural principles, structural guidelines, and evolution rules of the Heliview (`hv`) knowledge graph.

## 1. Pure Topology Principle

Heliview stores **exclusively the map and structure of knowledge**.

* **No Content Duplication:** Nodes do not copy textbooks, documentation, or media files. They define the essence of a domain, its place in the global system, and point outward.

* **Agnostic to External Services:** Independent platforms or tools may reference `hv` node paths as a public standard, while `hv` remains completely decoupled and stores no external state.

## 2. The 3–7 Branching Guideline and Refactoring

To preserve a clear helicopter view and respect human cognitive limits (Miller's Law, 7 ± 2 items), branch nodes should aim for **3 to 7 child nodes**.

* **Overflow (> 7 children):** A signal to consider refactoring. When a branch becomes visually overloaded, related child nodes should be grouped into a new intermediate abstraction directory—provided the grouping is semantically justified.

* **Underflow (< 3 children):** A signal to review the structure. If it does not harm conceptual clarity, nodes may be merged with neighbors or flattened upward.

* **Root Evolution:** Discovering a deeper abstraction above the current root is a normal refactoring operation (`git mv`), not a system error.

## 3. File System Topology

The repository directory tree directly mirrors the graph structure:

* **Branch Node:** A directory containing a `README.md` (branch overview and links to children) plus child items.

* **Leaf Node:** A standalone `node-name.md` file located directly inside its parent directory.

* **Node Promotion:** When a leaf node gains child nodes, `node-name.md` is promoted to `node-name/README.md`.

* **Parent Link:** Every non-root node must include a link to its direct parent (`↑ [Parent Title](../README.md)` for branches, `↑ [Parent Title](README.md)` for leaves) immediately below its main heading.

## 4. The Boundary Law (Depth Limit)

Heliview acts strictly as a navigational map, never as a tutorial or encyclopedia. Branching must stop—turning a node into a leaf—the moment it reaches a **Handoff Point** to external primary sources.

A new child node is justified only if it satisfies the following boundary rules:

* **Cross-Domain Utility:** Other independent branches of the graph need to reference this node as a prerequisite or application domain.

* **Paradigm Over Implementation:** The node represents a distinct class of problems or fundamental methodology rather than specific language syntax, API details, frameworks, or library versions.

* **No How-To Content:** Once a topic shifts from *"What is this and how does it connect to the world?"* to *"How do I code, configure, or master this step by step?"*, it belongs outside Heliview.

## 5. Site-Agnostic Search Anchors (Zero URLs)

Direct external URIs (any protocol schemes such as HTTP, HTTPS, FTP, etc.) and references to specific websites or commercial platforms are strictly prohibited throughout the graph.

* **Semantic Queries:** Nodes point outward using timeless, conceptual search queries written as relative search triggers (for example: `[C++ standard library reference](?search=C%2B%2B+standard+library+reference)`).

* **Client-Side Resolution:** The mirror site intercepts these triggers and opens the query in the user's chosen search engine in one click.

## 6. Unresolved Links (Red Links Protocol)

To make missing branches visible and provide a clear backlog without external issue trackers, any node may declare planned but uncreated child nodes using the `🔴` marker and a reserved relative path:

* **Syntax:** `* 🔴 [Node Title](reserved-slug.md) — Brief scope definition.`

* **Activation:** When a contributor creates the target file (promoting the parent leaf to `parent-name/README.md` if necessary), the link is moved to the active child list and the `🔴` marker is removed.

## 7. Formatting Standard

* **Language:** English only.

* **Syntax:** Standard Markdown using double `Enter` (a blank line) for all paragraph breaks to ensure identical rendering across GitHub, VS Code, Obsidian, and static site generators.
