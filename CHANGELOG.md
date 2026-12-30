# Changelog

Versions match `plugin.json`, `.github/plugin/marketplace.json` and `.claude-plugin/marketplace.json`.

## 1.14.0 - A wrong comment is deleted (2026-12-29)
- `clean-code`: a comment that a change makes wrong is deleted in the same change, also when it sits outside the edited lines. It is never corrected. A reason that still applies goes into the name of a constant, method or class.
- Why: in a test of the skill, a change added two day kinds to a class, and the comment above the class kept listing only the old ones. No rule covered it.

## 1.13.1 - Two descriptions in quotes (2026-12-24)
- `clean-code` and `software-architecture`: the `description` line is in double quotes. It holds a colon followed by a space, which is not valid YAML without quotes, so the Copilot CLI did not load either skill. The words are the same, and no rule changed.

## 1.13.0 - Test layout without comments (2026-12-24)
- `tdd`: a test has no `// given`, `// when` and `// then` lines. One blank line separates the three parts. `clean-code` no longer makes an exception to "no comments" for them.
- `tdd`: a unit test creates the subject under test through its constructor, in the shared setup or in the Arrange part, and the Act part is only the call; a test of the constructor itself has the constructor call there. Both examples created it in the call line before; they are now whole test classes.
- `tdd`: the Java notes allow `@Mock` and rule out `@InjectMocks`, which passes `null` for a constructor parameter that has no mock. The C# notes say that the shared setup is the test class's constructor.
- Why: the owner's review of 1.12.0. The setup, the call and the check show the three parts without labels. A change in a test class brings all its tests to the new layout, in a commit of its own; test classes that are not changed stay as they are.

## 1.12.0 - One home per rule (2026-12-24)
- `clean-code`: no comments in code that is added or changed; the name says it. A comment already in a method or class that is edited is questioned: a better name replaces it, and it stays only when no name can say it. The only comment lines to write are `// given`, `// when` and `// then` in a test. This replaces "comments explain why" and the owner of a TODO. The reason for an optimization goes in the commit message.
- `clean-code`: no one-letter locals or fields.
- `clean-code`: owns the copy rule. Two copies may stay, and the shared step is extracted before the third. It said "at the second or third case" before. `refactor-proposal` points to it.
- `tdd`: owns how a test is named and laid out. A test is named `situation_outcome`, where it was `shouldRejectOrder_whenStockIsInsufficient`; `clean-code` no longer repeats the name. Every test that is added or changed has the lines `// given`, `// when` and `// then`, and both examples show them. The C# note says `Situation_Outcome`, where it was `Subject_Outcome`.
- `clean-code`: conditions are asked in positive words, with the positive branch first.
- `tdd`: the Java notes say how `@DisplayName`, `@Nested`, `expected` and `actual` are used, and a report lists tests by display name.
- `refactor-proposal`: new tests are expected for an extracted class, no longer for an extracted method, because `tdd` never tests a private method.
- Why: the owner's review corrections had stayed in one app's own rules, so the other apps still followed the old ones. Existing code and tests change only when they are touched.

## 1.11.1 - tdd is for all code (2026-12-23)
- `tdd`: the description says to use it whenever code is written or changed, and no longer sends larger features to another skill. This takes back the boundary from 1.10.1. Why: of 26 graded pull requests that used `research-approve-build-verify` and recorded their skills, 16 never opened `tdd`. The README row says the same. No rule in the skill changed.

## 1.11.0 - Where pinning starts and stops (2026-12-23)
- `tdd`: "Pinning code that already works" says how to check for existing tests (find the tests that call the code about to change, or run coverage on that file) and where to stop (pin only the behavior the change could affect). The four steps are unchanged.

