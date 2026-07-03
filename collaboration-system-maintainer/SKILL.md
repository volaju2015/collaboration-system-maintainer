---
name: collaboration-system-maintainer
description: Maintain a portable local collaboration-memory folder for AI agent work. Use when the user asks to initialize, update, organize, or maintain a collaboration system; asks what is worth preserving, worth remembering, worth capturing, 值得沉淀, or 可以沉淀 from the current task; asks to update long-term memory, update collaboration system, maintain collaboration memory, 整理长期记忆库, 更新协作系统, or 维护协作系统; or asks to preserve working style, SOPs, collaboration preferences, decision standards, and behavior patterns as action-oriented memory. The skill locates or initializes a user-owned collaboration-system folder outside the skill root, preserves existing content, and updates review files, long-term memory, project notes, decisions, workflows, templates, and user-profile observations.
---

# Collaboration System Maintainer

Maintain a portable local collaboration-memory folder. The default English folder name is `collaboration-system`. Chinese users may use `协作系统`. The folder location is variable; the folder name should be stable within a workspace.

Do not store user memory inside this skill folder. Treat the skill as the tool and the collaboration-system folder as the user's data.

## Operating Modes

### Short-Term Capture Mode

Trigger this mode when the user says phrases like:

- `what is worth preserving`
- `what should be remembered`
- `capture this task`
- `save the useful takeaways`
- `anything worth capturing?`
- `值得沉淀`
- `可以沉淀`
- `有什么要记住`
- `这次任务有什么值得记录`

Goal: capture only reusable information from the current task or conversation.

Default behavior:

1. Locate the target collaboration-system folder.
2. Read its entry file and long-term-memory index if they exist.
3. Decide whether the current task contains information worth preserving: task facts, collaboration rules, reusable workflows, or user working-style/profile observations.
4. Update only the smallest relevant memory file.
5. Do not rewrite broad review files or reorganize the whole system.
6. Report what was captured and what was intentionally not captured.

Prefer writing to:

- `long-term-memory/01-user-preferences.md`
- `long-term-memory/02-project-notes/<project>.md`
- `long-term-memory/04-failure-modes.md`
- `long-term-memory/05-workflows.md`
- `long-term-memory/06-inbox.md`

For Chinese folder templates, map these to `长期记忆库/01_用户偏好.md`, `长期记忆库/02_项目记忆/`, `长期记忆库/04_踩坑与防护.md`, `长期记忆库/05_常用工作流.md`, and `长期记忆库/06_待沉淀信息.md`.

### Full Maintenance Mode

Trigger this mode when the user says phrases like:

- `update collaboration system`
- `maintain collaboration memory`
- `organize long-term memory`
- `refresh project memory`
- `update agent memory`
- `整理长期记忆库`
- `更新协作系统`
- `维护协作系统`
- `全面整理协作系统`

Goal: perform a broader maintenance pass over the collaboration system.

Default behavior:

1. Locate the target collaboration-system folder.
2. Check required folders and files.
3. Read `human read first.md`, the system entry file, and the long-term-memory index.
4. Review the inbox file and move clear items to proper files.
5. Update project memory files when project state changed.
6. Add decision records for durable decisions.
7. Update indexes when files are added or renamed.
8. Update review files only when the system-level collaboration pattern changed.
9. Check whether the task reveals stable user working style, SOP, decision standards, or collaboration preferences, and route those observations into the existing best-fit files.
10. Report every file created or updated.

### Initialization Mode

Trigger this mode only when the user explicitly asks to initialize or create a new collaboration system.

If a target path is provided, use it. If the user provides a workspace path and explicitly asks to create or initialize a new collaboration system, create or use `<workspace>/collaboration-system` unless the user specifies another folder name such as `协作系统`. If no path is clear, ask for the target location.

Create missing folders and files only when the user explicitly asks to initialize or create the collaboration system. Never create a new collaboration-system folder during ordinary short-term capture or full maintenance. Never overwrite existing user content.

## Locating the Collaboration System

Use this resolution order:

1. If the user provides an explicit collaboration-system path, use it.
2. If the user provides a workspace path, check `<workspace>/collaboration-system` and `<workspace>/协作系统`.
3. If the current working directory contains `collaboration-system` or `协作系统`, use it.
4. If not found, search upward from the current working directory for at most two parent levels, checking each parent for a child folder named `collaboration-system` or `协作系统`.
5. If exactly one candidate is found within that two-level upward search, use it.
6. If multiple candidates are found within scope, ask the user which one to use.
7. If none is found, ask the user for the correct collaboration-system location.

