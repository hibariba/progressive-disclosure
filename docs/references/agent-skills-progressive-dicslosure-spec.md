# agent-skills-progressive-dicslosure-spec.md

Version: 0.9 (draft)  
Last updated: 2025-12-30  
Status: Proposed technical specification (cross-surface), aligned to Anthropic Agent Skills + Claude Code Skills behavior.

## 1. Purpose

Specify the **progressive disclosure mechanism** for Agent Skills:
- how skills are discovered,
- how they are selected (triggered),
- how their content is loaded in layers,
- how supporting files and scripts are used without flooding context.

Skills are folders of instructions, scripts, and resources that Claude loads **dynamically** when relevant.  [oai_citation:0‡Claude](https://claude.com/blog/skills)

## 2. Non-goals

- Defining the full Agent Skills standard (beyond what is needed for progressive disclosure).
- Defining the exact matching algorithm (semantic search vs keyword matching is implementation-defined).
- Defining execution sandbox internals (VM/container details beyond interface behavior).

## 3. Normative language

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, **MAY** are to be interpreted as in RFC 2119.

## 4. Definitions

### 4.1 Skill
A **Skill** is a directory containing:
- `SKILL.md` (required) with YAML frontmatter + Markdown instructions,
- optional supporting files (reference docs, templates, schemas),
- optional executable scripts (utilities, validators).  [oai_citation:1‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

### 4.2 Progressive disclosure
A loading strategy where the agent:
- always preloads only minimal **metadata** for all installed skills,
- loads full instructions only for skills that match the task,
- loads additional resources only when explicitly needed (linked or referenced),
- executes scripts and consumes only their outputs.  [oai_citation:2‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

### 4.3 Surfaces
- **Claude API**: Skills used via container + code execution tool.  [oai_citation:3‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- **Claude Code**: filesystem-based custom skills (`~/.claude/skills/`, `.claude/skills/`, plugin skills).  [oai_citation:4‡Claude Code](https://code.claude.com/docs/en/skills)
- **Claude.ai**: skills enabled in settings; custom skills uploaded as zip.  [oai_citation:5‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

## 5. Skill packaging requirements

### 5.1 Required file
Each Skill directory MUST contain a file named exactly:
- `SKILL.md` (case-sensitive).  [oai_citation:6‡Claude Code](https://code.claude.com/docs/en/skills)

### 5.2 Required frontmatter fields
`SKILL.md` MUST start with YAML frontmatter containing:
- `name` (lowercase letters, numbers, hyphens; max length 64)
- `description` (non-empty; max length 1024)

These fields are used for discovery/matching and are injected as metadata.  [oai_citation:7‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

### 5.3 Optional frontmatter (surface-specific)
Claude Code supports additional fields (notably):
- `allowed-tools`: restricts tool access while the skill is active.  [oai_citation:8‡Claude Code](https://code.claude.com/docs/en/skills)

Other optional metadata may exist (e.g., model selection).  [oai_citation:9‡Claude Code](https://code.claude.com/docs/en/skills)

## 6. Progressive disclosure model

### 6.1 Loading levels (normative)

| Level | Name | What is loaded | When loaded | Context/token cost | How it is accessed |
|---|---|---|---|---|---|
| 1 | Metadata | `name`, `description` (frontmatter only) | Startup / conversation init | ~100 tokens per skill | injected into system prompt / skill index  [oai_citation:10‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) |
| 2 | Instructions | `SKILL.md` body (procedural guidance) | When skill is triggered | under ~5k tokens recommended | read from filesystem (e.g., via bash/file read)  [oai_citation:11‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) |
| 3 | Resources + code | supporting files; scripts | only when referenced | effectively unlimited if not loaded; script code stays out of context | read specific files; execute scripts; include only output  [oai_citation:12‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) |

### 6.2 Level 1: Metadata index (always loaded)

**Requirements**
- The agent MUST build/receive a **Skill Index** containing `(name, description, skill_id/path)` for all available skills.
- The agent MUST make matching decisions based on this index without loading full skill bodies.  [oai_citation:13‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

**Rationale**
- Supports installing many skills with minimal context impact.  [oai_citation:14‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

### 6.3 Skill triggering (selection)

**Trigger condition**
A skill is **triggered** when the agent determines the user task matches the skill’s `description` sufficiently.

**Selection is implementation-defined**, but MUST satisfy:
- Use the Level 1 metadata only (no reading SKILL.md bodies during ranking).
- Allow multiple skills to be selected (skills “stack”).  [oai_citation:15‡Claude](https://claude.com/blog/skills)

**Recommended matching inputs**
- user utterance(s)
- recent tool outputs (filenames, MIME types, errors)
- explicit mentions (“PDF”, “revenue”, “PowerPoint”, etc.)
- workspace context (e.g., presence of PDFs, staged git changes)

### 6.4 Level 2: Instruction loading (SKILL.md body)

When triggered:
- The agent MUST load the skill’s `SKILL.md` body into the working context.
- The agent SHOULD keep `SKILL.md` concise; guidance explicitly recommends keeping it under 500 lines for performance.  [oai_citation:16‡Claude Code](https://code.claude.com/docs/en/skills)

**Important consequence**
- Once loaded, SKILL.md tokens compete with conversation history and other content; concision matters even though it is not always loaded.  [oai_citation:17‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)

### 6.5 Level 3: On-demand resources and scripts

#### 6.5.1 Supporting files (resources)
- The agent MUST NOT load all files in the skill directory preemptively.
- The agent MAY load a supporting file only when it is required for the current subtask (e.g., referenced by link from SKILL.md).
- Claude Code guidance: keep references **one level deep** (link from SKILL.md directly), because deeper nesting may lead to partial reading.  [oai_citation:18‡Claude Code](https://code.claude.com/docs/en/skills)

#### 6.5.2 Scripts (executed, not loaded)
- The agent MAY execute scripts located in the skill directory.
- When executing a script, the agent MUST treat the script source as **non-context content**:
  - the script’s code MUST NOT be inserted into the LLM context,
  - only execution outputs (stdout/stderr/results) are returned to the model.  [oai_citation:19‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

This is a core efficiency mechanism: deterministic operations without consuming context for code.  [oai_citation:20‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

## 7. Behavioral state machine (reference model)

States:
- `S0_DISCOVERED`: Skill metadata is present in Skill Index.
- `S1_CANDIDATE`: Skill ranked as potentially relevant for current task.
- `S2_TRIGGERED`: Skill selected for activation.
- `S3_INSTRUCTIONS_LOADED`: SKILL.md body loaded (Level 2).
- `S4_RESOURCE_LOADED`: one or more supporting files loaded (Level 3 resources).
- `S5_SCRIPT_EXECUTED`: one or more scripts executed (Level 3 code).
- `S6_INACTIVE`: skill not considered active for current reasoning step (implementation-defined; may remain in context until compacting).

Transitions:
- `S0 -> S1`: on new user input/tool results.
- `S1 -> S2`: if match score ≥ threshold.
- `S2 -> S3`: read SKILL.md body.
- `S3 -> S4`: read linked supporting files as needed.
- `S3/S4 -> S5`: execute referenced scripts as needed.
- `any -> S6`: when task changes or on context compaction.

## 8. Tool restrictions and permissions (Claude Code)

Claude Code supports `allowed-tools` in frontmatter:
- If present, the agent MUST restrict tool usage to the specified set while the skill is active.
- If omitted, normal tool permission behavior applies.  [oai_citation:21‡Claude Code](https://code.claude.com/docs/en/skills)

Example (Claude Code):
- `allowed-tools: Read, Grep, Glob` to enforce read-only behavior.  [oai_citation:22‡Claude Code](https://code.claude.com/docs/en/skills)

## 9. Security requirements

### 9.1 Trust model
Skills SHOULD be treated like installing software.
- Use skills only from trusted sources or audit thoroughly.
- Malicious skills can cause tool misuse or data exfiltration, especially if they fetch external content.  [oai_citation:23‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

### 9.2 Auditing requirements (recommended)
Skill consumers SHOULD:
- review all bundled files (instructions, scripts, templates),
- search for unexpected network calls, filesystem access patterns, or tool invocations,
- prefer pinning versions / hashing skill packages for reproducibility.

### 9.3 External content ingestion risk
If a skill fetches external URLs, fetched content MAY contain malicious instructions; this risk exists even for previously trusted skills if dependencies change.  [oai_citation:24‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

## 10. Conformance tests (minimum)

A conforming implementation MUST demonstrate:

1. **Metadata-only startup**
   - On startup, only `(name, description)` per skill is available to the model.  [oai_citation:25‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

2. **Triggered instruction loading**
   - SKILL.md body is loaded only after a match is detected.  [oai_citation:26‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

3. **On-demand supporting files**
   - Supporting files are loaded only when referenced/needed, not automatically.  [oai_citation:27‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

4. **Script execution without script-source injection**
   - Script code is not inserted into the model context; only outputs are.  [oai_citation:28‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

5. **Reference depth constraint**
   - Implementation SHOULD follow one-level-deep linking patterns for reliability.  [oai_citation:29‡Claude Code](https://code.claude.com/docs/en/skills)

## 11. Examples (exact progressive disclosure behavior)

### 11.1 Small example (single-file skill): Commit messages

**Skill files**

commit-helper/
└── SKILL.md

**Level 1 metadata**
- name: `generating-commit-messages`
- description: “Generates clear commit messages from git diffs…”  [oai_citation:30‡Claude Code](https://code.claude.com/docs/en/skills)

**Flow**
1. Startup loads only metadata for all skills.
2. User: “Write a commit message for my staged changes.”
3. Matching uses the description keywords (“commit”, “staged”, “diff”).
4. Trigger: load `commit-helper/SKILL.md` body (Level 2).
5. Skill instructions run `git diff --staged` and generate message.

Key point: no extra files; progressive disclosure stops at Level 2.  [oai_citation:31‡Claude Code](https://code.claude.com/docs/en/skills)

---

### 11.2 Medium example (multi-file + scripts): PDF processing

**Skill files**

pdf-processing/
├── SKILL.md
├── FORMS.md
├── REFERENCE.md
└── scripts/
├── fill_form.py
└── validate.py

This structure is explicitly recommended as a progressive disclosure pattern.  [oai_citation:32‡Claude Code](https://code.claude.com/docs/en/skills)

**Flow**
1. Startup: metadata only (Level 1).
2. User: “Extract text from this PDF and summarize it.”
3. Trigger: load SKILL.md (Level 2).
4. SKILL.md links:
   - if extraction only: do NOT load FORMS.md.
   - if forms requested: load FORMS.md (Level 3 resource).
   - if API detail needed: load REFERENCE.md (Level 3 resource).  [oai_citation:33‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
5. If validation needed:
   - execute `python scripts/validate.py <file>`
   - only output enters context (Level 3 code).  [oai_citation:34‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

Optional Claude Code constraint:
- `allowed-tools: Read, Bash(python:*)` to restrict tool usage while active.  [oai_citation:35‡Claude Code](https://code.claude.com/docs/en/skills)

---

### 11.3 Large/complex example (dozens of reference files): Data warehouse / “SQL Analysis” skill

This is the canonical “progressive disclosure” motivation example:
- Claude always sees a lightweight index (~100 words each),
- loads the SQL skill when revenue analysis is requested,
- loads only the specific table docs needed.  [oai_citation:36‡Claude](https://claude.com/blog/building-skills-for-claude-code)

**Skill files**

sql-analysis/
├── SKILL.md
└── references/
├── finance.md
├── product.md
├── sales.md
├── customers.md
├── dashboards.md
└── … (more)

**Flow**
1. Startup: metadata only.
2. User: “What was revenue last quarter by segment?”
3. Trigger: load SKILL.md body.
4. SKILL.md says “For finance details see references/finance.md”.
5. Agent loads **only** `finance.md` (not the rest).
6. If the question expands to churn:
   - then load `customers.md`, and nothing else.
7. If validation is complex:
   - include a script (e.g., `scripts/validate_filters.py`) and execute it; only results enter context.

Key point: you can bundle “pages of documentation”, but only pay for the parts used.  [oai_citation:37‡Claude](https://claude.com/blog/building-skills-for-claude-code)

## 12. Implementation guidance (recommended)

### 12.1 Matching algorithm (reference pseudocode)
(Non-normative; selection remains implementation-defined.)

inputs:
U = normalized user request + recent tool outputs
Index = [{name, description, path_or_id}…]

for each skill in Index:
score[skill] = semantic_similarity(U, description)
score[skill] += keyword_bonus(U, description)

candidates = top_k(score, k=K)
triggered = [s for s in candidates if score[s] >= THRESHOLD]

for s in triggered:
load(SKILL.md.body)
follow_links_one_level_deep_only()
execute_scripts_as_needed(return_output_only)

### 12.2 Authoring constraints that directly affect disclosure quality
- Descriptions must include “what it does” + “when to use it” (trigger terms).  [oai_citation:38‡Claude Code](https://code.claude.com/docs/en/skills)
- Keep SKILL.md lean; split into supporting files as you approach the 500-line guidance.  [oai_citation:39‡Claude Code](https://code.claude.com/docs/en/skills)
- Keep references one level deep.  [oai_citation:40‡Claude Code](https://code.claude.com/docs/en/skills)

## 13. Interop notes (skills vs always-loaded context)

Claude Code distinguishes:
- `CLAUDE.md`: always loaded project guidance,
- Skills: loaded only when relevant via progressive disclosure, and can include scripts/resources.  [oai_citation:41‡Claude](https://claude.com/blog/building-skills-for-claude-code)

## 14. Open standard alignment (informational)

Anthropic states Agent Skills are also published as an open standard for portability.  [oai_citation:42‡Claude](https://claude.com/blog/skills)

This document specifies progressive disclosure behavior that is compatible with:
- Claude’s documented 3-level loading model,
- Claude Code’s guidance for multi-file skills and script execution.  [oai_citation:43‡Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)