## 1.10.1 - tdd says where a larger feature starts (2026-12-23)
- `tdd`: the description names a bug fix or a small isolated change. A feature that touches several files, modules or services starts with `research-approve-build-verify`, which builds with `tdd`, or with `tdd` itself where `research-approve-build-verify` is not installed. Before, both descriptions answered to the word "feature". The README row says the same, and says that `research-approve-build-verify` ships in the `skills` repo. No rule in the skill changed.

## 1.10.0 - Expected values for every test (2026-12-22)
- `tdd`: the expected-value rule covers every test, not only tests that pin old code. "Good tests" says it once: each expected value is worked out before the code runs, as a literal or arithmetic on the test's own inputs, and is never copied or read from the result, from the object under test or from a record the code wrote. "Pinning code that already works" points at that line and keeps what is special to pinning. Why: a new test took its expected value from the record the code under test had just written, so it compared the code's answer with itself and could not fail on that field.

## 1.9.0 - Doubles per test level (2026-12-21)
- `tdd`: "Testing levels" says which double goes with which level. In a unit test every port the code under test reaches is a mock, or an in-memory fake when the code reads its state back, time is a fixed clock, and every other class is real. An integration test runs the real adapter against a real database or broker that the test starts in a container, never against a double of it. A third-party HTTP API that cannot run in a container is replaced by a stub of its endpoints that replays responses copied from the real API, and the live API stays out of the suite: WireMock in the Java notes, `MockRestServiceServer` only for an adapter built on `RestClient` or `RestTemplate`; Testcontainers for .NET and WireMock.Net in the C# notes.

## 1.8.0 - C# notes (2026-12-21)
- `clean-code`: no loop inside a loop: the inner step gets a name, or the items come from one sequence. New "C# / .NET notes": records for values, a nested record per kind of result in place of marker values, `Select` and `SelectMany` where a loop would nest, nullable and warnings as errors on, `[GeneratedRegex]`, `internal` by default.
- `tdd`: new "C# / .NET notes": xUnit with a DisplayName sentence, a stub is `=> default;`, one `Assert.Equal` on the returned value, an interaction that is the behavior is checked with NSubstitute `Received` and the exact argument, time from an injected `TimeProvider`, seeds named through `[MemberData]`, pure files linked into the test project when the code builds only for Windows.

## 1.7.0 - Verify for interactions (2026-12-21)
- `tdd`: an interaction that is the behavior is checked with Mockito `verify` on a mock of your own port, with the exact argument, a record or another value object; a call the test stubbed is never verified. The hand-written recording fake and its example are gone, and no class is written only to record calls. An in-memory fake is for a dependency whose state the code reads back, such as a repository. The injected `Clock` is unchanged.

## 1.6.0 - Up to two ifs per method (2026-12-05)
- `clean-code`: "Choosing behavior" allows up to two `if`s or ternaries per method, such as guard clauses; no `else if` chains and no nested `if`s. A third `if` in one method is a smell, refactored to an interface with one implementation per case, a lookup map or a list of rule objects. Choosing behavior by a type, kind or status never uses `if` or `switch`: each case is its own implementation of one interface. The `Optional` validation example and the enum line are gone; `Optional` stays allowed as a local validation chain. Why: on the rules bench (Fable 5.2, 60 answers, 2026-12-03) the 1.4.0 rule removed every branch but produced 42% more production code, and every answer took the `Optional` route from the example rather than an interface.

## 1.5.0 - Stub in the red step (2026-12-04)
- `tdd`: a test that names something new gets a stub with the default body a Java IDE generates (`return null;`, `return 0;`, `return false;`, an empty `void` body), never a throw. The test asserts on the returned object, or on one field through `extracting` or `returns`, and never unboxes it first, so a `null` fails as red and not with a `NullPointerException`; a primitive stub's first test expects a value other than the default, so an empty case that expects `0` or `false` waits for the happy path. Red means a failure (`AssertionError`), not an error. `research-approve-build-verify` keeps the same rule, because it runs where `tdd` is not installed.

