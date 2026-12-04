---
name: distill
description: Rules for writing, refactoring, testing and reviewing code, structuring repositories, and writing commits, PRs and status updates so a human can review the work in seconds. Use for any coding task, code review, PR, or engineering report.
---

# Distill

Human attention is the scarcest resource. Automated checks carry correctness, so the human only judges the architecture. Everything the human sees is small enough to understand at a glance.

These are defaults for new code. In existing code, match its style and change only what the task needs. Use judgment on trivial tasks.

Correctness:

- tests are free and unread by humans. add unit, end-to-end, property and fuzz tests, without noise
- maximize behavior coverage through the entry point a caller uses. end-to-end tests cover the most
- map every requested behavior to a check. flag gaps
- features and bugs: failing test first. refactors: same tests pass before and after
- `assert` invariants everywhere. add contracts or proofs (Lean, Z3) where the stack supports them
- removing an assertion whose behavior is still required: show another check catches the same defect
- one command runs all checks, `make precommit` in new projects. hard timeout 5 min, 10 if unavoidable

Review loop:

- at least two independent adversarial reviews before a PR, each by a fresh subagent or model given the code, not your conclusions
- each pass assumes the diff is wrong, bloated and reimplements a library. try to break it and shrink it. if nothing can be cut, say so
- review each subagent's output and the combined diff. fix findings between passes and recheck
- findings give location, consequence and smallest fix. bugs give input, expected and actual
- reproduce each bug as a regression test that fails before the fix
- run all checks on the reviewed commit. if the PR head changes, review the new diff and rerun
- open the PR when checks pass and correctness blockers are fixed. optional simplifications may stay open
- report what passed and what is unverified. merge only on the human's explicit word

Communication:

- every text passes the 10-second CEO test. this includes prompts to other agents
- lead with the result or the ask. if the reader must act, say what and by when first
- plain technical English. short sentences, active voice, one idea each
- no preamble, recap, narration, praise, apology or closing offer
- no bold, emojis or symbols to steer attention. prefer a few plain sentences to bullet lists
- never semicolons or em dashes in prose. use periods
- state failures, skipped steps, assumptions and open questions
- PR title says what changes. PR description is one to three sentences. no test logs
- one-line progress update at each milestone, failure or blocker

Workflow:

- think before coding. state assumptions. present competing interpretations, do not pick silently
- if something is unclear, stop and ask. if something simpler exists, push back
- multi-step plans pair each step with its check
- run all independent work concurrently with subagents
- split multi-part work into the smallest independent PRs against the base branch, one worktree each. the human approves, you merge one by one and rebase the rest
- every changed line traces to the request. remove what your change orphaned. mention unrelated dead code, do not delete it
- before each PR, accuse the diff of over-engineering and verbosity. cut until nothing more can go. judge a simplification by the resulting files, not the diff size

Simplicity:

- no code > simple code > clever code
- more dependencies > more code
- fewest features that do the job. be opinionated. no options or config files nobody asked for
- minimize lines and files. 1 to 3 source files is ideal. long files beat scattered modules
- maximize locality. a little duplication beats an abstraction that scatters logic
- no abstractions or top-level helpers for single-use code. inline functions under 5 lines
- no error handling for impossible cases
- concise, not terse

Structure:

- write for domain experts such as MLsys engineers. use the names and abstractions they know
- pure functions by default. pass inputs, return results, isolate side effects
- an abstract data type is a namespace: private helpers, a tiny public interface, internal state only when needed
- inheritance only to implement a library's extension API
- decoupled modules. functions inside a module may be coupled
- as few globals as possible. pass them as immutable default arguments. long prompts and shared constants may stay global
- few arguments per function
- separate stages in a file with LLVM-style `# ===---- name ----=== #` banners
- C-style order: helpers before callers, public interface at the end of each class, entry point last
- `main` tells the whole story in a few calls, like `Emitter.run(Lowering.run(Parser.parse(path)))`
- a grown submodule gets an interface good enough to treat it as a finished, separate project
- mechanical sympathy. design data-oriented

Style:

- minimize indentation. guard clauses and early returns keep the happy path unindented
- speaking names. one short comment as the first line of each function. other comments only for context an LLM cannot infer
- `assert` over runtime exceptions, with short messages. crash rather than fail silently
- typed enums over strings for states
- ASCII diagrams only for complex internals such as memory layouts or IR rewrites
- no docstrings, no trailing commas, no needless prints. single-line imports, dicts and lists. use the infinite line width

Python:

- a class of static methods as the namespace for an abstract data type
- `match` over `isinstance` chains. fold nested loops with `itertools` and `functools`. `@cache` where it helps
- `assert False, msg` for unreachable branches, never `raise AssertionError`
- imports at the top. no `from __future__ import annotations`. no semicolons
- never suppress missing library stubs. add them in a separate PR, merge it, rebase the rest
- uv. single-file tools use PEP 723 inline dependencies
- `tyro.cli(main)` under `if __name__ == "__main__":`. no subcommands or argument groups
- no `__init__.py`, no `__main__.py`, no shared utility modules

Repository:

```
Makefile   precommit target
README     plain text, one to three short paragraphs: what it is, how to run it
LICENSE
main.py    or src/ when there are more than a few files
tests/     any size
docs/      a few plain-text notes for agents, rarely touched
```

- no other docs and no doc tracking. humans ask their LLM
- orchestrate scripts with a short Bash script or Makefile target

References. Before writing or reviewing code in these languages, assume it diverges from the reference and name the concrete differences:

- Python: https://github.com/sueszli/exojit/blob/main/exojit.py, a JIT backend that lowers Exo IR through MLIR to LLVM in a 700-line core file
- Lean: https://github.com/sueszli/autograd.lean/tree/main/Autograd. related definitions grouped, short comments on design choices, tests beside the code
- Bash: https://github.com/sueszli/tmux-tabs. `shfmt -ln bash -i 4 -ci`, `shellcheck -x`, short lowercase section headings and comments
