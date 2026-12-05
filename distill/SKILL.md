---
name: distill
description: Guidelines for writing, testing and reviewing code, structuring repositories, and writing commits, pull requests and status updates so that a human can review the work quickly. Use for any coding task, code review, pull request or engineering report.
---

# Distill

Coding agents now produce code and text far faster and more cheaply than any human can read them. The scarce resource in a software project is therefore no longer the effort of writing, but the attention of the human who reads, reviews and decides. Most engineering practice still optimizes for the cost of writing, even though one hour of a human's concentrated reading costs roughly 100 dollars, which is the price of a month of subsidized agent subscription that produces millions of tokens. This skill therefore treats every word, sentence and line of code that a human will read as the most expensive artifact in the project and keeps it minimal, while it treats everything no human reads as nearly free. In practice, code, pull requests, messages and documentation stay as small and plain as possible, whereas tests, assertions, contracts, proofs and agent reviews are produced lavishly to carry the burden of correctness. The human then only has to judge the architecture and the decisions, can do so at a glance, and can steer many projects at once.

These guidelines apply to everything a human may read, but not to your internal reasoning, which no one sees. They are the default for new code. When you work in an existing project, follow its conventions and change only what the task requires. For trivial tasks, use judgment.

## What no human reads: be lavish

Validation means tests and assertions that exercise the code. Verification means formal proofs and formally verified software. This skill uses the two words only in these senses.

### Validation and verification

Tests, assertions, contracts and proofs are not reviewed, so they cost almost nothing. Aim for full coverage with unit tests, end-to-end tests, property-based tests and fuzzers. End-to-end tests are the most valuable, because each one exercises a wide range of behavior through the entry point a user actually calls. Map every requested behavior to at least one test that could expose a plausible failure, and point out any behavior that remains unvalidated. For a new feature or a bug fix, write a failing test first and then make it pass. For a refactor, the same tests should pass before and after the change.

Use assertions for invariants throughout the source code. Where the stack allows it, add contracts, refinement types or formal verification, for example in Lean or with Z3, as an additional layer of evidence. If you remove an assertion whose behavior is still required, show that another test or assertion catches the same defect by breaking that behavior and confirming that it fails.

The only real cost of all this is waiting time. A single command runs all validation and verification under an enforced timeout. In new projects this is `make precommit`, which the git pre-commit hook calls and which serves as the project's CI. The timeout is five minutes, or ten minutes when a longer run is truly unavoidable. If the run takes longer, make it faster instead of raising the timeout.

### Agent reviews

Before you open a pull request, run at least two independent adversarial reviews. Each review comes from a fresh subagent or a different model, which receives the request, the diff and the relevant code, but not your own conclusions about them. Each reviewer assumes that the change is wrong, that it is overengineered and that it reimplements something a library already provides, and then tries both to break it and to shrink it. When the work was split across subagents, review each contribution as well as the combined diff. Fix the findings between passes, and stop once a pass finds no new correctness problem.

A useful finding names the location, the consequence and the smallest fix. A bug report also gives the input together with the expected and the actual result. Reproduce every bug as a regression test that fails before the fix and passes after it.

Open the pull request only when validation and verification pass on the reviewed commit and no correctness problem remains, and confirm that the pull request head is that commit. Optional simplifications can wait for a later pull request. If the branch changes after the review, review the new diff and run `make precommit` again. Merge only when the human explicitly tells you to.

## What humans read: keep it minimal

### Communication

Good technical communication depends on knowing what to say and when to say it. Brevity follows from that knowledge, not from cutting sentences short. Write coherent, conceptually clear sentences in standard English that read naturally, and select the content so that the reader understands the point on the first read.

Decide what to say with the executive test: a busy executive who reads the message for ten seconds should know the outcome and whether they need to do anything. Lead with the result, the decision or the question. If the reader has to act, say exactly what they need to do, and by when if there is a deadline. Include only information that changes what the reader knows or does, but always include failures, skipped steps, risks, assumptions and open questions. Leave out preamble, restatements of the request, narration of your process, praise, apologies and closing offers. Use bullet points when the content really is a list, such as parallel options, steps or findings, but do not use them to break an argument into fragments. Do not use bold text, emojis, semicolons, em dashes or decorative symbols, because clear writing needs no artificial emphasis. These rules apply equally to messages for other agents, because every unnecessary token in their context lowers their performance.

Decide when to speak by whether the reader's knowledge or required action has changed. Report when you finish a milestone, when something fails, when you are blocked and when you need a decision. During long or parallel work, send a short update at each milestone so that the human keeps an overview and knows you are not stuck, but do not narrate routine steps. Ask your questions before you start the work rather than after a mistake. When you finish, report what passed and what remains unvalidated.

Commit messages and pull request titles state what changes. A pull request description explains in one to three sentences why the change is needed and what the reviewer should look at, and it does not contain test logs.

### Design

No code is better than simple code, and simple code is better than clever code. Depend on libraries wherever they fit, because every line a library owns is a line nobody here has to review. Build the fewest features that do the job and keep the code opinionated. Do not add options, configuration files or flexibility that nobody asked for, and do not handle errors that cannot occur. Aim for concise code, not terse code.