## 1.4.0 - One owner per rule (2026-12-02)
- `clean-code`: new "Choosing behavior" section: no `if`, `switch`, ternary or sealed-type `switch`, guard clauses included. Behavior goes through interfaces, lookup maps, rule objects or streams; validation through `Optional` or rule lists. The rule of three does not apply to replacing a conditional.
- `clean-code`: an unknown value from another system fails closed (an `UNKNOWN` constant, the item unusable, an alert) instead of failing fast. Records count as value objects for the getter rule, and setters go on neither. `Optional` may also be a local validation chain. DIP defers to the interface rubric in `software-design`.
- `tdd`: interactions are checked on a recording fake, never on a mock; time comes from an injected `Clock`, never a mock; null input moves to the error paths. New section "Pinning code that already works" for characterization tests.
- `software-design`: new interface rubric: an interface needs several implementations now, a port to the outside world, an inverted dependency, outside consumers or an extension point. Across a boundary, depend on a port you own or on the API the other module publishes. "Correct" heads the characteristics and the review order, and "easy to test" and "robust" rank above "readable".
- `refactor-proposal`: covers refactors that need a proposal; clean-up of code a change already touches stays in that change. Expected answers in the validation table are literals worked out by hand before the run, never copied from the output. A first ask may leave a copy, never a branch or a flag. Tests that break on a reshuffle point to a boundary, not to a new interface inside a module.
- `software-architecture`: ADRs live in `docs/architecture/adr/` and record evidence, rules applied, reversibility and debt risk.
- `architecture-diagram`: a design that is not built yet is linked from the Proposed section, never copied.

## 1.3.0 - Refactor check and test coverage (2026-11-29)
- `refactor-proposal`: decides first whether the ask needs a refactor. An ask that goes in at one place gets a sentence and the change, not a proposal. Four signals mean a refactor comes first: a copy with a changed value, a new flag or branch, the same edit in several places, a second meaning for a null or default.
- `refactor-proposal`: reading a refactor pull request by its test diff starts with coverage. Unchanged tests pin behavior only for code that tests exercise; on uncovered code the validation table lands first.
- `refactor-proposal`: a casual how-to question gets a short step plan with the code for each step. The formal template is for a proposal someone will bring to a team or a reviewer.
- `refactor-proposal`: "Benefits" says what the changes buy and "What changes" lists them. A flag means a boolean or mode value in the code's own logic; release toggles are not the target.

## 1.2.0 - Clock rules for tests (2026-11-22)
- `clean-code`: a test may not use the wall clock. Repeatable means a fixed, injected clock; `LocalDate.now()` and `Thread.sleep` in a test are findings.
- `clean-code`: the parameter-object rule has an example. The same four constructor parameters in several classes are one record with the derived values on it.
- `tdd`: how to control time in a Spring scenario test: a `@Primary` fixed clock bean the test advances between steps, and awaiting the row or reply that proves something happened in place of a sleep.

## 1.1.0 - Architecture diagram (2026-10-28)
- New `architecture-diagram` skill: read the repo's living architecture diagram before design, feature or refactoring work, and update it whenever services, modules, data stores or integrations change.
- Ships `scripts/build-viewer.py`, which builds one HTML page showing every Mermaid diagram in the architecture docs, with pan and zoom, the source text and an SVG download.
- `software-architecture` reviews now start from the real structure via `architecture-diagram`. The plugin has six skills.

## 1.0.0 - Copilot plugin (2026-10-19)
- Five skills: `software-design`, `refactor-proposal`, `clean-code`, `tdd`, `software-architecture`. They reference each other by name, so install them together.
- The same `SKILL.md` files work unchanged in GitHub Copilot (frontmatter has only `name` and `description`).
- Packaged as a plugin in the Agent Plugins 1.0 format: skills under `skills/`, `plugin.json` at the root, and `.github/plugin/marketplace.json` so the repo installs with `copilot plugin marketplace add nohemi20231/design-skills`.
