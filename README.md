# Collaboration System Maintainer Skill

A Codex/AI-agent skill for maintaining a local collaboration-memory system.

This repository publishes the **tooling and template**, not anyone's private memory. Users keep their own collaboration system locally and decide what to preserve.

## Core Idea

The collaboration system separates two kinds of memory:

- `review/`: project-based retrospectives, project SOPs, project cases, project failure modes, and project asset maps.
- `long-term-memory/`: user-and-Agent collaboration patterns, user preferences, communication habits, decision standards, and preferred Agent workflow order.

Concrete project steps do not belong in long-term user memory.

## What It Does

This skill helps an AI agent:

- capture useful takeaways from the current task
- update project retrospectives
- maintain long-term collaboration memory
- preserve user preferences and collaboration patterns
- keep project content separate from user-and-Agent collaboration memory
- avoid writing memory into the skill folder itself
- avoid creating a memory folder unless the user explicitly asks

## Trigger Examples

Short-term capture:

```text
What is worth preserving from this task?
Anything worth capturing?
Save the useful takeaways.
这次有什么值得沉淀的？
有什么可以沉淀？
```

Full maintenance:

```text
Update collaboration system.
Maintain collaboration memory.
Organize long-term memory.
帮我更新协作系统。
整理长期记忆库。
```

Initialization:

```text
Initialize a new collaboration system in this workspace.
Create a collaboration-system folder here.
初始化协作系统。
```

## Install

Copy the `collaboration-system-maintainer/` folder into your Codex skills directory.

Typical location:

```text
~/.codex/skills/collaboration-system-maintainer
```

On Windows this may be:

```text
C:\Users\<you>\.codex\skills\collaboration-system-maintainer
```

Restart Codex after installing.

## Recommended Workspace Setup

In your workspace, create a local memory folder such as:

```text
<workspace>/collaboration-system
```

Chinese users may prefer:

```text
<workspace>/协作系统
```

You can copy the example template from:

```text
examples/minimal-collaboration-system/collaboration-system
```

Then add an `AGENTS.md` file to your workspace that tells agents to read the collaboration system before starting complex work. See:

```text
examples/workspace/AGENTS.md
```

## Privacy

Do not publish your real collaboration system unless you intentionally want to share it.

Your real memory may contain:

- personal preferences
- private project names
- local filesystem paths
- client or company information
- work habits and decision patterns
- sensitive troubleshooting notes

For public repositories, share this skill and empty templates only.

## Repository Contents

```text
collaboration-system-maintainer/
├── SKILL.md
├── human read first.md
└── agents/
    └── openai.yaml

examples/
├── minimal-collaboration-system/
│   └── collaboration-system/
│       ├── review/
│       │   └── project-retrospectives/
│       ├── long-term-memory/
│       └── templates/
└── workspace/
    └── AGENTS.md
```

## License

Choose a license before publishing. MIT is a reasonable default for a template-style skill.