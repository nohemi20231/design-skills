---
name: clean-code
description: "Use when writing, refactoring, or reviewing code at the function, class, and module level: naming, function design, SOLID, error handling, tests, and code smells."
---

# Clean Code

Apply this skill whenever you produce or review code. System structure questions (service boundaries, layering across the system, data ownership) belong to the `software-architecture` skill. For the test-first workflow, use the `tdd` skill. For the reasoning behind a design choice (is this good design, is it over-engineered, which non-functional requirements matter), use the `software-design` skill. When planning or reviewing a refactor, use the `refactor-proposal` skill.

## How to apply
1. Make it correct and covered by tests first. Then clean it.
2. Walk every section below. Fix what matters and don't gold-plate.
3. When principles conflict, choose deliberately and state the trade-off in one line (see **Tensions**).
4. When reviewing, order findings by severity: correctness, then design, then readability, then style. Name the principle and show the fix in code.

## Naming
- Names reveal intent: what it is and why it exists, not how it works.
- Avoid abbreviations, type encodings, and noise words (`Manager`, `Data`, `Info`, `Helper`) unless they are real domain terms.
- Classes are nouns, methods are verbs, and booleans read as predicates (`isActive`, `hasExpired`).
- Use one word per concept across the codebase. Pick one of `get`, `fetch`, or `retrieve`.
- Name length grows with scope. Short names are fine for tiny scopes, and wide scopes need descriptive names. In code you add or change, no one-letter locals or fields: name what each one holds.

## Functions
- A function does one thing at one level of abstraction. Read top-down (stepdown rule).
- Keep functions small. If blank lines separate it into sections, extract a function (the blank lines between the three parts of a test are fine).
- No loop inside a loop. Give the inner step a name, or let the items come from one sequence (a stream, a query), and loop once.
- Use three parameters or fewer. Group related ones into a parameter object. The same four constructor parameters in several classes (clock, id source, zone, alerts) are one record with the derived values on it (`now()`, `nextId()`), not four fields copied per class.
- Don't use boolean flag arguments. Split into two well-named methods.
- Avoid hidden side effects. Apply command-query separation: a function either changes state or returns a value.
- Prefer returning new values to mutating arguments.

## Choosing behavior
- A method may have up to two `if`s or ternaries, such as guard clauses that reject bad input. No `else if` chains and no nested `if`s.
- A third `if` in one method is a smell: move the cases into an interface with one implementation per case, a lookup map or a list of rule objects.
- Never choose behavior by a type, kind or status with `if` or `switch`: each case is its own implementation of one interface.
- Ask the question in positive words and put the positive branch first: `hasText(name) ? name : fallback`, not `name.isEmpty() ? fallback : name`; `if (hasAny(names))`, not `if (!names.isEmpty())`. Guard clauses that reject input stay `if (invalid) return ...`.

## Classes and modules
**SOLID**
- **SRP**: one reason to change, meaning one actor or stakeholder.
- **OCP**: extend behavior by adding types or strategies, not by editing switch statements.
- **LSP**: subtypes honor the base contract. Don't override a method only to throw `UnsupportedOperationException`.
- **ISP**: prefer small, client-specific interfaces to fat ones.
- **DIP**: depend on abstractions. High-level policy never imports low-level detail. Whether a boundary needs an interface is decided by the interface rubric in `software-design`.

**Also**
- High cohesion inside a unit, low coupling between units.
- Law of Demeter: talk to direct collaborators. Avoid chains like `a.getB().getC().doX()`.
- Prefer composition to inheritance.
- Tell, don't ask: put behavior next to the data it uses. Accessors are fine on DTOs and value objects, setters on neither; a `record`'s accessors are its value, not its internals. Entities and services keep their state private.
- Prefer immutability: final fields and value objects.
- Avoid primitive obsession. Introduce value types such as `EmailAddress`, `Money`, and `OrderId`.

## General principles
- **DRY** applies to knowledge, not text. Two similar code blocks that change for different reasons are not duplication. Inside a module, a second copy may stay; extract the shared step before you would write a third (rule of three).
- **KISS**: use the simplest design that works.
- **YAGNI**: don't build for requirements you don't have yet.
- **Least astonishment**: code does what its name and signature suggest.
- **Boy Scout rule**: leave code cleaner than you found it. Keep refactors in separate commits from behavior changes.
- No magic numbers or strings. Use named constants or enums.

## Comments
- No comments in code you add or change: no doc comments (Javadoc, XML), block comments or line comments. A comment usually means the naming is wrong, so put what it would say into the name of the class, method, constant or test.
- A comment that is already in a method or class you edit: ask why it exists. When a better name for the method, the class or a variable can say it, rename and delete the comment. When no name can say it, leave it.
- A comment that your change makes wrong is deleted in the same change, also when it sits outside the lines you edit, such as the class comment above a method. Delete the whole statement or list that is no longer true, never correct it. If it held a reason that still applies, the name of a constant, method or class says it.
- This holds for tests too: no `// given`, `// when` or `// then` (`tdd`, "Good tests").
- Delete commented-out code. Unfinished work goes in a ticket, not in a TODO.

