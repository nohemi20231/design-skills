---
name: refactor-proposal
description: Use when planning, writing, or reviewing a refactor. Covers writing a refactor proposal (the ask, the benefits, what changes), deciding whether a new requirement needs a refactor first, hunting duplicated code and duplicated payloads, replacing flags and hard-coded values, centralizing error handling, judging a refactor pull request by how the tests changed, and automating validation with sample data. Use it whenever someone says "refactor", "clean this up before we add X", "this isn't scalable", "too many if/else", "we keep copying this", or a new requirement does not fit the current design, even if they never say "refactor".
---

# Refactor Proposal

A refactor is justified by a concrete new ask, not by taste. The proposal exists to show that the current design cannot take the new ask cheaply, and that a specific set of changes will make it affordable. The `software-design` skill explains why affordability of change is the measure. The `clean-code` skill has the catalog of smells and refactorings. The `tdd` skill governs how to keep behavior pinned while you change structure.

This skill covers refactors that need a proposal: a change of structure beyond the lines the current change already touches. The refactor step of a TDD cycle, and cleaning up code a change already touches, need no ask; they stay in that change's pull request (the `clean-code` Boy Scout rule).

## Check whether the ask needs a refactor

Try the ask against the current design before proposing anything. Sketch the smallest change that delivers it and look at what that change costs.

No refactor is needed when the ask goes in at one place: a new value in an existing table or configuration, a new case behind an existing interface, a new field that one mapper carries. Say so in a sentence or two, make the change, and stop. A proposal the ask does not need is the taste-driven rewrite this skill exists to prevent.

A refactor comes first when bolting the ask on would mean any of these:

- copying a block, a payload, or a mapping and changing a value in the copy
- adding a flag, or another branch to a conditional that already switches on the same thing
- making the same edit in several places that have to stay in step
- giving a second meaning to an existing null, default, or sentinel

Weigh that against how often the ask recurs. If this is the first ask of its kind and bolting on costs one small copy, bolting on can still be right, because one copy costs less than an abstraction guessed from a single case. Name the duplication you are leaving behind and refactor when the next ask of the same kind would add a third copy (`clean-code`, General principles). This covers a copy only; a new case never goes in as a branch or a flag (`clean-code`, Choosing behavior). The `software-design` skill covers this as just-in-time design.

## Write the proposal first

Keep it short. Someone should be able to read it in two minutes and either agree or push back on a specific line.

Match the answer to the question. Write the template out when someone asks for a proposal, or for something to bring to a team or a reviewer. When the question is a casual how-to ("how do I clean this up before adding X?"), give a short step plan with the code for each step. The reasoning is the same (the ask, the duplication, the open questions, the validation), without the headings.

```
# Refactor proposal: <area>

## The ask
<the new requirement, in one or two sentences>

## Why the current design cannot take it
<what you would have to duplicate, flag, or special-case to bolt it on>

## Benefits
<one sentence that ties the refactor to the ask>
<what the ask costs once the refactor is in, and what becomes cheaper for the asks after this one>

## What changes
<the list of concrete changes, each small enough to be one pull request>

## Duplicated code found
<the places that mean the same thing, including payloads>

## Open questions
<decisions about data ownership or lifecycle that the refactor forces>

## Validation
<the sample data and the automated checks that prove behavior is preserved>
```

The "Benefits" section is the heart. Open it with a sentence that ties the refactor to the ask: the refactor "makes the changes necessary to adapt our current design and convert it to the new ask of adding X to our Y process." Then say what those changes buy: what the ask costs once they are in, and which later asks get cheaper. The changes themselves go under "What changes", not here. If you cannot name the ask, you are not refactoring, you are rewriting.

## What to look for

### Duplicated code, including payloads

Duplication is not only duplicated logic. Duplicated payloads, request and response shapes, DTOs, and mapping code count too, and they are the kind most often missed because each copy looks slightly different. Find code that means the same thing with different values and collapse it to one place with the value as data.

