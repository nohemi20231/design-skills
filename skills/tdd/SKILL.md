---
name: tdd
description: Use whenever you write or change code, test-first. Covers red-green-refactor cycles, choosing the next test, test doubles and testing levels.
---

# Test-Driven Development

Work in small red-green-refactor cycles. The `clean-code` skill governs the refactor step and the quality of the test code itself.

## Before coding
1. Restate the behavior as concrete examples: inputs, expected outputs, and edge cases.
2. Write a test list of behaviors to cover, simplest first. Keep it visible and update it as you learn.
3. For a bug, write a test that reproduces the bug before you touch any code.

## The cycle
1. **Red**: write one small failing test for the next behavior on the list.
   - When the test names a type, method, field or constant that does not exist yet, add a stub so it compiles: a signature with the default body a Java IDE generates (`return null;` for an object, `return 0;` or `return false;` for a primitive, an empty body for `void`). Replace a generated throw or `TODO()`. The stub is part of red; green replaces its body.
   - No line before the assertion calls a method on a stub's return value or unboxes it into a primitive (a stubbed builder in Arrange, `find(id).total()` in Act); Arrange builds new types with their constructors. Assert on the returned object itself (`assertThat(actual).isEqualTo(...)`, or one field with `extracting(Order::total)` or `returns(5, Order::total)`; not `extracting` with several functions, `satisfies` or `matches`, which run their function on the `null`), so a `null` fails on the assertion and not with a `NullPointerException`. For a `void` stub, assert on the state the call should change, or `verify` the call it should make on a port ("Test doubles"); a failed `verify` is an `AssertionError` too.
   - A primitive stub already returns `0` or `false`, so a test that expects that value passes at once: take a test that expects another value first. A later test that expects the default may pass on its first run; show that it can fail ("Pinning code that already works", step 3).
   - Run it and confirm it fails on its assertion for the expected reason: the runner reports a failure (`AssertionError`), not an error from a compile problem, a `NullPointerException` or a typo.
2. **Green**: write the minimum code that passes.
   - Faking the result or hard-coding a value is fine when it keeps the step small.
   - Run the whole relevant suite.
3. **Refactor**: with all tests green, remove duplication and improve names and structure. Apply `clean-code`.
   - Refactor the test code too.
   - Don't add behavior during this step.
4. Repeat. Each cycle should take minutes. If a step gets large, back out and pick a smaller test.

## Choosing the next test
- Start with the simplest valid case: an empty input or the simplest happy path. When the result is a primitive and the empty case expects its default (`0`, `false`), start with the happy path (see **Red**).
- Then add one dimension of variation at a time.
- **Triangulate**: add a second example to force out the fake implementation.
- Leave error paths, invalid input (null, malformed) and boundaries for after the core behavior works, but before you call the feature done.

## Good tests
- Test observable behavior through the public API, never private methods or internals.
- Each test checks one behavior and is named `situation_outcome` (`stockIsInsufficient_orderIsRejected`).
- Structure each test as Arrange-Act-Assert, with one blank line between the parts, none inside a part, and no comment lines such as `// given`. A part that is empty, or that sits in the shared setup, is left out.
- In a unit test, create the subject under test (the object whose behavior the test checks) through its constructor, with its doubles passed in. Do it in the shared setup, or in the Arrange part when only that test needs it built that way. The Act part is only the call. When the constructor is the behavior (`new EmailAddress("bad")` is refused), the constructor call is the Act part.
- The name applies to tests you add or change. The layout applies to the whole test class: when you change a test class, also drop the `// given`, `// when` and `// then` lines of its other tests and move their subject to the setup, in a commit of its own. Leave test classes you don't change as they are.
- Keep tests independent and deterministic.
- Work out each expected value before the code runs: a literal, or arithmetic on the test's own inputs. Never copy or read it from the result, from the object under test or from a record the code wrote: such a test compares the code's answer with itself and cannot fail.
- Control time, randomness, and IDs by injecting them. In a Spring scenario test that means a `@Primary` mutable clock bean the test advances between steps (`MutableClock`), never `LocalDate.now()` in the test or `Thread.sleep` to let something happen: await the row or reply that proves it happened, and when nothing asynchronous follows (a duplicate acked inside the request), wait for nothing.
- A test that is hard to write is design feedback. Fix the design rather than forcing the test.

## Pinning code that already works
First find the tests that call the code you are about to change, or run coverage on that file. Pin only the behavior your change could affect.

Before refactoring or changing code that has no tests, pin its current behavior with characterization tests:
1. Pick representative inputs, including the odd ones. Work out each expected answer by hand or with a domain expert, as "Good tests" says for every test.
2. Run the code. A mismatch is a bug to note or an expectation to recheck.
3. Once the expectations hold, these tests pass on their first run, and that is expected. Prove each can fail: change the production code on purpose (a constant, a mapping, a boundary), watch a test go red, then undo the change.
4. Refactor with the suite green. New behavior goes back to red-green-refactor.

## Test doubles
- Prefer real objects and in-memory fakes.
- Double only at architectural boundaries (external services, messaging, the database), through your own port. Don't mock types you don't own.
  - Wrap third-party code in an adapter and test the adapter with integration tests.
