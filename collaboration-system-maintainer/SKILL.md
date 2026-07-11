---
name: collaboration-system-maintainer
description: Maintain a portable local collaboration-memory system for AI agent work. Use when the user asks to initialize, update, organize, or maintain a collaboration system; asks what is worth preserving, worth remembering, worth capturing, 值得沉淀, or 可以沉淀 from the current task; asks to update long-term memory, update collaboration system, maintain collaboration memory, 整理长期记忆库, 更新协作系统, or 维护协作系统; or asks to preserve project retrospectives, user preferences, collaboration profiles, decision standards, communication habits, SOPs, and Agent-user workflow rules as action-oriented memory. The skill locates or initializes a user-owned collaboration-system folder outside the skill root, preserves existing content, and routes project-based content to review while routing user-and-Agent collaboration patterns to long-term-memory.
---

# Collaboration System Maintainer

Maintain a portable local collaboration-memory folder. The default English folder name is `collaboration-system`. Chinese users may use `协作系统`. The folder location is variable; the folder name should be stable within a workspace.

Do not store user memory inside this skill folder. Treat the skill as the tool and the collaboration-system folder as the user's data.

## Core Model

The collaboration system has two main knowledge areas:

- `review/` is project-based. It stores project maps, project retrospectives, project-specific SOPs, representative project cases, project failure modes, and project asset indexes.
- `long-term-memory/` is user-and-collaboration based. It stores the user's preferences, collaboration profile, decision standards, cross-project failure protections, daily communication habits, and preferred Agent workflow order.

Concrete project content must not be written into `long-term-memory/`.

## Operating Modes

### Short-Term Capture Mode

Trigger this mode when the user says phrases like:

- `what is worth preserving`
- `what should be remembered`
- `what is worth capturing`
- `anything worth capturing?`
- `capture this task`
- `save the useful takeaways`
- `值得沉淀`
- `可以沉淀`
- `有什么要记住`
- `这次任务有什么值得记录`

Goal: capture only reusable information from the current task or conversation.

Default behavior:

1. Locate the target collaboration-system folder.
2. Read its entry file and long-term-memory index if they exist.
3. If the task involves a concrete project, read `review/project-retrospectives/<project>.md` when available.
4. Decide whether the current task contains information worth preserving: project facts, project-derived SOP, user preferences, communication habits, decision standards, or Agent collaboration patterns.
5. Update only the smallest relevant file.
6. Do not rewrite broad review files or reorganize the whole system unless explicitly requested.
7. Report what was captured and what was intentionally not captured.

Prefer writing to:

- `review/project-retrospectives/<project>.md`
- `review/03-effective-sop.md`
- `long-term-memory/01-user-preferences.md`
- `long-term-memory/02-collaboration-profile.md`
- `long-term-memory/03-decision-standards.md`
- `long-term-memory/04-failure-modes.md`
- `long-term-memory/05-workflows.md`
- `long-term-memory/06-inbox.md`

### Full Maintenance Mode

Trigger this mode when the user says phrases like:

- `update collaboration system`
- `maintain collaboration memory`
- `organize long-term memory`
- `refresh project retrospective`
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
5. Update project-based review files when project state changed.
6. Update long-term user/collaboration memory when user preferences, communication habits, decision standards, or Agent workflow rules changed.
7. Update indexes when files are added, renamed, moved, or deleted.
8. Report every file created, moved, deleted, or updated.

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
│   ├── 02-project-map.md
│   ├── project-retrospectives/
│   ├── 03-effective-sop.md
│   ├── 04-case-retrospective.md
│   └── 05-failure-modes.md
├── long-term-memory/
│   ├── 00-index.md
│   ├── 01-user-preferences.md
│   ├── 02-collaboration-profile.md
│   ├── 03-decision-standards.md
│   ├── 04-failure-modes.md
│   ├── 05-workflows.md
│   └── 06-inbox.md
└── templates/
    ├── task-start-card.md
    ├── task-retro-card.md
    ├── delivery-check-card.md
    └── memory-entry-template.md
