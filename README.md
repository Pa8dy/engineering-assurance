# Engineering Assurance

An opt-in Claude Code skill for delivering secure, correct and maintainable software. It coordinates Spec Kit, Superpowers, Ponytail, Implicit State Check Code Review and OWASP Security, gives each one a clear role, and scales the effort to the risk of the change.

Vibe code when you want. Invoke Engineering Assurance when quality matters.

![Cohesive AI coding setup](docs/images/workflow-overview.jpg)

**[Read the full setup and usage guide →](docs/GUIDE.md)**

## Prerequisites

You need [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) and Git. For the full workflow, also install these companion skills:

| Skill | Role | Install |
|-------|------|---------|
| [Spec Kit](https://github.com/github/spec-kit) | Requirements, acceptance criteria, plans | `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git`, then `specify init . --integration claude` in each project |
| [Superpowers](https://github.com/obra/superpowers) | Implementation, TDD, orchestration | `/plugin install superpowers@claude-plugins-official` |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Simplicity, anti-over-engineering | `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail` |
| [Implicit State Check Code Review](https://github.com/Pa8dy/implicit-state-check-code-review) | Explicit state, predictable flows | Save `skill.md` as `~/.claude/skills/implicit-state-check-code-review/SKILL.md` ([steps](docs/GUIDE.md#4-implicit-state-check-code-review)) |
| [OWASP Security](https://github.com/agamm/claude-code-owasp) | Secure by design, ASVS reference | `/plugin marketplace add agamm/claude-code-owasp`, then `/plugin install owasp-security@agamm` |

All five are optional. If any are missing, Engineering Assurance reports it and falls back on its own built-in principles. It never installs anything for you.

## Installation

macOS or Linux:

```bash
git clone https://github.com/Pa8dy/engineering-assurance.git ~/.claude/skills/engineering-assurance
```

Windows (PowerShell):

```powershell
git clone https://github.com/Pa8dy/engineering-assurance.git "$env:USERPROFILE\.claude\skills\engineering-assurance"
```

Start a new Claude Code session afterwards.

## Usage

The skill sets `disable-model-invocation: true`, so Claude never loads it automatically. Invoke it yourself, optionally with an assurance level:

```
/engineering-assurance high
```

| Level | Use for |
|-------|---------|
| Lightweight | Small fixes, UI tweaks, low-risk refactors |
| Standard (default) | New features, modules, APIs, production changes |
| High | Auth and permissions, sensitive data, regulated workflows, migrations, concurrency |

See the [guide](docs/GUIDE.md) for worked examples, what each level does, and troubleshooting.

## Licence

See [LICENSE](LICENSE).
