# Herdr Control Skill

This skill lets an AI agent control terminal panes and AI agent sessions managed by the `herdr` terminal workspace manager from the command line.

## What it does

- Lists agents and identifies them by pane, name, workspace, and state.
- Sends focused prompts to a selected agent and confirms acceptance.
- Reads agent output and waits for state changes.
- Spawns background runner tabs (`test-runner`) to execute test suites and builds asynchronously without blocking or focus disruption.

## Requirements

- The skill is available to your agent environment.
- `herdr` is installed and available on your `PATH`.
- A Herdr workspace contains one or more AI-agent or terminal panes.

## Quick start

List the agents available in your current Herdr workspace:

```bash
herdr agent list
```

Spawn an isolated background test runner:

```bash
herdr tab create --workspace wD --no-focus --label test-runner
herdr pane run wD:pB "bun test"
herdr pane read wD:pB
herdr tab close wD:t7
```

See [SKILL.md](SKILL.md) for full command workflows, non-blocking execution patterns, and safety guidelines.
