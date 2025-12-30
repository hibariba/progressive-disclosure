# Claude Chierarchical Context tree

Claude treats `CLAUDE.md` as a hierarchical, context-scoped instruction system: one global layer plus a tree of project and subdirectory files that are merged and filtered based on where you run `claude` and which files it touches.[1][2][3]

## Layers of CLAUDE.md

- **Global/user-level**: A user `CLAUDE.md` (or equivalent “global rules” file) defines personal defaults (style, review preferences, general workflows) that apply to all projects on your machine.[3][4]
- **Project root**: `your-project/CLAUDE.md` is the main onboarding doc for that repo; Claude loads it automatically when you start in that directory, and it forms the base policy for the whole tree.[1][5]
- **Subdirectory-specific**: Additional `CLAUDE.md` files in subfolders (e.g. `frontend/CLAUDE.md`, `services/payments/CLAUDE.md`, `tests/CLAUDE.md`) add or refine rules for work in those subtrees.[2][6]

## How hierarchy & precedence work

- When you start Claude in a directory, it first loads the **nearest `CLAUDE.md` up the tree**: current dir, then parents, then root of the repo, plus your global file.[7][3]
- **More specific beats more general**: if a subdirectory `CLAUDE.md` contradicts a root one, Claude treats the more local file as higher priority guidance for tasks in that scope.[3][4]
- Claude conceptually merges all applicable files into a unified “system+project prompt,” preserving general rules unless explicitly overridden by local ones (e.g., special testing rules under `tests/`).[3][8]

## Nested CLAUDE.md in large trees

- **Discovery rule**: Claude “discovers” `CLAUDE.md` files in subdirectories under your current working directory but does **not** eagerly load every one at startup in very large trees.[2][9]
- **On-demand inclusion**: a nested `CLAUDE.md` is pulled into context when Claude reads or edits files **in that directory or below**, keeping context lean until those areas are touched.[2][6]
- This means e.g. `apps/web/CLAUDE.md` only becomes active once you ask Claude to inspect or change code under `apps/web/…`, even though you started in the monorepo root.[6][7]

## Typical structure in a big monorepo

- **Root**: high-level “why/what/how”, architecture map, repo etiquette in `CLAUDE.md`.[1][8]
- **Domain folders**: domain-specific guidance in nested files, such as:
  - `frontend/CLAUDE.md` – React/Next style, CSS strategy, frontend testing norms.[6][2]
  - `backend/CLAUDE.md` – API patterns, DB access rules, error-handling policies.[2][3]
  - `tests/CLAUDE.md` – conventions for fixtures, mocking, coverage expectations.[6][10]

As you navigate and invoke Claude on different parts of a large tree, it automatically layers the relevant `CLAUDE.md` files so that instructions become **more specialized** the deeper you go, without overloading every task with the entire project’s rule corpus.[2][7]

Sources
[1] Claude Code: Best practices for agentic coding - Anthropic https://www.anthropic.com/engineering/claude-code-best-practices
[2] Manage Claude's memory - Claude Code Docs https://code.claude.com/docs/en/memory
[3] Cooking with Claude Code: The Complete Guide - Sid Bharath https://www.siddharthbharath.com/claude-code-the-complete-guide/
[4] Claude Code's Memory: Working with AI in Large Codebases https://thomaslandgraf.substack.com/p/claude-codes-memory-working-with
[5] How I Use Every Claude Code Feature - by Shrivu Shankar https://blog.sshh.io/p/how-i-use-every-claude-code-feature
[6] Claude Code customization guide: CLAUDE.md, skills, subagents ... https://alexop.dev/posts/claude-code-customization-guide-claudemd-skills-subagents/
[7] How Claude Code Loads Multiple Claude.md Files - LinkedIn https://www.linkedin.com/posts/kukicado_did-you-know-you-can-have-multiple-claudemd-activity-7365857806245167104-Vetm
[8] Writing a good CLAUDE.md | HumanLayer Blog https://www.humanlayer.dev/blog/writing-a-good-claude-md
[9] Claude Code reading nested CLAUDE.md files : r/ClaudeAI - Reddit https://www.reddit.com/r/ClaudeAI/comments/1kvt6nx/claude_code_reading_nested_claudemd_files/
[10] A week with Claude Code: lessons, surprises and smarter workflows https://dev.to/ujjavala/a-week-with-claude-code-lessons-surprises-and-smarter-workflows-23ip
[11] [BUG] CLAUDE.md in subfolders not really dealt with? #3529 - GitHub https://github.com/anthropics/claude-code/issues/3529
[12] CLAUDE MD Templates · ruvnet/claude-flow Wiki - GitHub https://github.com/ruvnet/claude-flow/wiki/CLAUDE-MD-Templates
[13] Quick tip for Claude Code: include your project's file tree in ... - Reddit https://www.reddit.com/r/ClaudeAI/comments/1o6rtb7/quick_tip_for_claude_code_include_your_projects/
[14] Claude Code overview - Claude Code Docs https://code.claude.com/docs/en/overview
[15] Common workflows - Claude Code Docs https://code.claude.com/docs/en/common-workflows
[16] Claude Code Tutorial #2 - CLAUDE.md Files & /init - YouTube https://www.youtube.com/watch?v=i_OHQH4-M2Y
[17] [BUG] CLAUDE.md files in subdirectories are not being ... - GitHub https://github.com/anthropics/claude-code/issues/2571
[18] Share your best Claude Code practices : r/ClaudeCode - Reddit https://www.reddit.com/r/ClaudeCode/comments/1lu1sho/share_your_best_claude_code_practices/
[19] Notes on CLAUDE.md Structure and Best Practices - callmephilip https://callmephilip.com/posts/notes-on-claude-md-structure-and-best-practices/
[20] A practical guide to common workflows in Claude Code docs - eesel AI https://www.eesel.ai/blog/common-workflows-docs-claude-code
