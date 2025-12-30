# agent-knowledge-base-spec.md

Version: 0.4 (draft)
Last updated: 2025-01-03
Status: Proposed technical specification for an Agent Knowledge Base (AKB) using multiple CLAUDE.md scope trees under `.akb/` and progressive disclosure.

## 1. Purpose

Specify a file format and loading model for an Agent Knowledge Base (AKB) that:
- organizes domain knowledge into arbitrarily deep, nested concepts,
- uses a CLAUDE.md hierarchy as the primary knowledge surface,
- supports progressive disclosure to minimize context load,
- provides explicit parent-to-child references with short descriptions,
- is implementable as a Python CLI tool.

## 2. Non-goals

- Defining an LLM prompt format or a specific retrieval model.
- Defining a UI or knowledge browser layout.
- Supporting executable scripts (AKB is data-only).
- Solving full-text search ranking (implementation-defined).

## 3. Normative language

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, MAY are to be interpreted as in RFC 2119.

## 4. Definitions

### 4.1 Agent Knowledge Base (AKB)
A directory containing a manifest and one or more CLAUDE.md scope trees that describe domains of knowledge.

### 4.2 AKB usage file
The `.akb/CLAUDE.md` file that explains how to use and interpret the AKB and enumerates available domains.

### 4.3 Scope domain
A top-level folder under `.akb/` that contains a scope tree for one domain and is listed in both `akb.yaml` and `.akb/CLAUDE.md`.

### 4.4 Scope node
A directory under a scope domain that contains a `CLAUDE.md` file describing a concept.

### 4.5 Scope chain
The ordered list of `CLAUDE.md` files from the domain root down to a target scope node.

### 4.6 Qualified ID
A stable identifier that combines `domain` and local `id` as `domain::id` (example: `payments::payment-methods/card-present`). Implementations MUST accept this format wherever an `id` is accepted.

### 4.7 Child reference
A parent-to-child link that includes the child concept ID and a short description of the child in the context of the parent.

### 4.8 Progressive disclosure
A loading strategy where only minimal metadata is loaded at startup; full scope nodes and resources are loaded only when needed.

### 4.9 Resource
A non-executable file referenced by a scope node (e.g., diagram, dataset, table). Scripts are not part of AKB.

## 5. Packaging requirements

### 5.1 Required files and directories
An AKB MUST contain:
- `akb.yaml` (manifest)
- `.akb/` directory
- `.akb/CLAUDE.md` (AKB usage file)
- `.akb/<domain>/` directory for each scope domain
- `.akb/<domain>/CLAUDE.md` (root scope file for each domain)

Optional:
- `resources/` directory for attachments
- `.akb/index.json` or `.akb/cache/` for generated indexes or caches

### 5.2 Canonical layout

```
my-akb/
  akb.yaml
  .akb/
    CLAUDE.md
    payments/
      CLAUDE.md
      payment-methods/
        CLAUDE.md
    risk/
      CLAUDE.md
    index.json
  resources/
    payments/
      fee-table.csv
```

## 6. Manifest (`akb.yaml`)

### 6.1 Required fields
`akb.yaml` MUST include:
- `name`: string
- `description`: string
- `version`: string (semantic version recommended)
- `scope_roots`: non-empty list of unique domain folder names under `.akb/` (e.g., `payments`, `risk`)

Each domain name MUST use lowercase letters, numbers, and hyphens, and be 1-64 characters.

### 6.2 Optional fields
- `root_id`: string (default `root`)
- `allow_multi_parent`: boolean (default true)
- `max_depth`: integer (for UI or export limits)
- `index_path`: string (default `.akb/index.json`)
- `default_locale`: string (e.g., `en-US`)

## 7. Scope file format (`CLAUDE.md`)

### 7.1 File placement
Each scope node MUST be stored at `.akb/<domain>/<id>/CLAUDE.md` where `<id>` matches the concept ID. The root scope file MUST be at `.akb/<domain>/CLAUDE.md`.

### 7.2 Required frontmatter
Each `CLAUDE.md` MUST start with YAML frontmatter containing:
- `id`: lowercase letters, numbers, hyphens, and `/` for path segments
- `title`: human-readable name
- `summary`: 1-3 sentences
- `children`: list (may be empty)

The `.akb/CLAUDE.md` usage file MUST follow the same frontmatter schema, with `children` listing each domain and its short description.

### 7.3 Child reference requirements
Each `children` entry MUST include:
- `id`: child concept ID
- `summary`: short description (1-2 sentences)

`children` entries in scope nodes MUST refer to concepts in the same domain. `children` entries in `.akb/CLAUDE.md` MUST refer to domain folder names and MUST match `scope_roots` listed in `akb.yaml`.

Optional child fields:
- `relationship`: string (e.g., `subtopic`, `example`, `prerequisite`)
- `order`: integer (display ordering)

