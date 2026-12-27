# Formatting

> "Gofmt's style is no one's favorite, yet gofmt is everyone's favorite."
> — Rob Pike [1]

Formatting is how code sits on the page: blank lines, indentation, where a line breaks, where a type goes.

Most formatting debates are about taste, and any consistent answer will do. A few choices are not, because they change what a reader sees at a glance. This file separates the two.

> **Work in progress.** Which tools apply these rules, and this book's own examples, are still to do (see *Open questions*).

---

## The two tests

A formatting choice matters when it passes at least one of these:

1. **Does the layout show the structure?** A reader sees the shape of the code before reading a word of it. When the shape matches the meaning, the first glance is already right.
2. **Does one change touch one line?** Adding a parameter should show up in a diff as one added line, not as five changed ones.

When a choice passes neither, it doesn't matter which way it goes (see *What doesn't matter*).

---

## What matters

### Blank lines separate thoughts

A blank line says "a new thought starts here". Lines without one between them belong together.

- **One blank line between steps,** never two. In an [Impureim sandwich](../chapter2/axiom-14-impureim.md), the gather, decide and act steps are three paragraphs.
- **No blank line inside a step.** A value named for the next line sits right above that line.
- **What is read together sits together.** A private helper goes below the function that calls it, so the file reads from top to bottom.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public async Task PriceOrderAsync(OrderId id)
{
    var cart = await cartStore.GetAsync(id);
    var rules = await rulesStore.GetAsync(cart.CustomerId);

    var priced = CalculatePrice(cart, rules);

    await orderStore.SaveAsync(priced);
    logger.LogOrderPriced(priced.Id);
}
```

</td>
<td>

```java
public void priceOrder(OrderId id) {
    var cart = cartStore.get(id);
    var rules = rulesStore.get(cart.customerId());

    var priced = calculatePrice(cart, rules);

    orderStore.save(priced);
    OrderLogs.logOrderPriced(logger, priced.id());
}
```

</td>
</tr>
</table>

With a blank line after every statement, the three steps disappear. With none at all, the reader has to find them.

### No function calls as arguments

Code reads from top to bottom. A call inside an argument list has to be read from the inside out.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// Don't
SendInvoice(FindCustomer(order.CustomerId), CalculateTotal(order.Lines, FindTaxRate(order.Country)));

// Do
var customer = FindCustomer(order.CustomerId);
var taxRate = FindTaxRate(order.Country);
var total = CalculateTotal(order.Lines, taxRate);
SendInvoice(customer, total);
```

</td>
<td>

```java
// Don't
sendInvoice(findCustomer(order.customerId()), calculateTotal(order.lines(), findTaxRate(order.country())));

// Do
var customer = findCustomer(order.customerId());
var taxRate = findTaxRate(order.country());
var total = calculateTotal(order.lines(), taxRate);
sendInvoice(customer, total);
```

</td>
</tr>
</table>

Each value gets a name, the order of the calls is the order of the lines, and a debugger can stop between them.

