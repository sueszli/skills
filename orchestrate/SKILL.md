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
| (c) headless `claude`, Claude Code pool | Claude Opus 5.5 (High) | Claude Sonnet 5.5 (High) |

`agy usage` shows both pools. A pool is exhausted when any of its rows reads 0%, and a missing `agy` rules out (a) and (b).

When a run reports `RESOURCE_EXHAUSTED` or "quota reached", on stdout or stderr, take the next option and tell it to continue from the current working tree.

Any other failure is not a reason to fall back, so report it.

Inside Antigravity, ask the human to pick Orchestrator in `/model` with the models of (a), unless the session already uses it.

Inside Codex, plan in the main agent on gpt-6.2-astra and execute in a subagent on gpt-6.2-sol, with the plan, hand-back and review steps of (3).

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

## (3) Run through claude

Option (c) is option (b) on a different quota pool: the same models, efforts, one shared conversation, read-only planning and permissions.

Send each turn to `claude` in the repository, in the background, with the prompt on stdin:

```
timeout 30m claude -p --model <opus|sonnet> --effort high --permission-mode <plan|acceptEdits> \
    <--session-id|--resume> <uuid> --output-format json \
    --allowedTools "Bash(ls:*)" "Bash(cat:*)" "Bash(grep:*)" "Bash(git status:*)" "Bash(git diff:*)" "Bash(git log:*)" "Bash(make test:*)"
```

The first turn takes `--session-id` with a new UUID, and all later turns `--resume` it, even after a timeout.

1. Plan with `opus` in `plan` mode. Give it the task, its context and the pass criterion, because it does not see your conversation.

Ask for the plan as its reply: files, exact changes, verification commands with the output they must show, and a "Re-plan if:" list.

Questions and reviews end here, because they change nothing.

2. Execute with `sonnet` in `acceptEdits` mode. Tell it to carry out the plan without redesigning it and to report what it ran.

It stops and hands back when a verification fails twice, an assumption is wrong or a sign from the list appears.

It also hands back before it makes a new decision or edits a file that the plan did not name.

3. Review with `opus` in `plan` mode. It compares the diff with the plan, then answers that the task is done or gives a corrected plan.

Repeat steps 2 and 3 until it is done. Check `permission_denials`, and allow a refused command only if it is safe to run unattended.

Read the diff and run the verification yourself before you report success.
