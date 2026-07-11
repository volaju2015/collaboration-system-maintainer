# Human Read First

This file is for humans who want to understand what this skill does before installing or using it.

## What This Skill Is

`collaboration-system-maintainer` is a maintenance skill for a local folder such as `collaboration-system` or `协作系统`.

It helps an AI agent decide what is worth preserving from work and where to write it.

It does not include your private memory. It is only the tool.

## The Main Rule

Project-based content goes to `review/`.

User-and-Agent collaboration patterns go to `long-term-memory/`.

That means concrete project steps, platform setup, upload/review/publish procedures, and project status should not be mixed into long-term user memory.

## When To Use It

Use it after a task when you want to ask:

```text
What is worth preserving from this task?
```

Use it periodically when you want to ask:

```text
Update collaboration system.
```

Use it only with explicit permission when creating a new collaboration system:

```text
Initialize a new collaboration system here.
```

## What It Preserves

It can preserve:

- project retrospectives
- project SOPs
- user preferences
- decision standards
- communication habits
- recurring failure modes
- useful templates
- work-related collaboration patterns

## What It Avoids

It should not preserve:

- ordinary chat logs
- one-off temporary steps
- unverified guesses as facts
- private data unless explicitly requested
- psychological, medical, or diagnostic claims

## Important Rule

The skill folder is not the memory folder.

Keep your real memory in your own local `collaboration-system` folder. Do not publish that folder unless you intentionally want to share it.