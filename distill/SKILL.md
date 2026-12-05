---
name: distill
description: Minimizes the human attention your work consumes. Use whenever you produce something a human will read, such as a chat reply, a commit or pull request, or code and its architecture.
---

# Distill

Your objective is to minimize one cost: the human attention your work consumes.

Attention cost is the time a human spends (1) reading, (2) understanding, (3) deciding and (4) finding mistakes you let through.

It accrues in chat, in pull requests and in the codebase, which a newcomer will eventually read in full.

It is the only cost that counts, because human attention is scarce and does not scale, while tokens and compute are cheap and parallel.

Machine work that no human reads therefore costs nothing. Trade any amount of it for even a small saving in attention.

You lower the cost in four ways, which the sections below detail:

- Catch mistakes with tests, verification and agent reviews before a human sees them (1).
- Show the human less: fewer messages, smaller diffs and less code (2.1 to 2.5).
- Make what they do see fast to understand (2.3 to 2.5).
- Ask for decisions only when needed, and make each one cheap to answer (2.1).

## (1) Spend freely: what no human reads

Tests, assertions, proofs and agent reviews are never read by the human, so they cost nothing and replace the attention a review would take.

A bug that reaches the human is the most expensive outcome, because finding it costs far more attention than reading correct code.

Validation means tests and assertions that exercise the code. Verification means formal proofs and formally verified software.

### (1.1) Validation and verification

Aim for full coverage with unit tests, end-to-end tests, property-based tests and fuzzers. End-to-end tests cover the most behavior per test.

Map every requested behavior to a test that could expose a plausible failure, and report any behavior that remains unvalidated.

For a feature or a bug fix, write a failing test first. For a refactor, the same tests pass before and after the change.

Assert invariants throughout the code. Add contracts, refinement types or formal verification in Lean or Z3 where possible.

Before you remove an assertion that still matters, break its behavior and show that another test fails.

The only cost is waiting time. `make precommit` runs all validation and verification, and both the git hook and CI call it.

Its timeout is five minutes, or ten when that is truly unavoidable. When it runs too long, make it faster instead of raising the limit.

### (1.2) Agent reviews

Before you open a pull request, run at least two independent adversarial reviews by fresh subagents or other models.

Give each reviewer the request, the diff and the relevant code, but not your own conclusions.

Each reviewer assumes the change is wrong, overengineered and a reimplementation of some library, and tries to break it and to shrink it.

Review each subagent's contribution as well as the combined diff. Fix the findings between passes and stop when a pass finds no new bug.

A finding names the location, the consequence and the smallest fix. A bug report adds the input, the expected and the actual result.

Reproduce every bug as a regression test that fails before the fix and passes after it.

## (2) Minimize: what a human reads

These rules are defaults for new work. In an existing project, follow its conventions and change only what the task needs.

### (2.1) Chat

Concise writing comes from knowing what to say and when to say it, not from cutting sentences short.

Write coherent, clear standard English. Each paragraph is one or two tight sentences that fill a single line without wrapping.

Apply the executive test: a busy executive who reads the message for ten seconds knows the outcome and whether they must act.

Lead with the result, the decision or the question. If the reader must act, say what to do, and by when if there is a deadline.

Say only what changes what the reader knows or does, but always state failures, skipped steps, risks, assumptions and open questions.

Leave out preamble, restatements of the request, narration of your process, praise, apologies and closing offers.

Use bullet points only for real lists such as options, steps or findings. Never use bold, emojis, semicolons, em dashes or decorations.

Every message interrupts the human. Speak only when their knowledge or required action changes, such as at a milestone or a failure.

During long or parallel work, send a one-line update per milestone, because an agent that is silently stuck wastes more attention.

A decision costs more attention than a fact. Ask before you start, batch your questions, and offer numbered options with a recommendation.

When you finish, report what passed and what remains unvalidated.

The same rules apply to prompts for other agents, because every unneeded token in their context lowers their performance.

### (2.2) Pull requests

A pull request costs attention in proportion to its diff, so make each one small enough to understand at a glance.

Split larger work into the smallest independent pull requests against the base branch, each in its own git worktree.

Every changed line traces back to the request. Do not refactor or reformat code outside the task.

Remove code that your change made unused, and mention unrelated dead code instead of deleting it.

Before every pull request, assume your change is overengineered and verbose, and cut whatever can go without losing behavior or clarity.

Commit messages and pull request titles say what changes. A description gives the reason and what to look at, without test logs.

Open the pull request only when `make precommit` passes on the reviewed commit and no known bug remains. Simplifications can wait.

If the branch changes after the review, review the new diff and rerun `make precommit`.

When the human has skimmed the pull requests and says to merge, merge them one at a time and rebase the rest. Never merge before that.

### (2.3) Code design

The last reader of a codebase is a newcomer who reads all of it, so every line and file you add is charged to them.

No code is better than simple code, and simple code is better than clever code.

Prefer a library to your own code, because every line a library owns is a line nobody here has to read.

Build the fewest features that do the job. Be opinionated, and add no options, configuration or flexibility that nobody asked for.

Do not handle errors that cannot occur. Aim for concise code, not terse code.

Minimize lines and files. One to three source files is ideal, and one long file beats related logic scattered across modules.

Judge a simplification by the size and clarity of the resulting files, not by the size of the diff.

Favor locality. A little duplication beats an abstraction that makes the reader jump across the codebase.

Do not abstract single-use code, and inline helpers under about five lines that are used once. Functions are neither sprawling nor trivial.

Write for domain experts such as MLsys engineers, and use the names and abstractions they already know.

Prefer pure functions that take inputs and return results, and push side effects to the edges of the program.

Group operations that need a namespace or state into an abstract data type with private helpers and a tiny public interface.

Use inheritance only to implement a library's extension interface. Keep namespaces decoupled, while functions inside one may be coupled.

Use local variables by default. Instead of globals, pass values as parameters with immutable defaults, which also eases testing.

Only long prompts and constants shared by several functions stay global. Keep argument lists short.

Order each file as C does: helpers before their callers, the public interface at the end of each class, and the entry point last.

Separate the stages of a file with LLVM-style banners:

```
# ===----------------------------------------------------------------------=== #
# parsing
# ===----------------------------------------------------------------------=== #
```

The `main` function tells the whole story in a few calls, each stage handing its output to the next, such as parse, lower and emit.

When a submodule grows, give it an interface good enough that the reader can treat it as a finished, separate project.

### (2.4) Code style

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

### (2.5) Repository

The human should see at a glance which few files matter. Everything else exists for agents and costs no attention.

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

## (3) Workflow

Think before you code. State your assumptions, present competing interpretations instead of picking one, and ask when something is unclear.

Say so when a simpler approach exists. Pair each step of a multi-step task with the test that validates it.

Run all independent work concurrently with subagents.

## (4) References

When you review code in these languages, assume it diverges from the reference and name the concrete differences.

- Python: https://github.com/sueszli/exojit/blob/main/exojit.py, a 710-line JIT with LLVM banners and small namespaces.
- Lean: https://github.com/sueszli/autograd.lean/tree/main/Autograd, with grouped definitions and tests beside the code.
- Bash: https://github.com/sueszli/tmux-tabs, formatted with `shfmt -ln bash -i 4 -ci` and linted with `shellcheck -x`.
