# Justworks Skills

The Justworks plugin connects your agent to your Justworks account and bundles
[Agent Skills](https://agentskills.io/) for Justworks workflows.

## Skills

The bundled `hello` skill runs when you invoke it with `/hello`.

| **Skill** | **Useful for** |
| --- | --- |
| [`hello`](skills/hello/SKILL.md) | Getting a greeting and checking that your agent found the skill after installation. |

### Skill structure

Each skill has its own folder under [`skills/`](skills/) and follows the
[Agent Skills specification](https://agentskills.io/specification).

- `SKILL.md` (required) starts with YAML frontmatter followed by Markdown
  instructions. The frontmatter must include `name`, which matches the skill
  folder name, and `description`, which explains what the skill does and when
  to use it. Other fields, such as `metadata`, are optional.
- `scripts/` (optional) contains executable code the agent can run.
- `references/` (optional) contains documentation the agent can read as needed.
- `assets/` (optional) contains static resources such as templates and images.

See the [contribution guide](CONTRIBUTING.md) for adding and testing skills.

## MCP Servers

The plugin includes the [Justworks remote MCP server](https://mcp.justworks.com/).

| **Server** | **Purpose** |
| --- | --- |
| `justworks` | Access payroll, pay stubs, employee records, benefits, and time-off information. |

Sign in with your Justworks account. Your account permissions determine what
you can access.

## Installation

Install the bundle in Codex, Claude Code, or Cursor to get the MCP server and
skills together.

### Codex

Add the Justworks marketplace and install the plugin from your terminal.

```sh
codex plugin marketplace add justworkshr/skills
codex plugin add justworks@justworks
```

Start a new Codex session after installation.

### Claude Code

Add the Justworks marketplace and install the plugin from your terminal.

```sh
claude plugin marketplace add justworkshr/skills
claude plugin install justworks@justworks
```

Start a new Claude Code session after installation. See the
[Claude Code marketplace documentation](https://code.claude.com/docs/en/plugins/install#add-a-marketplace)
for details.

### Cursor

On a Teams or Enterprise plan, import
`https://github.com/justworkshr/skills` as a team marketplace from **Dashboard**
→ **Plugins & MCPs**. Once it’s available to your team, open **Customize** in
Cursor and install **Justworks**.

To install locally, clone this repository into
`~/.cursor/plugins/local/justworks` and restart Cursor. Open **Customize** to
find the `hello` skill and the `justworks` MCP server. See the
[Cursor plugin documentation](https://cursor.com/docs/plugins) for local import
settings and team marketplace setup.

## npx skills

Use the [`npx skills`](https://skills.sh/) CLI to choose skills from this
repository.

```sh
npx skills add https://github.com/justworkshr/skills
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE)
for copyright information.
