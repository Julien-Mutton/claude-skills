# julien-skills

A Claude Code plugin marketplace with skills for becoming a stronger developer.

## Plugins

### `mentor-mode`
A Socratic mentor mode. When active, Claude **stops solving and starts coaching**: it
surveys possible approaches at a high level, points you at the right docs and patterns in
your own codebase, and gives escalating hints — but **never writes the solution code and
never reveals the full answer**. The goal is to make you a developer who thinks, not one
who pastes AI output.

Activate with `/mentor-mode`. Exit by saying "exit mentor mode".

## Installing this marketplace

In Claude Code:

```
/plugin marketplace add julienmutton/claude-skills
/plugin install mentor-mode@julien-skills
```

Replace `julienmutton/claude-skills` with the GitHub `owner/repo` once you've pushed this
repository. You can also add it from a local path during development:

```
/plugin marketplace add /home/julien-mutton/GitProjects/claude-skills
```

## Adding more skills later

1. Create `plugins/<plugin-name>/.claude-plugin/plugin.json`.
2. Put the skill at `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`.
3. Add an entry to the `plugins` array in `.claude-plugin/marketplace.json` with
   `"source": "./plugins/<plugin-name>"`.