- Time comes from an injected `java.time.Clock`, which is already a port: no wrapper, a fixed or mutable one in tests, never a mock.
- Verify an interaction only when it is the behavior, such as sending an event or an email: Mockito `verify` on a mock of your own port, with the exact argument, not `any()`. `verify` compares with `equals`, so the argument is a record or another value object. Never verify a call the test stubbed with `when`.
- Don't write a class only to record calls; `verify` does that. An in-memory fake is for a dependency whose state the code reads back, such as a repository.

```java
@DisplayName("OrderService")
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

  @Mock OrderEvents events;
  OrderService service;

  @BeforeEach
  void setUp() {
    service = new OrderService(events);
  }

  @Test
  @DisplayName("confirming an order publishes that it was confirmed")
  void orderIsConfirmed_eventIsPublished() {
    service.confirm("order-1");

    verify(events).publish(new OrderConfirmed("order-1"));
  }
}
```

## Testing levels
- **Unit tests** cover domain logic. These are the bulk of the suite. Every port the code under test reaches, directly or through a real collaborator, is a double: a mock, or an in-memory fake when the code reads its state back ("Test doubles"); time is a fixed clock. Every other class is real.
- **Integration tests** cover adapters: repositories, HTTP clients, and messaging. Each runs the real adapter against a real database or broker that the test starts in a container, never against a double of it.
  - A third-party HTTP API that cannot run in a container is replaced by a stub of its endpoints that replays responses copied from the real API. The live API stays out of the suite.
- **Contract tests** cover service-to-service APIs (consumer-driven).
- **End-to-end tests** cover a few critical user journeys only.
- Outside-in (double loop) for features:
  1. Start with a failing acceptance test.
  2. Drive the inner pieces with unit-level TDD.
  3. Finish when the acceptance test passes.

## Java / Spring Boot notes
- Use JUnit 5 and AssertJ. Use Mockito sparingly, only at boundaries: to stub answers, and to `verify` an interaction that is the behavior.
- `@DisplayName` on the test class names the unit under test. A class that tests several methods or behaviors groups them in `@Nested` classes, each with its own `@DisplayName`.
- Every test has a `@DisplayName` with one plain sentence that says what it proves; `@ParameterizedTest(name = "...")` says it per case.
- The expected value sits in a local named `expected` and the result in `actual`, or in a name for what it holds: `assertThat(actual).isEqualTo(expected)`.
- Unit-test domain and service classes without Spring. Construct them directly, in `@BeforeEach` when the tests share the setup. `@Mock` may create the doubles, but don't use `@InjectMocks`: it passes `null` for a constructor parameter that has no mock, where `new` does not compile.
- Use slice tests for adapters: `@WebMvcTest` for controllers and `@DataJpaTest` for repositories.
- Use Testcontainers for real databases and brokers in integration tests. Don't use H2 as a stand-in for Postgres.
- For a third-party HTTP API, stub its endpoints with WireMock and point the real adapter's base URL at it. Use `MockRestServiceServer` only when the adapter is built on `RestClient` or `RestTemplate`.
- Reserve `@SpringBootTest` for a few wiring and acceptance tests.
- Use Spring Cloud Contract or Pact for contract tests.

## C# / .NET notes
- Use xUnit: `[Fact(DisplayName = "a plain sentence")]`, or `[Theory]` with `[InlineData]`. The method is named `Situation_Outcome`. The shared setup is the test class's constructor.
- A stub is a signature with `=> default;` (`=> false;` for a `bool`, an empty body for `void`); a new record or constant is declared and nothing more. A value type's default is `0`, `false` or an empty value, so take first a test that expects another value.
- With warnings as errors an unread constructor parameter does not compile, so the stub reads it (`=> lines.Count < 0;`).
- Assert on the returned value itself with one `Assert.Equal(expected, actual)`, so a `null` or a default fails on the assertion and not with a `NullReferenceException`.
- An interaction that is the behavior is checked with NSubstitute `Received` on a substitute of your own port, with the exact argument, not `Arg.Any`. `Received` compares with `Equals`, so the argument is a record. Never check with `Received` a call the test set up with `Returns`.
- Time comes from an injected `TimeProvider`: a fixed one in tests, never `DateTime.Now`. No sleeps and no unseeded `Random`; for many seeds use `[MemberData]`, so a failure names its seed.
- Integration tests start the real database with Testcontainers for .NET, not the EF Core in-memory provider; a third-party HTTP API is stubbed with WireMock.Net.
- Code that builds only for Windows: keep the rules in a project that targets plain `net`, and link the pure files into the test project (`<Compile Include="..." LinkBase="..." />`), so they run on any machine.

```csharp
public class OrderServiceTests
{
    private readonly IOrderEvents events = Substitute.For<IOrderEvents>();
    private readonly OrderService service;

    public OrderServiceTests()
    {
        service = new OrderService(events);
    }

    [Fact(DisplayName = "confirming an order publishes that it was confirmed")]
    public void OrderIsConfirmed_EventIsPublished()
    {
        service.Confirm("order-1");

        events.Received().Publish(new OrderConfirmed("order-1"));
    }
}
```

## When reporting work
Show the test list and mark which items are done. In the pull request description and the final summary, list each new or changed test by its display name, when it has one. For each cycle, show the test, why it failed, and the change that made it pass.
