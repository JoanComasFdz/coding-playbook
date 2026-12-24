# Chapter 4 — Testing

[Chapter 2](../chapter2/README.md) split every module into a pure core and an impure shell. That split also decides how the code is tested. This chapter says how. None of it depends on whether the shell talks to a database, a feed or a queue.

> **Draft.** The position and its why are here, with examples of function tests and persistence tests. Still to do: one full example, from the controller to its component test (see *C#/Java example*), and some sources (see *Open questions*).

## The test that copies the method

This is the test I have read most often in my career:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
[Fact]
public void IssueRefund_SavesRefundAndWritesFile()
{
    var orders = new Mock<IOrderRepository>();
    var files  = new Mock<IFileStore>();
    orders.Setup(o => o.Get(42))
          .Returns(new Order(42, OrderStatus.Paid, 100m,
                             new DateOnly(2026, 11, 20)));
    files.Setup(f => f.Exists("receipts/42.pdf"))
         .Returns(true);

    new RefundService(orders.Object, files.Object)
        .IssueRefund(42);

    orders.Verify(o => o.Save(
        It.Is<Refund>(r => r.Amount == 100m)));
    files.Verify(f => f.Write(
        "refunds/42.json", It.IsAny<string>()));
}
```

</td>
<td>

```java
@Test
void issueRefund_savesRefundAndWritesFile() {
    var orders = mock(OrderRepository.class);
    var files  = mock(FileStore.class);
    when(orders.get(42))
        .thenReturn(new Order(42, OrderStatus.PAID,
                              new BigDecimal("100"),
                              LocalDate.of(2026, 11, 20)));
    when(files.exists("receipts/42.pdf"))
        .thenReturn(true);

    new RefundService(orders, files).issueRefund(42);

    verify(orders).save(argThat(r ->
        r.amount().equals(new BigDecimal("100"))));
    verify(files).write(eq("refunds/42.json"), anyString());
}
```

</td>
</tr>
</table>

Put it next to `IssueRefund` and they match line for line: read the order, check the receipt, save the refund, write the file. The test doesn't say what a refund is. It says how `IssueRefund` is written, a second time. To write it, you read the method and copy its steps into setups and verifications.

That copy costs three things:

- **It breaks on every refactoring.** [Refactoring](https://en.wikipedia.org/wiki/Code_refactoring) changes how code works without changing what it does. This test checks only the how (see *Why*, point 3).
- **It can't find a bug in the method.** It was written from the method, so a wrong rule is copied into the test and passes (see *Why*, point 2).
- **It documents nothing.** Everything it says, the method already says.

[Test-driven development](https://en.wikipedia.org/wiki/Test-driven_development) doesn't prevent it. TDD says to write the test first. It doesn't say where the rule ends and the plumbing begins. Without that split, the red-green loop writes the procedure twice: the test asks for a database read, so the class gets one; the test asks for a file write, so the class gets one. The mockist style of TDD drives a design through these calls on purpose [1]. That is a real trade-off, and this chapter takes the other side of it.

A better mocking style won't change this. The split from [Chapter 2](../chapter2/README.md) does. Once the rules are pure functions ([Axiom 6](../chapter2/axiom-06-pure-functions.md)), a test states a rule and nothing else:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
[Fact]
public void PaidOrder_InsideRefundWindow_IsRefunded()
{
    var order   = new Order(42, OrderStatus.Paid, 100m,
                            new DateOnly(2026, 11, 20));
    var request = new RefundRequest(42, 100m);
    var today   = new DateOnly(2026, 12, 1);

    var decision = Refunds.DecideRefund(order, request, today);

    Assert.Equal(new RefundIssued(100m), decision);
}
```

</td>
<td>

```java
@Test
void paidOrder_insideRefundWindow_isRefunded() {
    var order   = new Order(42, OrderStatus.PAID,
                            new BigDecimal("100"),
                            LocalDate.of(2026, 11, 20));
    var request = new RefundRequest(42, new BigDecimal("100"));
    var today   = LocalDate.of(2026, 12, 1);

    var decision = Refunds.decideRefund(order, request, today);

    assertEquals(new RefundIssued(new BigDecimal("100")),
                 decision);
}
```

</td>
</tr>
</table>

It shows no steps. Whatever `DecideRefund` calls inside, the test sees only what goes in and what comes out (see *Testing a composed core*). The effectful steps stay in the shell ([Axiom 13](../chapter2/axiom-13-impureim.md)), and the shell is tested by running it: through the component's own API, against a real database. That test sees only what goes in and what comes out.

A test should say what the code does. A test that says how is a second copy of the code.

## Testing a composed core

The core is rarely one function. A decision is built from smaller pure functions, the way [Axiom 13](../chapter2/axiom-13-impureim.md#why) composes two decisions into a larger one and [Axiom 20](../chapter2/axiom-20-railway.md) chains value objects. A composition of pure functions is still pure, so its test is still values in, value out. Which functions get tests of their own is the only question:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public static class Refunds
{
    public static RefundDecision DecideRefund(
        Order order, RefundRequest request, DateOnly today)
    {
        if (!IsRefundable(order.Status))
            return new RefundRejected("order is not refundable");
        if (!IsWithinRefundWindow(order.PaidOn, today))
            return new RefundRejected("refund window closed");
        if (!IsRefundableAmount(request.Amount, order.Total))
            return new RefundRejected("amount is not refundable");
        return new RefundIssued(request.Amount);
    }

    public static bool IsRefundable(OrderStatus status) =>
        status is OrderStatus.Paid or OrderStatus.Shipped;

    public static bool IsWithinRefundWindow(
        DateOnly paidOn, DateOnly today) =>
        today <= paidOn.AddDays(30);

    public static bool IsRefundableAmount(
        decimal requested, decimal orderTotal) =>
        requested > 0m && requested <= orderTotal;
}
```

</td>
<td>

```java
public final class Refunds {
    public static RefundDecision decideRefund(
            Order order, RefundRequest request, LocalDate today) {
        if (!isRefundable(order.status()))
            return new RefundRejected("order is not refundable");
        if (!isWithinRefundWindow(order.paidOn(), today))
            return new RefundRejected("refund window closed");
        if (!isRefundableAmount(request.amount(), order.total()))
            return new RefundRejected("amount is not refundable");
        return new RefundIssued(request.amount());
    }

    public static boolean isRefundable(OrderStatus status) {
        return status == OrderStatus.PAID
            || status == OrderStatus.SHIPPED;
    }

    public static boolean isWithinRefundWindow(
            LocalDate paidOn, LocalDate today) {
        return !today.isAfter(paidOn.plusDays(30));
    }

    public static boolean isRefundableAmount(
            BigDecimal requested, BigDecimal orderTotal) {
        return requested.signum() > 0
            && requested.compareTo(orderTotal) <= 0;
    }
}
```

</td>
</tr>
</table>

| Function | Its tests |
|---|---|
| `IsRefundable` | One per status. |
| `IsWithinRefundWindow` | The edges: paid today, day 30, day 31. |
| `IsRefundableAmount` | The edges: zero, the exact total, one cent over. |
| `DecideRefund` | Only what the composition adds: rejected by status, by window and by amount, issued, and which reason wins when several rules fail. |

- **Never mock an inner pure function.** The composite calls the real ones. A mocked one would bring back the test that copies the method, one level down.
- **A function gets its own tests when it is a rule of its own:** it has a name in the domain ([Axiom 0](../chapter2/axiom-00-ubiquitous-language.md)), edge cases of its own, or more than one caller. A value object's smart constructor ([Axiom 19](../chapter2/axiom-19-value-objects.md)) always is one. Each rule's edge cases are tested once, there.
- **The composite's tests don't repeat them.** `DecideRefund` has no test for day 31. One test where the window has closed is enough to show the composite uses the rule.
- **A step that exists only to make one function readable is tested through that function.** Keep it private. If splitting or merging such steps breaks a test, the test was copying the decomposition.
- **A library's composition is the body of your function.** A LINQ or stream pipeline composes `Where`/`filter` and `Select`/`map`, which the library has already tested. The function that holds the pipeline is tested by its outcome, like any other. A pipeline that runs in the database is a query, and belongs to *Persistence tests*.

## Name tests by what they test

"Unit", "integration" and "end-to-end" name a test by how many components it runs, and teams rarely agree on what a unit is. I name a test by what it tests:

| Test | What it tests | What it runs against | Commonly called |
|---|---|---|---|
| **Function** | One pure function: values in, value out. | Nothing but the function. | Unit test |
| **Component** | One [component](../chapter2/README.md#components), a deployable unit or a library, as a black box: only through its own API. | Its own real dependencies (a real database, a real message broker, in containers), and simulators for systems owned by others. | Integration, acceptance or component test |
| **Product** | The whole product, as its users see it. | Every deployable component of the product, deployed together. | End-to-end test |
| **Solution** | Several products working together. | The products involved, deployed together. | System or end-to-end test |

Each level up is slower and more expensive to run, and finds a bug further from the line that caused it. Below all of them sits the compiler, the cheapest check of all ([Chapter 1](../chapter1/README.md#the-goal-a-codebase-that-is-a-search-oracle)).

## Problem / forces

- **A layer that hides nothing.** The common C# setup: a controller calls an `IOrderRepository`, whose only implementation calls a `DbContext`. The interface exists so a unit test can mock it ([Chapter 1](../chapter1/README.md#why-it-became-that)). Why such a layer doesn't pay for itself is in [Axiom 13](../chapter2/axiom-13-impureim.md#why), point 5.
- **Tests of the wiring.** Testing a controller alone means mocking every dependency, and the test becomes a copy of the controller (see *The test that copies the method*).
- **Component tests have a reputation.** Slow to run, hard to write, painful to maintain. That reputation is part of why the shell gets mocked instead.

## What I do today

The split between pure and impure code ([Axiom 5](../chapter2/axiom-05-impure-functions.md), [Axiom 6](../chapter2/axiom-06-pure-functions.md), [Axiom 13](../chapter2/axiom-13-impureim.md)) decides three things at once:

| | Pure core | Impure shell |
|---|---|---|
| **Share** | Yes: validation, transformations, decisions. These are business rules. | Rarely: orchestration usually repeats its shape, not its knowledge ([Axiom 8](../chapter2/axiom-08-cohesion.md#what-dry-is-for)). The exceptions are a technical helper and a [use case](../chapter2/axiom-13-impureim.md#definitions). |
| **Abstract** | Name concepts with types and functions. | Don't wrap it: no facade over the database or the framework. The controller uses `DbContext` (or jOOQ's `DSLContext`) directly. A query that needs a name gets a function, not an interface (see *Persistence tests*). |
| **Test** | **Function tests**, thoroughly. | **Component tests**, not function tests. A named query also gets **persistence tests**. |

The three rows hold each other up. Without a mock to feed, the interface has no job. And once the shell is never tested with mocks, testing is no reason to make it reusable either.

None of this is a testing strategy I picked. It is what is left once the code is split. The rules are pure, so function tests cover them, value objects included. Everything else is plumbing, and the only useful test of plumbing is to run it.

In practice:

- **The pure core gets function tests.** Decisions over immutable values need no setup and no mocks. Every edge case of a rule is one more test.
- **The shell gets component tests.** Controllers, event subscriptions, background services, mappers and database access are the shell. They hold no decisions of their own, so they are never tested with their dependencies mocked. A component test runs them for real. The one part of the shell that is also tested on its own is a named query, and only against a real database (see *Persistence tests*).
- **Nothing mocked in between.** The jump from a function test to a component test is big on purpose: a test either checks business logic, or it runs real plumbing against real dependencies. A test of one class with mocks around it does neither (see *Why*, point 2).
- **Component tests run the component in-process, with real dependencies.** For a service, the test hosts it and calls its endpoints. For a library, it calls its public API. Its own dependencies (the database, the message broker) run for real, in containers. Only systems owned by others are replaced, by simulators that behave like them at the protocol level (see *Simulators*).
- **The component test is a black box, all the way.** It talks to the component only through the component's API. It never bypasses the component: no reading the database to check a result (ask the component), no SQL scripts or side tools to prepare data (create it through the component). And it never bypasses the component's dependencies: the database and the message broker (a real RabbitMQ, for example) run for real; only systems owned by others become simulators. This makes the component API-first: whatever a test needs to set up, the component offers through its own API.
- **Fewer, broader component tests.** One component test covers the entry point, the mapping and the database access of a path together. A few per path are enough, because the decisions are already covered.
- **Products and solutions get a few tests on the paths that matter most.** They are the most expensive to run and to keep working.

## Why

**1. The infrastructure is tested where it can fail.**
Leaving the shell out of function tests doesn't leave it untested. A mocked repository can't fail the way a real database does: a wrong column type, a missing index, a constraint, a deadlock, a missing migration. A component test runs against the real one, so it finds exactly those failures.

**2. A mocked test of the boundary buys nothing.**
The business logic is pure, so its function tests already prove it: same input, same result, every run. A test of a controller with mocked dependencies runs that same logic again, on a stage set. The mocks imitate what the real dependencies do, and they may or may not match what those dependencies really do. Such a test can't find a wrong rule, because a function test already would. It can't find a fault in the plumbing either, because the plumbing is the part the mocks replaced. The return is zero, so the investment is zero.

A component test starts the whole component with its real dependencies, and the plumbing is exactly what it checks. Sometimes it also shows that a rule was wrong about the real system. Then the rule changes, and its function tests with it. That is a component test doing its job, not a gap in the function tests.

**3. Tests at stable boundaries survive refactoring.**
A test that copies the method encodes its wiring: which method is called, in which order, with which arguments (see *The test that copies the method*). Change the wiring without changing the behavior, and the test breaks anyway. Fowler names this cost of mock-based tests: "Mockist tests are thus more coupled to the implementation of a method" [1]. Tests that call a pure function through its signature, or a component through its own API, only break when the behavior changes. A component test is a black box: it knows the API, not the classes, tables or queues behind it, so all of them are free to change.

**4. The cheap level gets many tests, the expensive one few.**
A pure function needs no setup, so thorough testing costs little there. It is also deterministic: same input, same result, every run, so a function test can't flake. The shell holds no decisions, so a few component tests cover its paths.

**5. A failing component test points somewhere.**
The usual objection to component tests is that a failure doesn't say *where*. Here it mostly does. Every decision lives in the core and has function tests, so a wrong rule fails a function test that names it. A component test that fails while every function test passes points at the shell: the wiring, the mapping, the database or a simulator. The shell is thin, so that search is short. It is the property [Chapter 1](../chapter1/README.md#the-goal-a-codebase-that-is-a-search-oracle) asks of an oracle: say *where* when the answer is no.

For example, a refund is decided by a pure `DecideRefund(order, request, today)`, function-tested with one test per rule. If a component test then gets an error back from the component, *"cannot insert NULL into column `refunded_at`"*, while every `DecideRefund` test passes, the rule is fine and the mapping to the row is not.

**6. Component tests are cheaper than their reputation.**
Starting a database container takes seconds, once per test run. After that, a request that validates input and writes a row takes milliseconds. In my experience, a C# minimal API with Entity Framework starts in under half a second, and the containers can be kept running between test runs, so only the very first run pays for starting them. Slower than a mock, yes, but for a test that can find real faults. A fast test that proves nothing is not a bargain. And a component test is cheaper to keep than the mocks it replaces: it only changes when the component's behavior changes.

The common complaint about broad tests is speed. The common answer is to write fewer of them: that is what the [test pyramid](https://martinfowler.com/bliki/TestPyramid.html), and the shapes that followed it, encode. I'd rather fix the cause. Broad tests are slow mostly because they run one after another, and they run one after another because they share state: the same rows, the same simulator expectations. **Isolate each test** (its own data created through the component's API, its own customer or tenant, its own simulator setup) and the suite can run in parallel. Isolation also removes failures that depend on test order, which is how component tests become as deterministic as function tests.

**7. Without the mocks, the interfaces have no job.**
Apply [Chapter 1](../chapter1/README.md)'s [decisions-vs-ceremony test](../chapter1/README.md#enforce-decisions-not-ceremony) to the `IOrderRepository` next to its only implementation: remove it, and the reader loses nothing.

## Simulators

A simulator stands in for a system owned by someone else: a payment provider, a carrier, another team's service. It has three faces:

- **A replicated API.** The same endpoints and messages as the real system. This is what the component under test calls, and it can't tell the difference.
- **A setup API.** The test tells the simulator how to behave: "decline this card", "time out on the next call".
- **An assert API.** The test asks what the simulator received: "was exactly one refund requested, for this amount?"

The component test stays a black box on both sides. It drives the component through its API and the simulator through its setup and assert APIs, and touches the internals of neither.

A simulator is only as good as its likeness. **Contract tests** keep it honest: a small suite that sends the same requests to the simulator and to the real system (or its sandbox) and checks that both answer the same way. When the real system changes, the contract tests fail, instead of the component tests passing against a fiction.

## Persistence tests

A query that needs a second read to understand gets a name, a function of its own ([Chapter 7, row 9](../chapter7/README.md#objective-by-objective)). A named query gets a **persistence test**: the query, run against a real database, with nothing mocked. That test is also its documentation. Whoever reads it sees which rows go in and what comes out, without decoding the query's DSL.

This is not a fifth level next to function, component, product and solution. It tests one part of the shell, and the component tests still cover the same path end to end. It is also not the test *Why*, point 2 rejects: that one replaces the database with a mock, this one runs against the real database.

### Where a query lives

A query is declared at the deepest scope its users share, like anything else ([Axiom 9](../chapter2/axiom-09-connascence.md#definitions): high locality makes strong connascence tolerable). In a [vertical slice](../chapter6/02-vertical-slices.md), that is inside the function that uses it, or a class next to it in the same slice. Never a central package of one repository per table. Fragments that several queries really share, such as a condition, go in one place of their own, and only when they share knowledge, not just shape ([Axiom 8](../chapter2/axiom-08-cohesion.md#what-dry-is-for)).

Which of the two a query lands in depends on how well its DSL reads:

| | Simple query | Complex query, or a transaction over several writes |
|---|---|---|
| **C# with EF Core** | Inline, in the function that uses it. LINQ is the same language the code uses for every collection, so most queries read at first glance. | A static class next to it, with a function that takes the `DbContext`. |
| **Java with jOOQ** | A class next to it. jOOQ's DSL is shaped for SQL only, and its verbosity and quirks mean few queries read at first glance. | A class next to it. |

Only the named queries get persistence tests. An inline query is covered by the component tests of its path. The placement for each stack is a dated choice for an ADR (see *Open questions*).

### What a persistence test checks

Its subject is the mapping between the schema and the records, and the query's logic over rows. **The schema is the contract**, so the test writes the rows it needs directly and calls the query under test. The black-box rule of component tests doesn't apply here: the black box is the query, not the component. Seeding through the repository's own write function would hide a symmetric bug: a wrong column used in both directions makes a round trip pass.

It runs against a real database built by the real migrations, on a fresh container. In C# the EF model is the schema, and the migrations are generated from it. In Java the migrations define the schema and jOOQ's types are generated from a database those migrations built. If the code generator ran against a database that doesn't match the migrations, the compiler stays green and the query fails at runtime. Running the migrations in the test closes that gap.

A **migration test** is a persistence test whose subject is the upgrade: rows written in the old schema, the migrations run, the new query reads them. It can't create its data through the component's API anyway: the current API can't produce old-version state.

### Keeping the test a specification

Seeding rows takes plumbing: connections, inserts, running the migrations. Written in the test class, that plumbing pulls two good rules against each other:

- **Locality.** A helper belongs next to its caller, so reading a test never needs a jump.
- **Scannability.** A test class reads like a specification. Its tests are the table of contents, and each one shows start state, action and expected outcome. Anything between them interrupts it.

Grouping the helpers after the tests keeps the specification but loses locality, and they stay in the file, which tells the reader they need them to understand it. Putting them next to their callers restores locality but breaks the specification. The cause is not the number of methods. The file holds two levels of abstraction: *what* (which rows, which start state, what must survive the upgrade) and *how* (connections, statements, migrations). Locality is the right rule within one level. Between levels, the right tool is a boundary with a name: the reader trusts what it is called and doesn't read the rest.

So I move the how into a class of its own, next to the test class. The test class becomes the specification: scenario data, the call to the query, the assertions. The file boundary matches the abstraction boundary. In that class, a method with one caller is not a smell. It is part of the class's API.

```java
class OverdueOrdersQueryTests {

    @Test
    void returnsOpenOrderPastItsDueDate_andSkipsCancelledOne() {
        var dueDate = LocalDate.of(2026, 11, 1);
        var customerId = OrderRows.insertCustomer(db);
        var overdueId = OrderRows.insertOpenOrder(db, customerId, dueDate);
        OrderRows.insertCancelledOrder(db, customerId, dueDate);

        var orders = OverdueOrdersQuery.find(db, LocalDate.of(2026, 12, 1));

        assertThat(orders).extracting(Order::id).containsExactly(overdueId);
    }
}

final class OrderRows {

    static long insertOpenOrder(DSLContext db, long customerId, LocalDate dueDate) {
        return db.insertInto(ORDERS)
                 .set(ORDERS.CUSTOMER_ID, customerId)
                 .set(ORDERS.STATUS, "OPEN")
                 .set(ORDERS.DUE_DATE, dueDate)
                 .set(ORDERS.TOTAL, new BigDecimal("10.00")) // no test's outcome depends on it
                 .returning(ORDERS.ID)
                 .fetchOne()
                 .getId();
    }

    // insertCustomer, insertCancelledOrder, …
}
```

Four conditions keep the boundary honest:

- **Every value the outcome depends on is a parameter, passed from the test.** A helper may default only what no assertion depends on. This is the deepest-scope rule applied to a helper's signature: the dates above live in the test, the total lives in the helper.
- **Helpers are named for the row they write.** `insertCancelledOrder`, not `insertOrder(…, "CANCELLED")` hidden behind a generic name. The test's premise stays readable without opening the class.
- **Helpers don't assert and don't branch.** The expected outcome is part of the what. A custom assertion is fine only when its name states the expectation. A helper with an `if` hides part of the scenario.
- **One helper class per test class, by default.** A shared `TestUtils` couples tests to each other. Share a helper only when the knowledge is shared ([Axiom 8](../chapter2/axiom-08-cohesion.md#what-dry-is-for)).

What I don't use instead: a base test class hides the setup by inheritance ([Axiom 1](../chapter2/axiom-01-explicit-over-implicit.md)); a `#region` or IDE folding hides the how without naming the boundary; a C# `partial class` gives the file boundary but stays one class, so the boundary has no name. And when a helper is two lines and its name adds nothing to the call, I keep it in the test.

### When NOT to

- **The query reads at first glance.** In C#, most do. A persistence test for an inline `Where` over a `DbSet` documents nothing the code doesn't already say. The component test covers it.
- **The query hides a decision.** A `WHERE` that encodes a business rule is checked by its persistence test, but needing that test is also the signal to ask whether the rule belongs in the core, as a pure function over the rows.
- **A mocked database.** A persistence test against a mocked `DbContext` or `DSLContext` is the test *Why*, point 2 rejects. Without a real database it has nothing to check.

## C#/Java example

> **To do.** A controller using `DbContext` / `DSLContext` directly and calling a pure decision; the function tests for the decision; and a component test that hosts the service in-process, runs the database in a container, calls one endpoint and checks the result through the service's own API.

## Trade-offs & when NOT to

- **The setup is real work.** Containers, test data, simulators and their upkeep cost time, most of all in a component with many dependencies. Cheaper than its reputation, not free.
- **Large suites still add up.** Thousands of component tests are slow, however fast each one is. Keep them to the paths that matter, and push every decision down into function tests.
- **When logic has leaked into the shell.** A shell that branches on business conditions is no longer thin, and a failing component test no longer points anywhere useful. Wanting to test the shell alone is the signal. Move the logic into the core, as a pure function that returns actions ([Axiom 24](../chapter2/axiom-24-pure-functions-returning-actions.md)), and function-test it there. The use case still gets no test of its own.
- **Failures of the component's own dependencies are hard to trigger.** A simulator can be told to time out; a real database can't be asked, through the component's API, to drop the connection halfway through a request. These paths are few when the shell decides nothing: it fails fast ([Axiom 17](../chapter2/axiom-17-result.md#the-ladder-eliminate-then-return-then-fail-fast)). Where one matters, inject the fault between the component and its dependency, so the test stays a black box.
- **Some states are slow to reach through the API.** An order that is a year old, or in a rare state, takes several calls to build. That is the price of tests that don't depend on the schema.
- **Isolation is a discipline.** Every test creates its own data and its own simulator setup. One shared fixture or leftover row brings back order-dependent failures, and with them the serial runs.
- **Contract tests need the real thing.** They need access to the real system or its sandbox, and someone has to run them when the provider changes.
- **Timing and concurrency.** A component test can show that something goes wrong under load or interleaving without showing where, and a passing one can't show that nothing will. [Chapter 5](../chapter5/README.md#testing) says what each concurrency model adds to these tests.
- **Frameworks and libraries.** Infrastructure written once for many applications is a component of its own, with its own reason to change. It is shared, and covered by its own component tests.

## Scope

This chapter is about tests as code: what to test, at which level, and how. CI pipelines, test environments as infrastructure and deployment are out of scope, as they are for the whole book. Tool picks (Testcontainers, ASP.NET Core's in-process test host, WireMock and similar) are dated choices that belong in ADRs.

More to come: how a test is designed at each level.

## Open questions

- **Performance tests.** How to write them, and when they pay for what they cost. They measure how fast, not whether correct, so they are probably not a fifth level next to function, component, product and solution.
- **Where ADRs live.** Two dated choices wait for it, from *Persistence tests*: in C# with EF Core, simple queries stay inline as LINQ; in Java with jOOQ, every query lives in a class next to its caller, in the same slice.
- **Test design at each level.** The deepest-scope rule for a test's data and one nested test class per operation (a repository's reads and writes, say) come before *Keeping the test a specification*, which may then move into a file of its own with them.
- **Sources to verify before citing:** Dave Farley's four-layer acceptance tests (test cases written in a DSL, protocol drivers holding the how), Meszaros, *xUnit Test Patterns* (2007; Test Utility Method, Creation Method), and Freeman and Pryce, *Growing Object-Oriented Software, Guided by Tests* (2009; test data builders), as lineage for *Keeping the test a specification*. Gary Bernhardt, *Boundaries* (SCNA 2012), unit-test the core and integration-test the shell (his *Functional Core, Imperative Shell* screencast is verified and cited in [Axiom 13](../chapter2/axiom-13-impureim.md)); Spotify's "testing honeycomb" (2018); Martin Fowler, *On the Diverse And Fantastical Shapes of Testing* (2021), on what "unit" means.

## References

[1] **Martin Fowler**, *Mocks Aren't Stubs*, martinfowler.com, 2007. Classical testing uses real objects where it can; mockist testing checks the calls a unit makes, which couples the test to how the unit is written.
<https://martinfowler.com/articles/mocksArentStubs.html>

---

← Previous: [Chapter 3 — Readability](../chapter3/README.md) · Next: [Chapter 5 — Concurrency](../chapter5/README.md) →
