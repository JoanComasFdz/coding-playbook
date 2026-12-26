# Readable tests

A test is read more often than it is written: when it fails, and when someone wants to know what the code does. Both readers ask the same question. **Can I tell what this test says without opening anything else?**

The name answers it first, then the body.

---

## A test name states a fact

[Chapter 3](../chapter3/01-naming.md) names a function for its caller. A test has no caller. Its name is read in a failure report, or by someone scanning the class to learn what the code does. So the name is not an order, it is a fact: **a situation and its outcome** [1].

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public class DecideRefundTests
{
    [Fact]
    public void PaidOrder_InsideRefundWindow_IsRefunded() { … }

    [Fact]
    public void PaidOrder_AfterRefundWindow_IsRejected() { … }
}
```

</td>
<td>

```java
class DecideRefundTests {

    @Test
    void paidOrder_insideRefundWindow_isRefunded() { … }

    @Test
    void paidOrder_afterRefundWindow_isRejected() { … }
}
```

</td>
</tr>
</table>

- **Name the situation and the outcome.** When the test fails, the report already says which rule broke. When a situation is missing from the list, so is its test.
- **The function goes in the class name.** Repeated in every test, it says nothing new, and renaming the function means renaming them all [2]. When one file tests several functions, nest one class per function.
- **Say the outcome as the domain says it.** `IsRejected`, not `ReturnsFalse`.
- **Underscores separate the parts,** not every word.
- **Leave out `Test`, `Should` and `Given`.** They are the same on every test.
- **`And` between two outcomes is a question:** are these two tests [3]?

### The subject changes with the level

| Test | The name talks about | Example |
|---|---|---|
| Function | The rule | `PaidOrder_InsideRefundWindow_IsRefunded` |
| Component | What the caller of its API sees | `RefundingAnOrderTwice_IsRejected` |
| Product, solution | What the user achieves | `CustomerGetsTheMoneyBack_AfterReturningAnOrder` |

The [level](01-what-to-test.md#name-tests-by-what-they-test) itself is not in the name. The project or folder says it.

### Other conventions

- **The function in every name:** `DecideRefund_OrderAfterWindow_ReturnsRejected`. Osherove's convention [4], and the one I used for years. Nothing gets forgotten, because the name has a slot for each part. The class name keeps that benefit without the repetition.
- **A plain sentence:** `Delivery_with_a_past_date_is_invalid`. Khorikov's [2]. It reads best aloud. I keep the separate parts because they show at a glance when the situation or the outcome is missing.
- **`Should…`,** from behavior-driven development [5]. It keeps the test about one class, and invites the reader to ask whether the code really should. A fact is shorter, and it is what the test asserts.

### When NOT to

- **A general-purpose function with no domain behind it.** `Trim_EmptyString_ReturnsEmpty` is fine: the function is the subject.
- **A codebase that already has another convention.** Being consistent matters more than which one it is.

Nothing checks a test's name, so it can be false. Some authors conclude that names matter little: Seemann calls them "the least important part of a test" [6], and Fields calls them "glorified comments" [7]. I'd still write a good one, because it is the first thing a failure shows. When the name and the assertion disagree, find out which one is right before changing either.

---

## Keeping the test a specification

Every test needs a start state, and building it takes plumbing. [Persistence tests](01-what-to-test.md#persistence-tests) show it best: seeding rows takes connections, inserts and running the migrations. Written in the test class, that plumbing pulls two good rules against each other:

- **Locality.** A helper belongs next to its caller, so reading a test never needs a jump.
- **Scannability.** A test class reads like a specification. Its tests are the table of contents, and each one shows start state, action and expected outcome. Anything between them interrupts it.

Grouping the helpers after the tests keeps the specification but loses locality, and they stay in the file, which tells the reader they need them to understand it. Putting them next to their callers restores locality but breaks the specification. The cause is not the number of methods. The file holds two levels of abstraction: *what* (which rows, which start state, what must survive the upgrade) and *how* (connections, statements, migrations). Locality is the right rule within one level. Between levels, the right tool is a boundary with a name: the reader trusts what it is called and doesn't read the rest.

So I move the how into a class of its own, next to the test class. The test class becomes the specification: scenario data, the call to the query, the assertions. The file boundary matches the abstraction boundary. In that class, a method with one caller is not a smell. It is part of the class's API.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public class OverdueOrdersQueryTests
{
    [Fact]
    public void ReturnsOpenOrderPastItsDueDate_AndSkipsCancelledOne()
    {
        var dueDate = new DateOnly(2026, 11, 1);
        var customerId = OrderRows.InsertCustomer(db);
        var overdueId = OrderRows.InsertOpenOrder(
            db, customerId, dueDate);
        OrderRows.InsertCancelledOrder(db, customerId, dueDate);

        var orders = OverdueOrdersQuery.Find(
            db, new DateOnly(2026, 12, 1));

        Assert.Equal([overdueId], orders.Select(o => o.Id));
    }
}

internal static class OrderRows
{
    public static long InsertOpenOrder(
        OrdersDbContext db, long customerId, DateOnly dueDate)
    {
        var row = new OrderRow
        {
            CustomerId = customerId,
            Status = "OPEN",
            DueDate = dueDate,
            // no test's outcome depends on it
            Total = 10.00m
        };
        db.Orders.Add(row);
        db.SaveChanges();
        return row.Id;
    }

    // InsertCustomer, InsertCancelledOrder, …
}
```

</td>
<td>

