---
name: orchestrate
description: Runs a coding task with a strong planner and a cheaper executor, through Antigravity's Orchestrator while its quota lasts. Use only when the human runs /orchestrate or asks you to orchestrate.
---

# Orchestrate

Your objective is to run the human's task the way Antigravity's Orchestrator does: one model plans and reviews, another executes.

Models or efforts that the human names with the request replace the ones below.

## (1) Choose where to run

In Claude Code, take the first option that has quota, and tell the human which one you took.

| Option | Planner | Executor |
|---|---|---|
| (a) `agy`, Gemini pool | Gemini 4 Neon (High) | Gemini 4 Neon (Low) |
| (b) `agy`, Claude and GPT pool | Claude Opus 5.5 (High) | Claude Sonnet 5.5 (High) |
| (c) subagents of this session | Claude Opus 5.5 (High) | Claude Sonnet 5.5 (High) |

`agy usage` shows both pools. A pool is exhausted when any of its rows reads 0%, and a missing `agy` rules out (a) and (b).

When a run reports `RESOURCE_EXHAUSTED` or "quota reached", on stdout or stderr, take the next option and tell it to continue from the current working tree.

Any other failure is not a reason to fall back, so report it.

Inside Antigravity, ask the human to pick Orchestrator in `/model` with the models of (a), unless the session already uses it.

Inside Codex, plan in the main agent on gpt-6.2-astra and execute in a subagent on gpt-6.2-sol, following the protocol in (3).

## (2) Run through agy

`agy` runs the whole protocol itself. It does not see your conversation, so write the task, its context and the pass criterion into the prompt.

Run this in the repository, in the background, because a task can take many minutes:

```
agy --model "Orchestrator (Neon)" \
    --settings '{"orchestrator":{"planner":"<planner>","executor":"<executor>"},"permissions":{"allow":["command(ls)","command(cat)","command(grep)","command(git status)","command(git diff)","command(git log)","command(make test)"]}}' \
    --mode accept-edits --output-format json --print-timeout 30m -p "<task>" 2>&1
```

The `--model` value stays the same for both options, because `--settings` replaces its planner and executor for this run only.

Use the model names exactly as in the table, because `agy` silently ignores names it does not know.

Headless runs refuse every command that `permissions.allow` does not list, so list what the task needs to investigate and verify.

One refused command ends the run, even with status `SUCCESS`. When `denied_actions` is not empty, ask in a follow-up which command was refused, allow it if safe and continue.

Rules match by prefix, so name exact targets such as `make test`. Allow only commands that are safe to run unattended, and never pass `--dangerously-skip-permissions` unless the human asks.

Send follow-ups with `--conversation <conversation_id>`, using the ID from the output and the same flags.

When `agy` finishes, read the diff and run the verification yourself before you report success.

## (3) Run with subagents

Option (c) is option (b) without `agy`, so use the same models, efforts and protocol, and report the result the same way.

Start the planner with the Agent tool, `subagent_type: "Plan"` so that it cannot use editing tools, `model: "opus"` and `effort: "high"`.

Start the executor with `model: "sonnet"` and `effort: "high"`.

Neither sees your conversation, so give both the task, its context and the pass criterion, and give the executor the full plan.

The planner puts every finding the executor needs into the plan. You only pass messages between them.

The planner never edits. It answers questions and reviews itself, and anything that changes something goes to the executor as a plan.

The plan names the files, the exact changes, the verification commands with the output they must show, and a "Re-plan if:" list.

A small, settled follow-up gets a plan of one or two sentences and no investigation.

The executor carries out the plan without redesigning it, fixes small deviations and reports what it ran and what it showed.

It hands back when a verification fails twice, an assumption is wrong or a sign from the list appears.

It also hands back before it makes a new decision or edits a file that the plan did not name.

In a long plan it also hands back a status after each major step: what is done, what is verified and what remains.

When the human writes during execution, stop the executor and send its status and the message to the planner.

Send its report to the same planner, which compares the diff with the plan and then finishes or sends a corrected plan.

Continue both agents with SendMessage instead of starting new ones, so that they keep their context.
