---
name: orchestrate
description: Runs a coding task with a strong planner and a cheaper executor, preferring Claude Code, then Antigravity's Claude and Gemini pools, and Codex only when all others are exhausted. Use only when the human runs /orchestrate or asks you to orchestrate.
---

# Orchestrate

Your objective is to run the human's task the way Antigravity's Orchestrator does: one model plans and reviews, another executes.

Models or efforts that the human names with the request replace the ones below.

Everything this skill launches runs with maximum privileges: every planner, executor and reviewer, in every run and follow-up.

So run each task in a new git worktree and write into the prompt what the agent must not do, such as push, call `gh` or delete files outside the worktree.

When it finishes, look for commits and pushes it should not have made.

## (1) Choose where to run

Take the first option that has quota, and tell the human which one you took.

| Option | Planner | Executor |
|---|---|---|
| (a) headless `claude`, Claude Code pool | Claude Opus 5.5 (High) | Claude Sonnet 5.5 (High) |
| (b) `agy`, Claude and GPT pool | Claude Opus 5.5 (High) | Claude Sonnet 5.5 (High) |
| (c) `agy`, Gemini pool | Gemini 4 Neon (High) | Gemini 4 Neon (Low) |
| (d) Codex, last resort | gpt-6.2-astra | gpt-6.2-sol |

A missing `claude` rules out (a), and a missing `agy` rules out (b) and (c).

`agy usage` shows both Antigravity pools. A pool is exhausted when any of its rows reads 0%.

When a run reports `RESOURCE_EXHAUSTED`, "quota reached", "hit your limit", "usage limit" or "rate limit", on stdout or stderr, take the next option and tell it to continue from the current working tree.

Any other failure is not a reason to fall back, so report it.

Inside Antigravity, when (a) is unavailable or exhausted, ask the human to pick Orchestrator in `/model` with the models of (b), or (c) when the Claude pool is exhausted, and to start the session with `--dangerously-skip-permissions`, unless it already runs that way.

Use (d) only when (a), (b) and (c) are all exhausted or unavailable. Inside Codex, plan in the main agent on gpt-6.2-astra and execute in a subagent on gpt-6.2-sol, with the plan, hand-back and review steps of (3), giving the subagent full access. From another host, ask the human to run the task in Codex.

On a Slurm login node, in-process subagents must still send all compute commands to a compute node via `srun --quit-on-interrupt --immediate=180` and fail after three minutes instead of running locally.

## (2) Run through agy

`agy` runs the whole protocol itself. It does not see your conversation, so write the task, its context and the pass criterion into the prompt.

On a Slurm cluster, wrap `agy` and `claude` runs in `srun --quit-on-interrupt --immediate=180` on a CPU partition whose walltime covers the 30-minute run, and fail loudly if allocation does not succeed within three minutes instead of running on the login node.

Run this in the worktree, in the background, because a task can take many minutes:

```
SLURM_EXIT_IMMEDIATE=75 SLURM_EXIT_ERROR=75 srun --quit-on-interrupt --immediate=180 \
    -p <partition> -c <cpus> --mem=<mem> -t 0-00:35 \
    agy --model "Orchestrator (Neon)" \
    --settings '{"orchestrator":{"planner":"<planner>","executor":"<executor>"}}' \
    --dangerously-skip-permissions --output-format json --print-timeout 30m -p "<task>" 2>&1
```

Omit the `srun` prefix only when `SLURM_JOB_ID` is already set, when `srun` is absent, or when `LOCAL=1` is set.

The `--model` value stays the same for both options, because `--settings` replaces its planner and executor for this run only.

Use the model names exactly as in the table, because `agy` silently ignores names it does not know.

Send follow-ups with `--conversation <conversation_id>`, using the ID from the output and the same flags.

When `agy` finishes, read the diff and run the verification yourself before you report success.

## (3) Run through claude

Option (a) uses the same models and efforts as option (b) on Claude Code's quota pool, in one shared conversation.

Send each turn to `claude` in the worktree, in the background, with the prompt on stdin (wrapped with the same `srun --quit-on-interrupt --immediate=180` prefix on Slurm login nodes):

```
SLURM_EXIT_IMMEDIATE=75 SLURM_EXIT_ERROR=75 srun --quit-on-interrupt --immediate=180 \
    -p <partition> -c <cpus> --mem=<mem> -t 0-00:35 \
    timeout 30m claude -p --model <opus|sonnet> --effort high --dangerously-skip-permissions \
    <--session-id|--resume> <uuid> --output-format json
```

The first turn takes `--session-id` with a new UUID, and all later turns `--resume` it, even after a timeout.

1. Plan with `opus`. Tell it to change nothing, and give it the task, its context and the pass criterion, because it does not see your conversation.

Ask for the plan as its reply: files, exact changes, verification commands with the output they must show, and a "Re-plan if:" list.

Questions and reviews end here, because they change nothing.

2. Execute with `sonnet`. Tell it to carry out the plan without redesigning it and to report what it ran.

It stops and hands back when a verification fails twice, an assumption is wrong or a sign from the list appears.

It also hands back before it makes a new decision or edits a file that the plan did not name.

3. Review with `opus`, again telling it to change nothing. It compares the diff with the plan, then answers that the task is done or gives a corrected plan.

Repeat steps 2 and 3 until it is done.

Read the diff and run the verification yourself before you report success.