When you remove duplication of *data*, you inherit a decision about its lifecycle. Example from a claims system: the policy owner is copied into several places and gets updated. Is the owner something that should be static, a snapshot at the time of the claim, or should an update flow through the whole claim? The refactor cannot be finished until that is answered. Put questions like that in "Open questions" and get an answer before you collapse the copies.

### Hard-coded values that should be dynamic

If the design works only for the values it was written with, it is not scalable. The sign is code that is structurally identical but differs in a literal: a name, a type, a limit, a status. Pull the value out as data, configuration, or a parameter so the next value does not need new code.

### Flags

A flag here means a boolean or mode value in the code's own logic: a flag argument, an `isX` field, a status boolean that is passed along so something else can branch on it. Try not to use them. A flag almost always exists to drive an if/else somewhere else, which means the behavior lives in two places and the reader has to find both. Instead, have the thing mean what it means: a named type, a strategy, a value object, or two well-named methods. If a flag survives, it should be the exception you can explain.

Release toggles are not the target. A feature flag that gates a rollout and is deleted when the rollout is done is a deployment tool, not a design smell. The toggle selects an implementation at wiring time, not through an `if`.

### Values whose meaning is unclear

Before a refactor, teams often struggle because they are required to know exactly what an "I don't know" value means: a null, an empty string, a sentinel, a default. Define it explicitly as part of the refactor. An unknown value with an explicit type and name is cheap. An unknown value that every caller interprets differently is the hidden duplication that breaks things.

### Error handling in one place

Put the error handling in a single place, so that when an exception is thrown you can see how it is handled. Scattered try/catch blocks around duplicated code are a sign that the duplication is hiding inconsistent failure behavior. Centralize first, then you will know what the refactor is allowed to change.

## Judging a refactor pull request by its tests

The test diff tells you what the refactor really did, often more honestly than the description. It can only tell you about code that tests exercise, so check that first: find the tests that call the changed code, or run coverage on the changed files. Then read the diff:

- **Many existing tests had to change** and the behavior did not: this probably means the tests reach past a boundary into concrete classes they should not see. Tests that go through the module's public API, or through an interface at a real boundary, survive an internal reshuffle. Treat it as a signal to move the tests to that API, or to introduce the interface at the boundary (the interface rubric in `software-design`), not to rewrite the tests.
- **Many new tests had to be added**: this is probably a sign of extracting code out into its own new class. That is usually good. Check that the new tests cover the extracted unit and that the old tests still cover the caller.
- **Tests did not change at all**: if tests cover the changed code, the behavior is pinned, and this is the refactor you want. If nothing covers it, nothing is pinned, and an untouched suite only means no test was looking. Ask for the validation table from "Automate the validation" to land first.
- **Tests were deleted**: ask why, every time.

Count the tests changed, added, and deleted, say whether the changed code is covered, and say what the numbers suggest in the review.

## Automate the validation

Get sample data of the real inputs and the questions the system has to answer about them. Then create a method (or a test harness) that you can ask those questions and that gives the answer automatically. With enough data and automated validation, making changes becomes faster, because you can trust the automation to know the answer and have it fast and ready instead of re-checking by hand.

Concretely:

1. Collect a representative sample of real inputs, including the odd ones.
2. Write the expected answer for each as a literal, worked out by hand or with a domain expert, then run the current system. A mismatch is a bug to note or an expectation to recheck, never a value copied from the output.
3. Turn that into a table-driven test that runs in seconds. It passes on its first run by design; prove it can fail as the `tdd` skill describes under "Pinning code that already works".
4. Only then start the refactor. Every step must keep the table green.

## Steps

1. Name the ask and check whether the current design takes it at one place. If it does, say so, make the change, and stop.
2. Write the proposal using the template, or the short step plan for a casual question.
3. Gather sample data and build the automated validation.
4. Resolve the open questions about data ownership and lifecycle.
5. Centralize error handling.
6. Refactor in small steps: one duplication, one flag, or one extraction per pull request, behavior unchanged, tests green.
7. Only after the structure is in place, make the behavior change the ask requires, in its own pull request.
