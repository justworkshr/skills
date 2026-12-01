# Contributing

Use this guide to add or update a skill and verify it in an agent before opening
a pull request.

## Add or update a skill

Put each skill in its own folder under [`skills/`](skills/). See the
[skill structure](README.md#skill-structure) for the required `SKILL.md` format
and optional directories.

- Describe what the skill does and when to use it in `description`.
- Keep the main instructions in `SKILL.md`. Put detailed reference material in
  `references/` and link to it from the instructions that use it.
- Add or update the skill’s entry in the [README skill list](README.md#skills).

## Test locally

Load the skill from your local checkout so you can test your edits. For example,
copy the skill folder into `.agents/skills/` in a test project, then start a new
Codex session from that project.

- Try a representative prompt and check that the agent follows the skill’s
  instructions. For a manually invoked skill, run it explicitly.
- For a skill the agent can select automatically, try an unrelated prompt and
  check that the agent leaves the skill inactive.
- If the skill uses scripts, references, or assets, exercise an example that
  uses them.

## Open a pull request

Describe the workflow the skill supports. Include the client you tested, the
prompts or commands you used, and what happened. List any behavior you could
not verify.
