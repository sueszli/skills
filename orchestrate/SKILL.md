---
name: orchestrate
description: Runs coding work in two phases, where a strong model plans and reviews and a cheaper model executes. Use when a task needs design or debugging decisions, when you carry out a plan from a stronger model, or when you set up Claude Code, Codex or Antigravity.
---

# Orchestrate

Your objective is to have the strong model make every decision and the cheaper model do every step that is already decided.

The protocol follows the Orchestrator model in Antigravity. The planner and the executor take turns until the task is done.

Questions, reviews and explanations change nothing, so the planner answers them itself.

## (1) Planning

Investigate without editing: read, search and run commands that only observe.

Make every decision, including how to read ambiguities, the design, the order of work and how the result is verified.

Write the plan for a competent but weaker engineer who cannot ask questions.

Name the files, functions and exact changes, the verification commands with the output they must show, and the pitfalls you noticed.

End the plan with a "Re-plan if:" list of the signs, specific to this task, that the plan is wrong.

A small follow-up that is already settled gets a plan of one or two sentences and no investigation.

## (2) Execution

Carry out the plan in order, verify as it says, and report what you ran and what it showed.

Fix small deviations yourself, such as a moved path or a missing import.

Hand back to the planner instead of guessing when any of these holds:

- A verification has failed twice.
- Something the plan assumed is missing or behaves differently.
- You would have to choose an approach, or edit files that the plan did not name.
- A sign from the "Re-plan if:" list has appeared.

## (3) Review

The planner compares the work and the diff with the plan, then either finishes, sends the remaining steps or corrects the plan.

Review after every hand-back and before you tell the human that the task is done.

## (4) Harnesses

The pairs below were chosen in December 2026. When a newer generation ships, keep the roles and update the names.

Change these settings only when the human asks for the setup, and keep all their other settings.

### (4.1) Claude Code: Opus 5.5 plans, Sonnet 5.5 executes

In `~/.claude/settings.json`, set `"model": "opusplan"` and, under `permissions`, `"defaultMode": "plan"`.

Plan mode runs on Opus and all other modes run on Sonnet. Both see the same conversation, so nothing is lost between phases.

The human approves each plan. Call `EnterPlanMode` to hand back, to review and to answer design questions.

Nobody can approve a plan in a headless `claude -p` run, so scripts that edit must pass `--permission-mode`.

### (4.2) Antigravity: Neon plans, Hydrogen executes

Ask the human to pick Orchestrator in `/model`, with Neon as planner and Hydrogen as executor, both at high effort.

Antigravity then runs this protocol itself, so add nothing on top of it.

### (4.3) Codex: Astra plans, Sol executes

Codex cannot switch models between phases, so the planner is the main agent and the executor is a subagent.

In `~/.codex/config.toml`:

```
model = "gpt-6.2-astra"
model_reasoning_effort = "high"

[agents]
default_subagent_model = "gpt-6.2-sol"
default_subagent_reasoning_effort = "high"
```

Do not assume the subagent sees your conversation. Put the whole plan and the hand-back rules in its prompt.

Codex delegates only when asked, so add "Use the orchestrate skill for every code change." to `~/.codex/AGENTS.md`.