Never default to the skill root. Never write collaboration data into the skill folder. Never create a new collaboration-system folder unless the user explicitly asks to create or initialize it.

## Recommended Structure

A minimal English collaboration system may contain:

```text
collaboration-system/
├── human read first.md
├── collaboration-entry.md
├── review/
│   ├── 00-overview.md
│   ├── 01-collaboration-style.md
│   ├── 03-effective-sop.md
│   └── 05-failure-modes.md
├── long-term-memory/
│   ├── 00-index.md
│   ├── 01-user-preferences.md
│   ├── 02-project-notes/
│   ├── 03-decisions/
│   ├── 04-failure-modes.md
│   ├── 05-workflows.md
│   └── 06-inbox.md
└── templates/
    ├── task-start-card.md
    ├── task-retro-card.md
    ├── delivery-check-card.md
    └── memory-entry-template.md
```

Chinese users may use the equivalent Chinese names shown in `examples/minimal-collaboration-system/`.

If a required file is missing during initialization, create a concise default version. If it exists, preserve it.

## What To Preserve

Preserve information when it will likely help future work, including:

- durable user preferences
- user working style, SOP, decision standards, collaboration preferences, or repeated behavior patterns that affect how agents should work with the user
- project purpose, location, status, or entry points
- decisions that should not be re-litigated
- tested workflows or commands
- recurring failure modes and protections
- reusable templates or human-facing instructions
- changes to how the collaboration system itself should work

Do not preserve:

- ordinary conversation
- one-off temporary steps
- unverified guesses as facts
- sensitive details unless the user explicitly asks to preserve them
- information that will clearly expire soon
- content already easy to find in a nearby source file unless the memory adds routing value

Use these tests:

- Three months later, would this note help avoid repeated explanation or repeated mistakes?
- Does this note reveal a stable user working style, SOP, decision standard, collaboration preference, or behavior pattern that should change how future agents work?

If both answers are no, skip it.

## User Profile Dimension

Treat user profile as a preservation dimension, not as a mandatory separate file.

When a task reveals how the user works, record it only when it is useful for future collaboration. Prefer this structure:

```text
Observation:
<what the user said or repeatedly did>

Inference:
<what this suggests about working style, decision standards, or collaboration preference>

Collaboration advice:
<how future agents should act differently>
```

Route profile observations into the existing best-fit file first, such as `long-term-memory/01-user-preferences.md`, `review/03-effective-sop.md`, `review/05-failure-modes.md`, or `long-term-memory/05-workflows.md`.

Create a separate user-profile file only if the user explicitly asks for it or if profile observations become too large and scattered to use effectively.

Keep profile notes work-related and action-oriented. Do not make psychological, medical, or diagnostic claims. Label inferences as inferences and keep evidence snippets short.

## Write Routing

Route updates as follows:

- User preferences: `long-term-memory/01-user-preferences.md`
- User working-style/profile observations: write to the existing best-fit file first; prefer `long-term-memory/01-user-preferences.md`, `review/03-effective-sop.md`, `review/05-failure-modes.md`, or `long-term-memory/05-workflows.md`
- Project context: `long-term-memory/02-project-notes/<project>.md`
- Durable decisions: `long-term-memory/03-decisions/YYYY-MM-DD-topic.md`
- Failure modes and protections: `long-term-memory/04-failure-modes.md`
- Reusable workflows: `long-term-memory/05-workflows.md`
- Unclassified but potentially useful material: `long-term-memory/06-inbox.md`
- Index changes: `long-term-memory/00-index.md`
- Human-facing explanations: `human read first.md` or project-level `human read first.md`
- Collaboration review changes: `review/` files, only in full maintenance mode or when explicitly requested

## Writing Rules

- Preserve existing content.
- Prefer appending dated sections over rewriting files.
- Keep entries short and structured.
- Separate facts, decisions, inferences, and open questions.
- Mark uncertain information as pending confirmation.
- Update indexes when adding project memory or decision files.
- Use UTF-8 for Markdown files.
- If a write would be broad, ambiguous, or destructive, present an update plan first and ask for confirmation.

## Human Read First Rule

For important user-facing project folders, recommend or create a `human read first.md` when asked.

The file must explain in simple non-technical language:

- what the project is
- when to use it
- how to start
- what the main folders/files mean
- what not to touch casually
- what to read next if the user forgets

## Standard Output

End each run with:

```text
Mode: short-term capture / full maintenance / initialization
Collaboration system location: <path>
Decision: captured / not captured / initialized only / needs confirmation
Updated files:
- <path>
Not captured:
- <reason>
Next suggestions:
- <next action>
```

If no files were changed, say so clearly.
