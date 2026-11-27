# Engineering Assurance: Setup and Usage Guide

Engineering Assurance is an opt-in Claude Code skill. It brings five specialised skills together into a single workflow and gives each one a clear job, so they don't repeat each other's planning, reviews or discovery. You choose how much rigour a task gets, from a quick fix to a full threat-modelled change.

Vibe code when you want. Invoke Engineering Assurance when quality matters.

![Cohesive AI coding setup: always-on standards, planning, execution and verification, with Engineering Assurance as optional orchestration](images/workflow-overview.jpg)

## Contents

1. [How the pieces fit together](#how-the-pieces-fit-together)
2. [Prerequisites](#prerequisites)
3. [Install the companion skills](#install-the-companion-skills)
4. [Install Engineering Assurance](#install-engineering-assurance)
5. [Check everything is loaded](#check-everything-is-loaded)
6. [Using the skill](#using-the-skill)
7. [Choosing an assurance level](#choosing-an-assurance-level)
8. [What you get back](#what-you-get-back)
9. [Troubleshooting](#troubleshooting)

## How the pieces fit together

The setup works in four layers:

1. **Always-on engineering standards.** Ponytail keeps code simple, Implicit State keeps state explicit and flows predictable, and OWASP Security keeps the code secure from the start.
2. **Planning.** Spec Kit holds the requirements, acceptance criteria and plans.
3. **Execution.** Superpowers runs implementation, test-driven development and agent orchestration.
4. **Verification.** Your repository's own quality gates: linting, type checks, tests and security checks.

Engineering Assurance sits alongside these layers. When you invoke it, it works out which skills are installed and assigns each one its responsibility. It then sizes the workflow to the risk of the change.

![What each skill owns: Spec Kit, Superpowers, Ponytail, Implicit State and OWASP Security](images/skill-ownership.jpg)

| Skill | Owns |
|-------|------|
| Spec Kit | Requirements, acceptance criteria, technical plans, traceability |
| Superpowers | Implementation, test-driven development, debugging, orchestration |
| Ponytail | Simplicity, efficiency, challenging over-engineering |
| Implicit State Check Code Review | Explicit state, predictable flows, clear invariants |
| OWASP Security | Security from first principles, trust boundaries, secure defaults |

The goal is less duplicated work, not more process.

## Prerequisites

### Tools

| Tool | Needed for | Get it |
|------|-----------|--------|
| Claude Code | Everything | [Claude Code docs](https://docs.claude.com/en/docs/claude-code/overview) |
| Git | Cloning skills, Spec Kit | [git-scm.com](https://git-scm.com/downloads) |
| Python 3.11+ and uv | Spec Kit's `specify` CLI | [Installing uv](https://github.github.com/spec-kit/install/uv.html) |
| Node.js | `npx` for the OWASP manual install (optional) | [nodejs.org](https://nodejs.org/) |

### Companion skills

Engineering Assurance runs without any of these, but it is designed around them and gets the most out of them when they're installed. If one is missing it tells you so, carries on with its own built-in principles, and never installs anything for you.

| Skill | Source | Type |
|-------|--------|------|
| Spec Kit | [github/spec-kit](https://github.com/github/spec-kit) | CLI that adds commands to each project |
| Superpowers | [obra/superpowers](https://github.com/obra/superpowers) | Claude Code plugin |
| Ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Claude Code plugin |
| Implicit State Check Code Review | [Pa8dy/implicit-state-check-code-review](https://github.com/Pa8dy/implicit-state-check-code-review) | Skill file |
| OWASP Security | [agamm/claude-code-owasp](https://github.com/agamm/claude-code-owasp) | Claude Code plugin or skill folder |

## Install the companion skills

Commands starting with `/` run inside a Claude Code session. All other commands run in your terminal. Run each `/plugin` command on its own and let it finish before you run the next one.

### 1. Spec Kit

Install the `specify` CLI once. Only use the official GitHub source, because packages with similar names on other indexes aren't maintained by the Spec Kit team.

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
specify version
```

To pin a release, add `@vX.Y.Z` to the URL using a tag from the [releases page](https://github.com/github/spec-kit/releases).

Then set Spec Kit up in each project you want to use it in:

```bash
cd your-project
specify init . --integration claude
```

Engineering Assurance won't run `specify init` without your approval. If a project already has Spec Kit artefacts (constitution, specs, plans, tasks), it treats those as the source of truth and updates them. It doesn't create a second, parallel set.

### 2. Superpowers

```
/plugin install superpowers@claude-plugins-official
```

Or install it from the project's own marketplace:

```
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

### 3. Ponytail

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

Start a new session afterwards. Ponytail switches itself on in its default mode, and `/ponytail` shows or changes the current mode.

### 4. Implicit State Check Code Review

This one is a single skill file. Save it as `SKILL.md` in its own folder under your skills directory.

macOS or Linux:

```bash
mkdir -p ~/.claude/skills/implicit-state-check-code-review
curl -fsSL https://raw.githubusercontent.com/Pa8dy/implicit-state-check-code-review/main/skill.md \
  -o ~/.claude/skills/implicit-state-check-code-review/SKILL.md
```

Windows (PowerShell):

```powershell
$dir = "$env:USERPROFILE\.claude\skills\implicit-state-check-code-review"
New-Item -ItemType Directory -Force $dir | Out-Null
Invoke-WebRequest https://raw.githubusercontent.com/Pa8dy/implicit-state-check-code-review/main/skill.md -OutFile "$dir\SKILL.md"
```

On its own, this skill runs a full architecture review and refactor. Engineering Assurance only borrows its principles (explicit state transitions, single sources of truth, clear validation boundaries). It won't run the full refactoring workflow unless you ask for it.

### 5. OWASP Security

As a plugin:

```
/plugin marketplace add agamm/claude-code-owasp
/plugin install owasp-security@agamm
```

Or as a plain skill for one project (run this from the project folder). Copy the whole folder, because the reference files are part of the skill:

```bash
npx degit agamm/claude-code-owasp/.claude/skills/owasp-security .claude/skills/owasp-security
```

## Install Engineering Assurance

macOS or Linux:

```bash
git clone https://github.com/Pa8dy/engineering-assurance.git ~/.claude/skills/engineering-assurance
```

Windows (PowerShell):

```powershell
git clone https://github.com/Pa8dy/engineering-assurance.git "$env:USERPROFILE\.claude\skills\engineering-assurance"
```

Run `git pull` inside that folder to update later.

## Check everything is loaded

1. Start a new Claude Code session so it picks up the new skills and plugins.
2. Run `/plugin` and check that Superpowers, Ponytail and OWASP Security (if you used the plugin) appear as installed.
3. Type `/` and look for `engineering-assurance` in the command list.
4. In a project where you've run `specify init`, check the Spec Kit commands are listed too.

The quickest end-to-end test is to run `/engineering-assurance lightweight` on a small task. Its execution summary lists which companion skills it found and what it has given each of them to do.

## Using the skill

Engineering Assurance never starts on its own. The skill sets `disable-model-invocation: true`, so it only runs when you call it.

```
/engineering-assurance
/engineering-assurance lightweight
/engineering-assurance standard
/engineering-assurance high
```

If you don't give a level, it uses **standard**.

Describe the task in the same message or the next one. For example:

```
/engineering-assurance high
Add role-based access to the supplier register API. Only admins can delete
suppliers, and every change needs an audit entry.
```

```
/engineering-assurance lightweight
The date picker on the risk form shows the wrong month after a page refresh.
```

Before it changes any code, it gives you a short execution summary with:

- The assurance level it's using
- Which companion skills it found and what each one will do
- The planned approach and how it will be verified
- Any agents it plans to bring in, and why
- Any significant risks or open decisions

It goes ahead without asking for routine approval. It stops to ask only when a decision genuinely needs you, or when your environment requires approval.

## Choosing an assurance level

![Keep the workflow proportional: lightweight, standard and high assurance](images/assurance-levels.jpg)

| Level | Use it for | What happens |
|-------|-----------|--------------|
| Lightweight | Small fixes, UI tweaks, low-risk refactors | Reads the relevant code, sets short acceptance criteria, makes the smallest complete change and runs targeted checks. No formal plan documents, and no extra agents unless they're needed. |
| Standard | New features, new modules, APIs, production changes | Requirements and acceptance criteria, a plan in proportion to the change, security requirements, state and invariant modelling, building in testable steps, automated checks, and a review against the requirements. |
| High | Authentication and permissions, sensitive data, regulated workflows, major architecture changes, database migrations, concurrency | Everything in standard, plus traceability, threat modelling, trust boundaries, explicit lifecycle modelling, recorded decisions, negative and adversarial tests, failure and recovery testing, and an independent review where your setup supports it. |

If the level you ask for looks too low for the risk, the skill says so and recommends more verification. It won't quietly escalate into an expensive multi-agent run.

High assurance means more rigorous engineering. It doesn't mean regulatory compliance or formal software validation.

### Token efficiency rules

- Keep one authoritative plan.
- Avoid duplicate reviews.
- Use multi-agent only when it helps.
- Prefer deterministic checks (linters, type checkers, tests) wherever possible.

## What you get back

At the end of a run you get a completion report covering:

- **Implementation:** the requirements delivered, key decisions and the components changed
- **Preventative engineering:** security controls, state integrity measures and complexity it deliberately avoided
- **Verification:** the checks it ran, their results, and anything left unverified
- **Efficiency:** the skills and agents it actually used and the duplicate work it avoided, plus token use if your environment reports it
- **Outstanding items:** known limitations, existing technical debt and unresolved risks

If any part of the definition of done can't be verified, the work is reported as partially verified or incomplete. It is never reported as finished on assumption.

When principles conflict, the skill uses this order of priority:

1. Security, privacy and data integrity
2. Functional correctness and business invariants
3. Agreed requirements and acceptance criteria
4. Regulatory and architectural constraints
5. Maintainability and user experience
6. Simplicity
7. Development speed and token efficiency

## Troubleshooting

**`/engineering-assurance` doesn't appear.** Check that the file is called exactly `SKILL.md` (uppercase) and that its first line is `---`. Some editors escape markdown when saving (`\---`, `\#`), which stops Claude Code from reading the frontmatter. Start a new session after fixing it.

**A companion skill is reported as missing.** Run `/plugin` to check it's installed, then start a new session. For Spec Kit, make sure you've run `specify init` in the current project.

**Spec Kit isn't being used.** Engineering Assurance won't set Spec Kit up on its own. Run `specify init . --integration claude` yourself, or say yes when it asks.

**It's doing too much for a small change.** Ask for `lightweight` explicitly. The default is `standard`.

**It's suggesting large refactors.** It shouldn't. It reports existing technical debt separately and stays within the agreed scope. If it does drift, tell it the scope again.
