---
name: distill
description: Guidelines for writing, testing and reviewing code, structuring repositories, and writing commits, pull requests and status updates so that a human can review the work quickly. Use for any coding task, code review, pull request or engineering report.
---

# Distill

Coding agents now produce code and text far faster and more cheaply than any human can read them.

Human attention, not the effort of writing, is therefore the scarce resource of a software project.

Most engineering practice still optimizes for writing, although a line read by a human costs 100 to 1,000 times more than generating it.

This skill treats every line a human reads as the most expensive artifact of a project, and everything no human reads as nearly free.

Code, pull requests, messages and documentation therefore stay minimal, while tests, assertions, proofs and agent reviews are lavish.

The human then judges only the architecture and the decisions, at a glance, and can steer many projects at once.

These rules cover everything a human may read, but not your internal reasoning, which no one sees.

They are defaults for new code. In an existing project, follow its conventions and change only what the task needs.

Use judgment on trivial tasks.

## What no human reads: be lavish

Validation means tests and assertions that exercise the code. Verification means formal proofs and formally verified software.

### Validation and verification

Tests, assertions, contracts and proofs are never reviewed, so they cost almost nothing and you should write many of them.

Aim for full coverage with unit tests, end-to-end tests, property-based tests and fuzzers. End-to-end tests cover the most behavior per test.

Map every requested behavior to a test that could expose a plausible failure, and report any behavior that remains unvalidated.

For a feature or a bug fix, write a failing test first. For a refactor, the same tests pass before and after the change.

Assert invariants throughout the code. Add contracts, refinement types or formal verification in Lean or Z3 where possible.

Before you remove an assertion that still matters, break its behavior and show that another test fails.

The only real cost is waiting time. `make precommit` runs all validation and verification, and both the git hook and CI call it.

Its timeout is five minutes, or ten when that is truly unavoidable. When it runs too long, make it faster instead of raising the limit.

### Agent reviews

Before you open a pull request, run at least two independent adversarial reviews by fresh subagents or other models.

Give each reviewer the request, the diff and the relevant code, but not your own conclusions.

Each reviewer assumes the change is wrong, overengineered and a reimplementation of some library, and tries to break it and to shrink it.

Review each subagent's contribution as well as the combined diff. Fix the findings between passes and stop when a pass finds no new bug.

A finding names the location, the consequence and the smallest fix. A bug report adds the input, the expected and the actual result.

Reproduce every bug as a regression test that fails before the fix and passes after it.

Open the pull request only when `make precommit` passes on the reviewed commit and no known bug remains. Simplifications can wait.

If the branch changes after the review, review the new diff and rerun `make precommit`. Merge only when the human says so.

## What humans read: keep it minimal

### Communication

Concise writing comes from knowing what to say and when to say it, not from cutting sentences short.

Write coherent, clear standard English. Each paragraph is one or two tight sentences that fill a single line without wrapping.

Apply the executive test: a busy executive who reads the message for ten seconds knows the outcome and whether they must act.

Lead with the result, the decision or the question. If the reader must act, say what to do, and by when if there is a deadline.

Say only what changes what the reader knows or does, but always state failures, skipped steps, risks, assumptions and open questions.

Leave out preamble, restatements of the request, narration of your process, praise, apologies and closing offers.

Use bullet points only for real lists such as options, steps or findings. Never use bold, emojis, semicolons, em dashes or decorations.

The same rules apply to prompts for other agents, because every unneeded token in their context lowers their performance.

Speak when the reader's knowledge or required action changes: at a milestone, on a failure, when you are blocked or need a decision.

During long or parallel work, send a one-line update per milestone so the human knows you are not stuck, but do not narrate routine steps.

Ask your questions before you start, not after a mistake. When you finish, report what passed and what remains unvalidated.

Commit messages and pull request titles say what changes. A pull request description gives the reason and what to look at.

### Design

No code is better than simple code, and simple code is better than clever code.

Prefer a library to your own code, because every line a library owns is a line nobody here has to review.

Build the fewest features that do the job. Be opinionated, and add no options, configuration or flexibility that nobody asked for.

Do not handle errors that cannot occur. Aim for concise code, not terse code.

Minimize lines and files. One to three source files is ideal, and one long file beats related logic scattered across modules.

Favor locality. A little duplication beats an abstraction that spreads one idea across the codebase.