```java
class OverdueOrdersQueryTests {

    @Test
    void returnsOpenOrderPastItsDueDate_andSkipsCancelledOne() {
        var dueDate = LocalDate.of(2026, 11, 1);
        var customerId = OrderRows.insertCustomer(db);
        var overdueId = OrderRows.insertOpenOrder(
            db, customerId, dueDate);
        OrderRows.insertCancelledOrder(db, customerId, dueDate);

        var orders = OverdueOrdersQuery.find(
            db, LocalDate.of(2026, 12, 1));

        assertThat(orders)
            .extracting(Order::id)
            .containsExactly(overdueId);
    }
}

final class OrderRows {

    static long insertOpenOrder(
            DSLContext db, long customerId, LocalDate dueDate) {
        return db.insertInto(ORDERS)
            .set(ORDERS.CUSTOMER_ID, customerId)
            .set(ORDERS.STATUS, "OPEN")
            .set(ORDERS.DUE_DATE, dueDate)
            // no test's outcome depends on it
            .set(ORDERS.TOTAL, new BigDecimal("10.00"))
            .returning(ORDERS.ID)
            .fetchOne()
            .getId();
    }

    // insertCustomer, insertCancelledOrder, …
}
```

</td>
</tr>
</table>

Four conditions keep the boundary honest:

- **Every value the outcome depends on is a parameter, passed from the test.** A helper may default only what no assertion depends on. This is the deepest-scope rule applied to a helper's signature: the dates above live in the test, the total lives in the helper.
- **Helpers are named for the row they write.** `insertCancelledOrder`, not `insertOrder(…, "CANCELLED")` hidden behind a generic name. The test's premise stays readable without opening the class.
- **Helpers don't assert and don't branch.** The expected outcome is part of the what. A custom assertion is fine only when its name states the expectation. A helper with an `if` hides part of the scenario.
- **One helper class per test class, by default.** A shared `TestUtils` couples tests to each other. Share a helper only when the knowledge is shared ([Axiom 9](../chapter2/axiom-09-cohesion.md#what-dry-is-for)).

What I don't use instead: a base test class hides the setup by inheritance ([Axiom 1](../chapter2/axiom-01-explicit-over-implicit.md)); a `#region` or IDE folding hides the how without naming the boundary; a C# `partial class` gives the file boundary but stays one class, so the boundary has no name. And when a helper is two lines and its name adds nothing to the call, I keep it in the test.

---

## Assert the case directly

A test doesn't need `Match` to look at a [`Result`](../chapter2/axiom-18-result.md) or a [union](../chapter2/axiom-23-discriminated-unions.md): the branch for the other case could only throw, and the assertion already fails there. Compare the whole value when you know it. Assert only the case when the rest doesn't matter.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// Know the value: compare all of it
Assert.Equal(new Success<int, string>(42), result);

// Only the case matters
Assert.IsType<Success<int, string>>(result);
```

</td>
<td>

```java
// Know the value: compare all of it
assertEquals(new Success<Integer, String>(42), result);

// Only the case matters
assertInstanceOf(Success.class, result);
```

</td>
</tr>
</table>

In production code the same type check is a problem, because the other case disappears without a word ([Axiom 13](../chapter2/axiom-13-pattern-matching.md#switch-or-match)). In a test, it fails the test.

---

## Open questions

- **Test design at each level.** Still to come: the deepest-scope rule for a test's data, and one nested test class per operation (a repository's reads and writes, say).
- **Sources to verify before citing,** as lineage for *Keeping the test a specification*: Dave Farley's four-layer acceptance tests (test cases written in a DSL, protocol drivers holding the how), Meszaros, *xUnit Test Patterns* (2007; Test Utility Method, Creation Method), and Freeman and Pryce, *Growing Object-Oriented Software, Guided by Tests* (2009; test data builders).

---

## References

[1] **Andrew Trenk**, *Testing on the Toilet: Writing Descriptive Test Names*, Google Testing Blog, 2014. A test's name should contain "both the scenario being tested and the expected outcome", whichever pattern it follows.
<https://testing.googleblog.com/2014/10/testing-on-toilet-writing-descriptive.html>

[2] **Vladimir Khorikov**, *You are naming your tests wrong!*, Enterprise Craftsmanship, 2019. Leaves the method's name out of the test's, except for utility code, and states a fact ("is") instead of a wish ("should be"). The delivery example is his.
<https://enterprisecraftsmanship.com/posts/you-naming-tests-wrong/>

[3] **Titus Winters, Tom Manshreck and Hyrum Wright** (eds.), *Software Engineering at Google*, O'Reilly, 2020, chapter 12, *Unit Testing*: "if you need to use the word "and" in a test name, there's a good chance that you're actually testing multiple behaviors". It also accepts many naming strategies "so long as they're used consistently within a single test class".
<https://abseil.io/resources/swe-book/html/ch12.html>

[4] **Roy Osherove**, *Naming standards for unit tests*, 2005. The unit of work, the state under test and the expected behavior, separated by underscores.
<https://osherove.com/blog/2005/4/3/naming-standards-for-unit-tests.html>

[5] **Dan North**, *Introducing BDD*, 2006.
<https://dannorth.net/blog/introducing-bdd/>

[6] **Mark Seemann**, *Some thoughts on naming tests*, 2022. The body is an executable specification, so it matters more than the name.
<https://blog.ploeh.dk/2022/06/13/some-thoughts-on-naming-tests/>

[7] **Jay Fields**, *Testing: The Value of Test Names*, 2008.
<http://blog.jayfields.com/2008/05/testing-value-of-test-names.html>

---

← Previous: [What to test](01-what-to-test.md) · [Chapter 4 Contents](README.md) · Next: [Chapter 5 — Concurrency](../chapter5/README.md) →