## Error handling
- Throw exceptions rather than returning error codes.
- Don't return null. Return `Optional`, an empty collection, or a Null Object.
- Fail fast and validate input at boundaries.
- An unknown value in data from another system (an enum constant, kind or status this code does not know) is not invalid input. Map it to an explicit `UNKNOWN` that makes the item unusable, raise an alert, and keep processing the rest. Never crash on it and never default it silently.
- Throw specific exception types with useful context.
- Never swallow exceptions. Catch generic `Exception` only at a top-level boundary.
- Keep try blocks small and separate error handling from the happy path.
- Don't use exceptions for control flow.

## Tests
- Follow FIRST: fast, independent, repeatable, self-validating, and timely.
- How a test is named and laid out is in `tdd`, "Good tests".
- Test behavior through the public API, not implementation details.
- Hold test code to production standards.
- Design for testability: inject dependencies and avoid static or global state.
- Repeatable means no wall clock: a fixed, injected clock in tests; `LocalDate.now()` and `Thread.sleep` in a test are findings.

## Formatting
- Follow the project's formatter and linter. Consistency beats personal preference.
- Keep related code close together and order it top-down, callers before callees.

## Concurrency (when relevant)
- Minimize shared mutable state. Prefer immutable data and thread confinement.
- Keep concurrency mechanics separate from business logic.

## Code smells and refactorings
| Smell | Refactoring |
|---|---|
| Long method | Extract Method |
| Large class / god service | Extract Class, split by use case |
| Long parameter list | Introduce Parameter Object |
| Feature envy | Move Method |
| Data clumps, primitive obsession | Introduce Value Object |
| A third `if` in one method, or an `if` or `switch` on a type, kind or status | Replace Conditional with Polymorphism, or a map from value to handler |
| Shotgun surgery | Move related logic together |
| Divergent change | Split by reason to change |
| Message chains | Hide Delegate |
| Speculative generality, dead code | Delete it |

## Tensions between principles
- **DRY vs. decoupling**: across module or service boundaries, accept duplication rather than create shared coupling.
- **Small functions vs. readability**: don't fragment logic into one-line wrappers that force constant jumping between functions.
- **Abstraction vs. YAGNI**: don't introduce an abstraction for one concrete case. **DRY** says when a copied step is extracted, and the interface rubric in `software-design` says when an interface is. Choosing behavior by a type, kind or status is the exception: each case is its own implementation from the start (see **Choosing behavior**).
- **Performance vs. clarity**: write for clarity first. Optimize measured hotspots, and say why in the commit message.

## Java / Spring Boot notes
- Use constructor injection with `final` fields. Don't use field `@Autowired`.
- Keep controllers thin: map HTTP to DTOs and delegate to services.
- Never expose JPA entities through the API. Map them to DTOs, and use `record`s for DTOs and value objects.
- Put `@Transactional` at the service or use-case boundary, not on controllers.
- Use `Optional` as a return type or as a local validation chain (`Optional.ofNullable(quantity).filter(...).orElseThrow(...)`), never for fields or parameters.
- Centralize exception-to-HTTP mapping in `@RestControllerAdvice`.
- Map an unknown enum value in incoming JSON to an `UNKNOWN` constant (`@JsonEnumDefaultValue` plus `READ_UNKNOWN_ENUM_VALUES_USING_DEFAULT_VALUE`: `DeserializationFeature` in Jackson 2, `EnumFeature` in Jackson 3; in Spring Boot 4, `spring.jackson.datatype.enum.read-unknown-enum-values-using-default-value=true`), then fail closed on it.
- Split god services by use case.

## C# / .NET notes
- A small value is a `readonly record struct`, a carrier of several values a `sealed record`, a class that only holds rules `static`.
- The kinds of a result are one `abstract record` with a nested `sealed record` per kind, each with its own behavior. No marker values such as `-1` or `int.MaxValue`, and no `enum` with a `switch`.
- Where a loop would sit inside a loop, use `Select`, `SelectMany` or `Where`, or a method that returns the items.
- Keep `<Nullable>enable</Nullable>` and `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` on. Return `T?` only when "nothing" is a real answer, and never `null` for a collection.
- A regular expression is a `[GeneratedRegex]` on a `partial` method, not a `new Regex(...)` in a field.
- A type is `internal` unless another project calls it.
- One type per file, a file-scoped namespace, and a primary constructor where it only stores its parameters.

## Review output format
For each finding, give:
- the location
- the principle it violates
- the problem
- the suggested fix, in code

End with the top three priorities. Skip anything the formatter already handles.