When one of the calls has an effect, this is more than formatting: the nested call hides the effect. That part is a rule of its own ([Axiom 13](../chapter2/axiom-13-pattern-matching.md#convention-match-on-a-named-value-never-on-an-inline-call)). Here the reason is only the reading order.

Variables, literals, member access (`order.Lines`, or a record's `order.lines()` in Java) and lambdas are fine as arguments: there is nothing to read from the inside out.

### Parameters: all on one line, or one per line

This holds for signatures and for calls. Either everything fits on the line of the function's name, or every parameter gets its own line. Never a mix.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// Don't: some up, some down
var quote = ChooseQuote(order, quotes,
    today, maximumPrice);

// Don't: the first one up, the rest below
var quote = ChooseQuote(order,
                        quotes,
                        today,
                        maximumPrice);

// Do
var quote = ChooseQuote(order, quotes, today, maximumPrice);

// Do, when it doesn't fit
var quote = ChooseQuote(
    order,
    quotes,
    today,
    maximumPrice);
```

</td>
<td>

```java
// Don't: some up, some down
var quote = chooseQuote(order, quotes,
    today, maximumPrice);

// Don't: the first one up, the rest below
var quote = chooseQuote(order,
                        quotes,
                        today,
                        maximumPrice);

// Do
var quote = chooseQuote(order, quotes, today, maximumPrice);

// Do, when it doesn't fit
var quote = chooseQuote(
    order,
    quotes,
    today,
    maximumPrice);
```

</td>
</tr>
</table>

One per line is a list, and the eye counts a list without reading it. In a mix, a parameter is easy to miss. The second "don't" also ties every line to the length of the function's name: rename the function, and all of them move.

### One indentation distance

Every level is indented by the same distance, whether it is a block or the rest of a broken line. I use four spaces.

Some styles use two distances. Google's Java style indents a block by two spaces and a continuation line by "at least +4" [2]. Android's uses four for blocks and eight for line wraps [3], and `google-java-format` offers both pairs [4]. Microsoft's C# conventions use one: four for both [5].

The second distance has a purpose: it keeps wrapped parameters apart from the body below them. But then depth no longer means nesting, and the reader has to work out which kind of step each one is. A brace or a parenthesis on its own line can do the same job:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public static Quote ChooseQuote(
    Order order,
    IReadOnlyList<Quote> quotes,
    DateOnly today)
{
    var valid = FindValidQuotes(quotes, today);
    return FindCheapest(valid, order);
}
```

</td>
<td>

```java
public static Quote chooseQuote(
    Order order,
    List<Quote> quotes,
    LocalDate today
) {
    var valid = findValidQuotes(quotes, today);
    return findCheapest(valid, order);
}
```

</td>
</tr>
</table>

In C#, the opening brace is already on its own line. In Java, the closing parenthesis has to go there.

### One link of a chain per line

From the second call on, each link of a fluent chain gets its own line, starting with the dot.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// Don't
var names = orders.Where(o => o.IsOpen).OrderBy(o => o.DueDate).Select(o => o.CustomerName).ToList();

// Do
var names = orders
    .Where(o => o.IsOpen)
    .OrderBy(o => o.DueDate)
    .Select(o => o.CustomerName)
    .ToList();
```

</td>
<td>

```java
// Don't
var names = orders.stream().filter(o -> o.isOpen()).sorted(comparing(Order::dueDate)).map(o -> o.customerName()).toList();

// Do
var names = orders.stream()
    .filter(o -> o.isOpen())
    .sorted(comparing(Order::dueDate))
    .map(o -> o.customerName())
    .toList();
```

</td>
</tr>
</table>

A chain is a list of steps ([Axiom 12](../chapter2/axiom-12-higher-order-functions.md)), so it is laid out as one. Adding, removing or reordering a step changes only its line. A single call, `name.Trim()`, stays where it is.

### Similar lines start the same way

When several lines do the same kind of thing, start them the same way, at the same indentation. They form a column, and the eye runs down it without reading every word.

`var` does this for a group of values:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// Don't
ShoppingCart cart = LoadCart(id);
IReadOnlyList<PricingRule> rules = LoadRules(cart.CustomerId);
DateOnly deliveryDate = ChooseDeliveryDate(cart);

// Do
var cart = LoadCart(id);
var rules = LoadRules(cart.CustomerId);
var deliveryDate = ChooseDeliveryDate(cart);
```

</td>
<td>

```java
// Don't
ShoppingCart cart = loadCart(id);
List<PricingRule> rules = loadRules(cart.customerId());
LocalDate deliveryDate = chooseDeliveryDate(cart);

// Do
var cart = loadCart(id);
var rules = loadRules(cart.customerId());
var deliveryDate = chooseDeliveryDate(cart);
```

</td>
</tr>
</table>

With `var`, every name starts in the same place, so the three lines read as a list of names. With explicit types, each name starts somewhere else, and the longest type draws the most attention.

One parameter per line and one link per line, above, make the same pattern: a straight left edge, with one thing on each line. There is less noise because the only thing that changes from line to line is what matters.

### A nested type is private to its file

A type may nest inside another only when it is private and only its file uses it. Once another file or a test needs it, it gets a file of its own.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// Don't: nested, but not private
public static class EventTracking
{
    internal sealed record Window(
        DateTimeOffset StartedAt, int CountAtStart);
}

// Report.cs
static double CalculateRate(EventTracking.Window window, …)

// Do: only EventTracking opens and closes a window
public static class EventTracking
{
    private sealed record Window(
        DateTimeOffset StartedAt, int CountAtStart);
}
```

</td>
<td>

```java
// Don't: nested, but not private
public final class EventTracking {
    record Window(
        Instant startedAt, int countAtStart) {}
}

// Report.java
static double calculateRate(EventTracking.Window window, …)

// Do: only EventTracking opens and closes a window
public final class EventTracking {
    private record Window(
        Instant startedAt, int countAtStart) {}
}
```

</td>
</tr>
</table>

The place says who uses the type. A private nested one sits next to the only code that reads it: changing it can't break anything outside the file, and the compiler guarantees it. A type with a file of its own says the opposite, that others may depend on it. Giving a private detail its own file sends the reader looking for users that don't exist. Nesting a shared type hides it inside a file whose name doesn't mention it.

In Java, a nested type is a `private` record or enum, or a `private static` class. Without `static`, a nested class also holds a reference to the object around it, which is a hidden input ([Axiom 1](../chapter2/axiom-01-explicit-over-implicit.md)).

Two kinds of nested types are not private, and are fine:

- **The cases of a [discriminated union](../chapter2/axiom-23-discriminated-unions.md).** The parent and its cases are read as one type, so the cases may nest in the parent: `ClearDatabaseError.DatabaseNotFound`.
- **Test classes,** one per function ([Chapter 4](../chapter4/02-readable-tests.md#a-test-name-states-a-fact)). The test runner has to see them. In JUnit they are `@Nested` classes, which can't be `static`.

---

## What doesn't matter

Pick one of each, let a tool apply it, and never discuss it in a review:

- **Braces** on the same line or on the next. Follow the language's habit.
- **Two spaces or four,** tabs or spaces. What matters is that there is one distance.
- **The exact line length.** 100 or 120 both work. What matters is what happens when a line doesn't fit.
- **The order of imports.**

The tool's choice is better than mine here, because it ends the discussion. That is the point of Pike's line about `gofmt`.

---

## Trade-offs & when NOT to

- **More lines.** One parameter and one link per line make files longer. I accept that: a long file that can be scanned is faster to read than a short one that can't.
- **More names.** Naming every argument means finding a name for each value. When none comes to mind, see [Naming](01-naming.md#when-no-name-comes).
- **An existing codebase has a style.** Keep it. Two styles in one repository are worse than either one. If you do change it, reformat everything in one commit that does nothing else.
- **The formatter disagrees.** `google-java-format` keeps line breaks and continuation indents "deliberately not configurable" [4]. If your team already uses it, use its layout and drop the rules here that it contradicts. A rule a tool applies beats a better one that people have to remember.
- **`var` hides the type.** The names have to carry the meaning: `LoadCart` says what comes back, `Load` doesn't ([Naming](01-naming.md#what-to-leave-out)). When neither name can say it, write the type.

---

## Open questions

- **This book's own examples.** Some break these rules, for example by nesting calls, partly because C# and Java sit side by side in narrow columns. Should they follow these rules, or is a printed example a different case?
- **Constructions as arguments.** `new Running(new Connecting(1))` is read from the inside out too, but it only wraps values. Does the rule cover it?
- **Braces around a single statement.** Always writing them passes the second test: adding a statement changes no other line. The examples in this book often leave them out.
- **Tools.** Which formatter or analyzer can check each rule in C# and in Java? The choice belongs in an ADR.
- **The coding rules.** The [C#](../chapter2/coding-rules-csharp.md) and [Java](../chapter2/coding-rules-java.md) files have the rule for nested types. Should they get the others too, or do those go in a file of their own?

---

## References

[1] **Rob Pike**, *Go Proverbs*, Gopherfest SV, 2015.
<https://go-proverbs.github.io/>

[2] **Google**, *Google Java Style Guide*, sections 4.2 (block indentation) and 4.5.2 (continuation lines).
<https://google.github.io/styleguide/javaguide.html>

[3] **Android Open Source Project**, *AOSP Java code style for contributors*: "We use four (4) space indents for blocks and never tabs" and "We use eight (8) space indents for line wraps, including function calls and assignments."
<https://source.android.com/docs/setup/contribute/code-style>

[4] **google-java-format**, README. With `--aosp`, "it indents blocks by 4 spaces and continuation lines by 8, instead of 2 and 4."
<https://github.com/google/google-java-format>

[5] **Microsoft**, *.NET coding conventions*: "Use four spaces for indentation", and for continuation lines, "indent them one tab stop (four spaces)".
<https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions>

### Sources to verify

- **Robert C. Martin**, *Clean Code*, Prentice Hall, 2008, the chapter on formatting. Several rules here follow its advice: blank lines between concepts, related code kept close, callers above the functions they call. Paraphrased, not yet checked against the book.

---

← Previous: [Naming](01-naming.md) · [Chapter 3 Contents](README.md) · Next: [Chapter 4 — Testing](../chapter4/README.md) →