```

Chinese users may use equivalent Chinese names.

If a required file is missing during initialization, create a concise default version. If it exists, preserve it.

## What To Preserve

Preserve information when it will likely help future work, including:

- concrete project facts, project status, project SOPs, project cases, project failure modes, and project asset indexes
- durable user preferences
- user communication habits, collaboration profile, decision standards, risk preferences, and preferred Agent workflow order
- cross-project collaboration failure modes and protections
- reusable human-facing instructions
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
- Does this note help future Agents understand a project or understand how to work with the user?

If both answers are no, skip it.

## Routing Decision Rules

Before writing, classify the note by its future use. Do not route only by keywords.

Core routing:

- Project-based content goes to `review/`.
- User-and-Agent collaboration patterns go to `long-term-memory/`.

Use this decision table:

- If the note answers "what happened in this project, what changed, what state is it in, or what project-specific SOP should be followed", write to `review/project-retrospectives/<project>.md`, `review/02-project-map.md`, `review/03-effective-sop.md`, `review/04-case-retrospective.md`, or `review/05-failure-modes.md`.
- If the note answers "how to create, configure, develop, import, upload, submit for review, publish, or fill platform fields for a concrete product/project", write to `review/project-retrospectives/<project>.md` or `review/03-effective-sop.md`, not to `long-term-memory/05-workflows.md`.
- If the note answers "what stable preference, communication habit, decision standard, risk preference, or workflow order does the user have when working with Agents", write to `long-term-memory/01-user-preferences.md`, `long-term-memory/02-collaboration-profile.md`, `long-term-memory/03-decision-standards.md`, or `long-term-memory/05-workflows.md`.
- If the note answers "what mistake happened because of Agent-user collaboration and how should future Agents prevent it", write to `long-term-memory/04-failure-modes.md` when it is cross-project; write to `review/05-failure-modes.md` when it is mainly project-review evidence.
- If the correct route is unclear, write a short dated item to `long-term-memory/06-inbox.md` and mark the routing question.

If a note contains both project facts and user collaboration preferences, split it into two entries.

Example: "how to create a mini program project, import it into WeChat DevTools, configure AppID, upload a version, submit for review, or fill platform fields" should be routed to `review/project-retrospectives/<project>.md` or `review/03-effective-sop.md`. If that work reveals the user's stable preference for how Agents should confirm, remind, or verify, summarize that separately in `long-term-memory/`.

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

Route profile observations into `long-term-memory/01-user-preferences.md`, `long-term-memory/02-collaboration-profile.md`, `long-term-memory/03-decision-standards.md`, `long-term-memory/04-failure-modes.md`, or `long-term-memory/05-workflows.md`.

Keep profile notes work-related and action-oriented. Do not make psychological, medical, or diagnostic claims. Label inferences as inferences and keep evidence snippets short.

## Write Routing

Route updates as follows:

- Project map/status: `review/02-project-map.md`
- Project retrospective: `review/project-retrospectives/<project>.md`
- Project-derived SOP: `review/03-effective-sop.md`
- Representative project cases: `review/04-case-retrospective.md`
- Project failure modes: `review/05-failure-modes.md`
- User preferences: `long-term-memory/01-user-preferences.md`
- Collaboration profile: `long-term-memory/02-collaboration-profile.md`
- Decision standards: `long-term-memory/03-decision-standards.md`
- Cross-project collaboration failure modes: `long-term-memory/04-failure-modes.md`
- Daily communication habits and preferred Agent workflow order: `long-term-memory/05-workflows.md`
- Unclassified but potentially useful material: `long-term-memory/06-inbox.md`
- Human-facing explanations: `human read first.md` or project-level `human read first.md`

## Writing Rules

- Preserve existing content unless the user explicitly asks for cleanup or migration.
- Prefer appending dated sections over rewriting files.
- Keep entries short and structured.
- Separate facts, decisions, inferences, and open questions.
- Mark uncertain information as pending confirmation.
- Update indexes when adding, moving, deleting, or renaming files.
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
Deleted or moved files:
- <path>
Not captured:
- <reason>
Next suggestions:
- <next action>
```

If no files were changed, say so clearly.