### 7.4 Optional frontmatter
Recommended optional fields:
- `aliases`: list of strings
- `tags`: list of strings
- `status`: `draft` | `stable` | `deprecated`
- `updated`: date string (YYYY-MM-DD)
- `owners`: list of strings
- `related`: list of objects with `id` and `summary` (optionally `domain`)
- `resources`: list of objects with `path`, `type`, and `summary`

### 7.5 Body content
After frontmatter, the `CLAUDE.md` file MAY include Markdown body content. If present, it SHOULD use clear section headers such as `## Details`, `## Examples`, or `## References`.

### 7.6 Parent-to-child description rule
Each parent scope node MUST provide a short description for every child reference in `children`, even if the child node has its own `summary`. The parent description is contextual and MAY differ from the child summary.

## 8. Hierarchy, IDs, and depth

### 8.1 Root scope
Each domain root `.akb/<domain>/CLAUDE.md` MUST use `id: <root_id>` where `<root_id>` defaults to `root`.

### 8.2 Path mapping
For non-root nodes, `id` MUST match the directory path relative to `.akb/<domain>/`. Example:
- `id: payment-methods/card-present` maps to `.akb/<domain>/payment-methods/card-present/CLAUDE.md`.
The domain folder name is not part of the `id` path.

### 8.3 Immediate children only
`children` MUST reference only the next lower level (direct subdirectories). Parents MUST NOT list grandchildren.

### 8.4 Unlimited depth
The `children` relationship MUST support arbitrary depth. Implementations MUST NOT assume a single level.

### 8.5 Graph constraints
- The `children` relation MUST be acyclic.
- A concept MAY have multiple parents if `allow_multi_parent` is true.
- If `allow_multi_parent` is false, a child MUST appear in exactly one parent `children` list (unless it is the root).

### 8.6 Cross-domain constraints
- `children` references MUST NOT cross domain boundaries.
- `related` references MAY cross domains if `domain` is explicitly set; if omitted, the current domain is assumed.

### 8.7 Orphans
Scope nodes not reachable from their domain root SHOULD be reported as warnings by validators.

## 9. Progressive disclosure model (CLAUDE.md scope chain)

### 9.1 Loading levels

| Level | Name | What is loaded | When loaded |
| --- | --- | --- | --- |
| 0 | AKB usage | `.akb/CLAUDE.md` | Startup |
| 1 | Metadata index | `akb.yaml` plus frontmatter metadata | Startup or index build |
| 2 | Scope chain | `CLAUDE.md` bodies along a domain path | When a scope node is selected |
| 3 | Resources | Files listed in `resources` fields | Only when explicitly requested |

### 9.2 Discovery and on-demand inclusion
- Implementations MUST load `.akb/CLAUDE.md` at startup to provide AKB usage guidance and domain summaries.
- The agent SHOULD select one or more domains from `.akb/CLAUDE.md` before exploring domain content.
- Implementations MUST NOT eagerly load every nested `CLAUDE.md` at startup.
- The root scope file for a domain MAY be loaded at startup once that domain is selected.
- A nested `CLAUDE.md` MUST be loaded only when its parent is selected or when the user targets that node directly.

### 9.3 Scope chain precedence
- When a node is selected, implementations MUST load the scope chain from the domain root to the target node.
- More specific nodes take precedence over general ones if guidance conflicts.
- The chain SHOULD be presented in general-to-specific order for readability.

### 9.4 Metadata index
An implementation MUST be able to construct a metadata index using only frontmatter fields. The index SHOULD include at least:
- `domain`, `id`, `qualified_id`, `title`, `summary`, `tags`, `path`, `child_count`

Implementations MAY persist a generated index to `index_path` for fast startup.

## 10. Resource references (no scripts)

- Resource paths MUST be relative to the AKB root.
- Resource entries MUST NOT point to executable scripts.
- If a `resources` entry exists, `path`, `type`, and `summary` are required.

## 11. Validation requirements

A conforming validator MUST check:

1. **Manifest validity**
   - `akb.yaml` exists and required fields are present.
   - `scope_roots` is non-empty and contains unique entries.

2. **Scope file integrity**
   - `.akb/CLAUDE.md` exists.
   - `.akb/<domain>/CLAUDE.md` exists for each domain.
   - Each scope node directory contains `CLAUDE.md`.
   - Required frontmatter fields are present.
   - `.akb/CLAUDE.md` domain list matches `scope_roots`.

3. **ID and path consistency**
   - Each `id` is unique within its domain and matches its directory path.
   - The root `id` matches `root_id` for each domain.

4. **Reference integrity**
   - Every `children[].id` exists as a scope node in the same domain.
   - Every `children[].summary` is non-empty.
   - `related[].id` (if present) exists in the referenced domain.
   - `related[].domain` (if present) matches a domain in `scope_roots`.

5. **Graph constraints**
   - `children` graph is acyclic.
   - Multi-parent rules follow `allow_multi_parent`.

6. **Resource integrity**
   - Each `resources[].path` exists.
   - No resource path points to an executable script.

Validators SHOULD also report:
- unreachable scope nodes per domain (orphans),
- unused resources,
- overly long summaries (recommended <= 280 chars).

