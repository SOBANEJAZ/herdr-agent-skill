# Herdr Control Skill

This Codex skill lets an agent control AI-agent panes managed by the `herdr` terminal workspace manager from the command line. It can find the right agent, send it a self-contained task, inspect its status or output, and wait for it to finish.

## What it does

- Lists agents and identifies them by pane, name, workspace, and state.
- Sends focused prompts to a selected agent and confirms that it accepted them.
- Reads an agent's output and waits for state changes.

## Requirements

- The skill is already available to your Codex agent.
- `herdr` is installed and available on your `PATH`.
- A Herdr workspace contains one or more AI-agent panes.

## Quick start

List the agents available in your current Herdr workspace:

```bash
herdr agent list
```

Ask your Codex agent to identify the appropriate pane, send a complete prompt, and report the result. See [SKILL.md](SKILL.md) for the command workflow and prompt-safety guidance.
