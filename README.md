# Engineering Assurance

An opt-in Claude Code skill for secure, correct and maintainable software delivery. It coordinates Spec Kit, Superpowers, Ponytail, implicit state engineering and OWASP security principles, and scales the effort to the risk of the change.

## Assurance levels

| Level | Use for |
|-------|---------|
| Lightweight | Small defects, minor UI changes, localised refactoring |
| Standard (default) | New features, modules, APIs, production changes |
| High | Auth, sensitive data, regulated workflows, migrations, concurrency |

## Installation

Copy the skill into your Claude Code skills folder:

```bash
git clone https://github.com/Pa8dy/engineering-assurance.git ~/.claude/skills/engineering-assurance
```

On Windows (PowerShell):

```powershell
git clone https://github.com/Pa8dy/engineering-assurance.git "$env:USERPROFILE\.claude\skills\engineering-assurance"
```

## Usage

The skill sets `disable-model-invocation: true`, so Claude never loads it automatically. Invoke it explicitly, optionally with a level:

```
/engineering-assurance high
```

## Optional companion skills

The skill works on its own but makes use of these if they are installed: Spec Kit, Superpowers, Ponytail, Implicit State Check Code Review and OWASP Security. It reports any that are missing and never installs them itself.

## Licence

See [LICENSE](LICENSE).