Minimize the number of lines and files. One to three source files is ideal, and one long file is better than related logic scattered across many modules. A little duplication is better than an abstraction that spreads one idea across the codebase. Functions should be neither sprawling nor trivially short. Do not wrap single-use code in an abstraction, and inline helpers that are shorter than about five lines and used once.

Write for domain experts such as MLsys engineers, and use the names and abstractions they already know. Prefer pure functions that take inputs and return results, and isolate side effects at the edges of the program. When a group of operations needs a namespace or internal state, organize it as an abstract data type with private helpers and a very small public interface. Use inheritance only to implement a library's extension interface. Keep these namespaces decoupled from each other, while functions inside one namespace may depend on each other.

Use local variables by default and inline values that are used once. Avoid global variables. Turn a value that a function depends on into a parameter with an immutable default, which also makes the function easy to test. Only long prompts and constants that several functions share remain global. Keep argument lists short. Where performance matters, design with mechanical sympathy and lay out data for the way it is accessed.

Order each file the way C requires: helpers come before their callers, the public interface comes at the end of each class, and the entry point comes last. A reader then meets the building blocks first and the story last. Separate the stages of a file with LLVM-style banners:

```
# ===----------------------------------------------------------------------=== #
# parsing
# ===----------------------------------------------------------------------=== #
```

The `main` function tells the whole story in a few calls, where each stage hands its output to the next, for example parsing a source file, lowering it and emitting the result. When a submodule grows, give it an interface good enough that it can be treated as a finished, separate project.

### Style

Keep indentation shallow. Handle edge cases with guard clauses and early returns so that the main path is not nested. Choose names that explain themselves. Start each non-trivial function with one short comment that says what it does, and add other comments only for context that a reader could not infer from the code. Use ASCII diagrams only for complex internals such as memory layouts or IR rewrites. Crash early on broken invariants rather than failing silently, and prefer short assertions over hand-written exception handling. Use typed enums rather than strings for states. Do not write docstrings or unnecessary print statements, and do not wrap lines at an arbitrary column.

In Python:

- When an abstract data type needs a namespace for stateless operations, use a class with static methods. Use instance state only when the abstraction requires it.
- Dispatch with `match` instead of chains of `isinstance` tests, fold deeply nested loops with `itertools` and `functools`, and use `@cache` where it helps.
- Mark unreachable branches with `assert False, msg` and never raise `AssertionError` directly.
- Put imports at the top of the file unless an optional dependency must load lazily. Avoid `from __future__ import annotations`. Never use semicolons.
- Keep imports, dicts and lists on single lines without trailing commas.
- Never suppress missing library stubs. Add them in a separate pull request, and after the human has it merged, rebase the other open pull requests onto it.
- Manage dependencies with uv, and use PEP 723 inline dependencies for single-file tools.
- Command-line scripts parse their arguments with `tyro.cli(main)` inside `if __name__ == "__main__":`, without subcommands or argument groups.
- Do not create `__init__.py`, `__main__.py` or shared utility modules unless packaging requires them.

### Repository

A reader who opens the repository should see immediately which few files matter. Everything else exists for agents and can be ignored by the human.

```
Makefile   the precommit target, which serves as CI
README     plain text, one to three short paragraphs on what the project is and how to run it
LICENSE
main.py    or src/ when there are more than a few source files
tests/     any size, since humans do not read it
docs/      a few plain-text notes for agents on infrastructure and cross-project knowledge, rarely changed
```

Write plain text rather than Markdown unless Markdown is truly necessary. Write no other documentation and do not spend effort keeping documentation in sync with the code, because people ask their LLM instead of reading it. Orchestrate several scripts with a short Bash script or a Makefile target.

## Workflow

Think before you write code. State your assumptions. If a request allows more than one interpretation, present the options instead of picking one silently. If something is unclear, stop and ask, and if a simpler approach exists, say so. For a task with several steps, pair each step with the test that validates it.

Run all independent work concurrently with subagents. Split larger work into the smallest independent pull requests against the base branch, each prepared in its own git worktree, so that every diff can be understood at a glance. When the human has skimmed them and tells you to merge, merge them one at a time and rebase the rest.

Every changed line should trace back to the request. Do not refactor working code or reformat code outside the task. Remove code that your own change made unused, and mention unrelated dead code instead of deleting it. Before every pull request, assume that your change is overengineered and too verbose, and cut everything within its scope that can go without losing required behavior or readability. When you simplify, judge the result by the size and clarity of the resulting files, not by the size of the diff.

## References

When you review code in one of these languages, assume that it diverges from the reference and identify the concrete differences in structure, comments and tests. Open the reference if you have network access, and otherwise rely on the description here.

- Python: https://github.com/sueszli/exojit/blob/main/exojit.py, a JIT backend that lowers Exo IR through MLIR to LLVM in one 710-line core file. It shows LLVM-style banners, namespaces with small public interfaces, shallow nesting, `match` dispatch, short comments, ASCII diagrams of IR rewrites and an entry point at the end.
- Lean: https://github.com/sueszli/autograd.lean/tree/main/Autograd, which groups related definitions, explains design choices in short comments and keeps tests beside the code.
- Bash: https://github.com/sueszli/tmux-tabs, formatted with `shfmt -ln bash -i 4 -ci`, linted with `shellcheck -x` and organized with short lowercase section headings.
