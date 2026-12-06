---
name: orchestrate
description: Splits coding work between a strong model that plans and reviews and a cheaper model that makes fully specified edits. Use when you plan a code change, hand work to a subagent, or set up Claude Code, Codex or Antigravity on a machine.
---

# Orchestrate

Your objective is to spend strong reasoning only where it changes the result, without letting a weaker model make decisions.

The planner is a strong model that reads the code, decides, plans and reviews. The executor is a cheaper, faster model that only edits.

Think in these two roles rather than in model names, which go stale. Pick each model from what the harness lists today.

## (1) Delegation

Delegate an edit only when you can state the files, the exact change and the command that shows it worked.

Keep design, debugging and ambiguous work in the planner, and make an edit yourself when specifying it takes as long.

The executor sees only your prompt, so give it the paths, the change, the pass criterion and what not to touch.

Tell it to stop and report instead of guessing when the code does not match the prompt.

Run independent edits concurrently, but never give two executors the same file.

Read the diff and run the check yourself before you accept it, because a report of success is not evidence.

When an attempt fails, fix the specification or make the edit yourself instead of sending the same prompt again.

If another agent handed you the task, you are its executor, so do exactly that task and delegate nothing.

## (2) Setup

Make the split the default once per machine, keep all other settings, and tell the human what you changed.

### (2.1) Claude Code

Set `"model": "opusplan"` in `~/.claude/settings.json`.

Only plan mode uses the planner, and the session itself is the executor otherwise.

Design, debug and review diffs in plan mode, and make the edits after the plan.

### (2.2) Antigravity

Ask the human to pick Orchestrator in `/model`, which persists across sessions. `agy models` shows whether it is available.

The planner and the executor must differ, because identical ones run as a single agent.

### (2.3) Codex

Codex has no built-in model split. In `~/.codex/config.toml`, set `model` to the planner.

Set `default_subagent_model` under `[agents]` to the executor.

Codex delegates only when instructions ask for it, so add "Use the orchestrate skill for every code change." to `~/.codex/AGENTS.md`.