## 12. Conformance tests (minimum)

A conforming AKB implementation MUST demonstrate:

1. **Metadata-only startup**
   - Only the metadata index and `.akb/CLAUDE.md` are loaded; no domain scope files are loaded.

2. **Domain discovery**
   - `.akb/CLAUDE.md` is loaded and domain summaries are available before selecting a domain.

3. **Scoped loading**
   - Selecting a domain and node loads only its scope chain, not all nodes.

4. **On-demand resource loading**
   - Resources are loaded only when requested.

5. **Deep nesting support**
   - A chain of at least 3 levels is correctly traversed.

6. **Parent descriptions**
   - Every parent provides a short description for each child.

7. **Validation coverage**
   - Missing references and cycles are detected.

## 13. CLI requirements (Python)

### 13.1 Core commands
- `akb init <path> --domain <name> [--domain <name>...]`: create `akb.yaml`, `.akb/`, `.akb/CLAUDE.md`, and `.akb/<domain>/CLAUDE.md` for each domain.
- `akb add <id> --domain <name> --title <title> --summary <summary> [--parent <id>]`: create a scope node and optionally link it as a child.
- `akb link <parent_id> <child_id> --domain <name> --summary <summary> [--relationship <type>]`: add a child reference.
- `akb show <id> --domain <name> [--level metadata|content|full] [--scope local|chain]`: print a node and optional scope chain.
- `akb tree --domain <name> [--root <id>] [--depth <n>]`: render nested children.
- `akb search <query> [--domain <name>]`: search index fields.
- `akb validate [--format text|json]`: run validation rules and exit non-zero on errors.
- `akb export --format json [--domain <name>]`: export the graph for downstream use.
- `akb index`: build or refresh the metadata index.

When multiple domains exist, commands that target a node MUST include `--domain` or use a qualified ID. If a qualified ID is provided, `--domain` MAY be omitted.

### 13.2 Exit codes
- `0`: success (no validation errors)
- `1`: validation errors or invalid arguments
- `2`: unexpected runtime failure

## 14. Example

### 14.1 Manifest

```
name: payments-akb
description: Knowledge base for payment processing.
version: 1.0.0
scope_roots:
  - payments
  - risk
root_id: root
allow_multi_parent: true
```

### 14.2 AKB usage (`.akb/CLAUDE.md`)

```
---
id: akb-usage
title: AKB usage
summary: How to navigate and interpret the AKB scope tree.
children:
  - id: payments
    summary: Payment processing and transaction lifecycle knowledge.
  - id: risk
    summary: Fraud, risk scoring, and dispute handling guidance.
---
# AKB usage

## Details
Explain how scope chains are selected, how to read child summaries, and how to request resources.
```

### 14.3 Root scope: payments (`.akb/payments/CLAUDE.md`)

```
---
id: root
title: Payments AKB
summary: Entry point for payment processing knowledge.
children:
  - id: payment-methods
    summary: Major instrument types and how they differ.
  - id: transaction-lifecycle
    summary: Stages from authorization to settlement.
---
# Payments AKB

## Details
High-level orientation and domain boundaries.
```

### 14.4 Root scope: risk (`.akb/risk/CLAUDE.md`)

```
---
id: root
title: Risk AKB
summary: Entry point for risk and fraud knowledge.
children: []
---
# Risk AKB

## Details
High-level orientation for risk and dispute content.
```

### 14.5 Scope: payment-methods (`.akb/payments/payment-methods/CLAUDE.md`)

```
---
id: payment-methods
title: Payment methods
summary: Card, ACH, and wallet payment options with key tradeoffs.
children:
  - id: payment-methods/card-present
    summary: In-person card flows and terminal requirements.
  - id: payment-methods/card-not-present
    summary: Online card flows and risk considerations.
resources:
  - path: resources/payments/fee-table.csv
    type: csv
    summary: Representative fee schedule used in examples.
---
# Payment methods

## Examples
List typical scenarios and acceptance constraints.
```

### 14.6 Scope: card-present (`.akb/payments/payment-methods/card-present/CLAUDE.md`)

```
---
id: payment-methods/card-present
title: Card-present payments
summary: Transactions where the card is physically presented at the terminal.
children: []
---
# Card-present payments

## Details
Describe terminal setup, EMV requirements, and fallback rules.
```

## 15. Security and safety

AKB content is data-only; it MUST NOT include scripts. Resource files MAY still contain untrusted content. Implementations SHOULD treat AKB sources as untrusted unless explicitly vetted.

## 16. Change management

Implementations SHOULD preserve stable concept IDs across revisions. When a concept is superseded, mark `status: deprecated` and add a replacement in `related`.

## 17. Validation checklist (summary)

- Manifest present and valid
- Scope trees rooted at `.akb/<domain>/CLAUDE.md` for each domain
- `.akb/CLAUDE.md` domain list matches `scope_roots`
- Unique, well-formed IDs matching directory paths within each domain
- All child references exist and include summaries
- No cycles in `children`
- Resources exist and are non-executable
