# Justworks Skills

A collection of [Agent Skills](https://agentskills.io/) for Justworks workflows.

## Installation

Use the Justworks plugin in Claude Code or install individual skills in other
clients that support Agent Skills.

### Claude Code

Add the Justworks marketplace and install the plugin from inside Claude Code.

```text
/plugin marketplace add justworkshr/skills
/plugin install justworks@justworks
```

### Manual installation

Clone this repo or download the skill folder you want from [`skills/`](skills/).
Keep `SKILL.md` and any supporting files together, then follow your client's
instructions for installing a custom skill.

## Skills

Each skill lives in its own folder under `skills/`.

| Skill | Useful for |
| --- | --- |
| [`hello`](skills/hello/SKILL.md) | Checking that Claude Code discovers a skill after installing the Justworks plugin. |

## Tests

From the repo root, run the following in a terminal. This uses a temporary
Claude Code profile. Check that `hello` appears under **Skills**.

```bash
(
  CLAUDE_CONFIG_DIR="$(mktemp -d)" && export CLAUDE_CONFIG_DIR &&
    claude plugin marketplace add "$PWD" &&
    claude plugin install justworks@justworks &&
    claude plugin details justworks@justworks
)
```
