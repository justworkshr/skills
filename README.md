# Justworks Skills

A collection of [Agent Skills](https://agentskills.io/) for Justworks workflows.

## Installation

Use the Justworks plugin in Codex or Claude Code, or install individual skills
in other clients that support Agent Skills.

### Codex

Run these commands in a terminal, then start a new Codex session.

```sh
codex plugin marketplace add justworkshr/skills
codex plugin add justworks@justworks
```

### Claude Code

Run these commands in a terminal, then start a new Claude Code session.

```sh
claude plugin marketplace add justworkshr/skills
claude plugin install justworks@justworks
```

### Manual installation

Clone this repo or download the skill folder you want from [`skills/`](skills/).
Keep `SKILL.md` and any supporting files together, then follow your client's
instructions for installing a custom skill.

## Skills

Each skill lives in its own folder under `skills/`.

| Skill | Useful for |
| --- | --- |
| [`hello`](skills/hello/SKILL.md) | Checking that your client discovers a skill after installing the Justworks plugin. |

## Tests

Run the commands for your client from the repo root. Each test uses a temporary
profile.

For Codex, check that the install command adds the `justworks` plugin from the
`justworks` marketplace.

```bash
(
  CODEX_HOME="$(mktemp -d)" && export CODEX_HOME &&
    codex plugin marketplace add "$PWD" &&
    codex plugin add justworks@justworks
)
```

For Claude Code, check that `hello` appears under **Skills**.

```bash
(
  CLAUDE_CONFIG_DIR="$(mktemp -d)" && export CLAUDE_CONFIG_DIR &&
    claude plugin marketplace add "$PWD" &&
    claude plugin install justworks@justworks &&
    claude plugin details justworks@justworks
)
```