Do not abstract single-use code, and inline helpers under about five lines that are used once. Functions are neither sprawling nor trivial.

Write for domain experts such as MLsys engineers, and use the names and abstractions they already know.

Prefer pure functions that take inputs and return results, and push side effects to the edges of the program.

Group operations that need a namespace or state into an abstract data type with private helpers and a tiny public interface.

Use inheritance only to implement a library's extension interface. Keep namespaces decoupled, while functions inside one may be coupled.

Use local variables by default. Instead of globals, pass values as parameters with immutable defaults, which also eases testing.

Only long prompts and constants shared by several functions stay global. Keep argument lists short.

Where performance matters, design with mechanical sympathy and lay out data for the way it is accessed.

Order each file as C does: helpers before their callers, the public interface at the end of each class, and the entry point last.

Separate the stages of a file with LLVM-style banners:

```
# ===----------------------------------------------------------------------=== #
# parsing
# ===----------------------------------------------------------------------=== #
```

The `main` function tells the whole story in a few calls, each stage handing its output to the next, such as parse, lower and emit.

When a submodule grows, give it an interface good enough to treat it as a finished, separate project.

### Style

Keep indentation shallow with guard clauses and early returns, so that the main path is not nested.

Choose names that explain themselves. Start each non-trivial function with one short comment that says what it does.

Add other comments only for context a reader cannot infer from the code. Draw ASCII diagrams only for complex internals.

Crash early on broken invariants instead of failing silently, and prefer short assertions over hand-written exception handling.

Use typed enums instead of strings for states. Write no docstrings or needless prints, and do not wrap lines at an arbitrary column.

In Python:

- Give an abstract data type a class with static methods as its namespace, and use instance state only when it needs some.
- Dispatch with `match` instead of `isinstance` chains, fold deep loops with `itertools` and `functools`, and use `@cache` where it helps.
- Mark unreachable branches with `assert False, msg` and never raise `AssertionError` directly.
- Import at the top of the file unless an optional dependency must load lazily. Avoid `from __future__ import annotations`.
- Keep imports, dicts and lists on single lines without trailing commas, and never use semicolons.
- Never suppress missing library stubs. Add them in a separate pull request and rebase the others once the human merges it.
- Manage dependencies with uv, and use PEP 723 inline dependencies for single-file tools.
- Parse command lines with `tyro.cli(main)` under `if __name__ == "__main__":`, without subcommands or argument groups.
- Create no `__init__.py`, `__main__.py` or shared utility modules unless packaging requires them.

### Repository

The human should see at a glance which few files matter. Everything else exists for agents.

```
Makefile   the precommit target, which serves as CI
README     plain text, one to three short paragraphs on what the project is and how to run it
LICENSE
main.py    or src/ when there are more than a few source files
tests/     any size, since humans do not read it
docs/      a few plain-text notes for agents on infrastructure and cross-project knowledge
```

Prefer plain text to Markdown. Write no other documentation and do not keep it in sync, because people ask their LLM instead.

Orchestrate several scripts with a short Bash script or a Makefile target.

## Workflow

Think before you code. State your assumptions, present competing interpretations instead of picking one, and ask when something is unclear.

Say so when a simpler approach exists. Pair each step of a multi-step task with the test that validates it.

Run all independent work concurrently with subagents.

Split larger work into the smallest independent pull requests against the base branch, each in its own git worktree.

When the human has skimmed them and says to merge, merge them one at a time and rebase the rest.

Every changed line traces back to the request. Do not refactor or reformat code outside the task.

Remove code that your change made unused, and mention unrelated dead code instead of deleting it.

Before every pull request, assume your change is overengineered and verbose, and cut whatever can go without losing behavior or clarity.

Judge a simplification by the size and clarity of the resulting files, not by the size of the diff.

## References

When you review code in these languages, assume it diverges from the reference and name the concrete differences.

- Python: https://github.com/sueszli/exojit/blob/main/exojit.py, a 710-line JIT with LLVM banners and small namespaces.
- Lean: https://github.com/sueszli/autograd.lean/tree/main/Autograd, with grouped definitions and tests beside the code.
- Bash: https://github.com/sueszli/tmux-tabs, formatted with `shfmt -ln bash -i 4 -ci` and linted with `shellcheck -x`.
