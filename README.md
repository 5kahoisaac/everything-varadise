# everything-varadise

*Agent profiles and analytical skills for AI assistants working with Varadise-style construction tech context.*

`everything-varadise` is a small, pure-Markdown repository of reusable agent definitions and skills for AI coding assistants such as Claude Code, OpenCode, and similar agent frameworks.

It is centered on Varadise — a Hong Kong construction technology company working across digital twins, AI, BIM, IoT, and smart construction workflows.

> [!NOTE]
> This project has no runtime, package manager, or build step. The files here are meant to be loaded as prompt context, agent profiles, or skill definitions.

## Why this exists

- Capture reusable Varadise-specific context in a clean, portable format
- Provide agent profiles for role-aware interactions
- Provide focused skills for recurring analysis tasks
- Support bilingual skill authoring where needed

## What is included

### Agent profiles

Files in `agents/` describe how an AI agent should understand or simulate a specific person or role.

Current profile:

- `agents/ceo.md` — profile for Varadise CEO Terence Lui, including communication style, strengths, decision-making tendencies, and interaction guidance

### Skills

Files in `skills/` define reusable analysis workflows that can be loaded by an agent framework.

Current skill:

- `skills/varadise-pua/` — workplace PUA analysis skill for identifying and responding to coercive management patterns in Varadise-like environments

Key points:

- Bilingual support: English and Traditional Chinese
- Pattern recognition for overloading, micromanagement, gaslighting, and blame-shifting
- Structured workflow: clarify → make patterns visible → outline options and boundaries
- Multiple output modes for diagnosis, documentation, and response strategy
- Built-in safety and ethics guardrails

> [!TIP]
> Use `skills/varadise-pua/SKILL.md` as the entry point, then route to `en/SKILL.md` or `zh-Hant/SKILL.md` based on the user's language.

## Getting started

1. Pick the profile or skill you want from `agents/` or `skills/`.
2. Load the Markdown file into your agent framework as system context, skill context, or a referenced prompt file.
3. If a skill has locale variants, choose the matching localized `SKILL.md`.

Example usage pattern:

- Load `agents/ceo.md` when you want founder-style communication context
- Load `skills/varadise-pua/SKILL.md` when analyzing workplace manipulation patterns
- Switch to `skills/varadise-pua/zh-Hant/SKILL.md` for Traditional Chinese output

## Project structure

```text
everything-varadise/
├── .gitignore
├── agents/
│   └── ceo.md
└── skills/
    └── varadise-pua/
        ├── SKILL.md
        ├── en/
        │   └── SKILL.md
        └── zh-Hant/
            └── SKILL.md
```

## License

This project is licensed under the [Anti-996 License](https://github.com/kattgu7/Anti-996-License) — see the [LICENSE](LICENSE) file for details.
