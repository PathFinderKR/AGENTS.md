# AGENTS.md

Reusable, project-agnostic guidelines for AI coding agents across research and software projects.

The first four principles—Think Before Coding, Simplicity First, Surgical Changes, and Goal-Driven Execution—are adapted from [multica-ai/andrej-karpathy-skills: CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md). The remaining sections extend that foundation with research-specific repository organization, reproducible experiment and Git workflows, environment/process management, third-party implementations, and documentation. This is an independently maintained adaptation, not an official Andrej Karpathy project or endorsement.

The guidelines emphasize simplicity, focused changes, verification, consistent repository organization, Git workflows, stable environments, third-party code reuse, and documentation.

## Usage

Copy [AGENTS.md](./AGENTS.md) into your project, or install it as a global instruction file if your coding agent supports one. Keep it read-only unless the user explicitly requests a change.

Keep project documentation and agent context separate:

| File | Purpose |
|---|---|
| `AGENTS.md` | Common agent behavior and operational rules |
| `README.md` | Project overview, setup, and usage for developers |
| `MEMORY.md` | Persistent project-specific rules, constraints, and established decisions |

Use `MEMORY.md` for durable project context, not temporary task logs. Keep detailed configurations and experimental records in their authoritative files.
