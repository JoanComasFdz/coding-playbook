# Rules Across Several Objects

> *If `Order` has no methods, who protects its rules?*

> **Draft.** The core's half is here: where the rules live. The shell's half, loading and saving the whole value in one transaction, waits for [*Immutable data persistence*](01-immutable-data-persistence.md).

**The short answer:** a pure function that takes the whole order and returns the whole new order, or a failure. A rule about one value lives in that value's type ([Axiom 20](../chapter2/axiom-20-value-objects.md)). A rule about several objects lives in the functions over the value that holds them all.

DDD calls that group an **aggregate**: entities and value objects treated as one unit, with rules that always hold across the whole group.

## Problem / forces

- **Some rules belong to no single object.** "An order has at most 100 lines" is about the order and its lines together. No `OrderLine` can check it.
- **The usual home for such a rule is gone.** In object-oriented code, `Order` hides its list of lines, and `order.AddLine(…)` guards it. Here the data is immutable and has no methods ([Axiom 3](../chapter2/axiom-03-data-is-not-behavior.md)).
- **Everyone can see the data.** Without a clear home, every caller could check the rule in its own way, or forget it.

## What I do today

- **One immutable value holds the group.** The `Order` record holds its `OrderLine` records ([Axiom 4](../chapter2/axiom-04-immutability.md)).
- **Pure functions over that value hold the rules.** They take the whole `Order` and return a new one, or a failure ([Axiom 7](../chapter2/axiom-07-pure-functions.md), [Axiom 18](../chapter2/axiom-18-result.md)). Nothing else checks the group's rules.
- **Change the whole value, never a child alone.** Don't build a changed `OrderLine` and slot it back into the `Order` yourself: that skips the function where the rules live. This is what DDD's "go through the root" means once there are no methods.
- **Save what you checked.** The shell loads the whole `Order`, calls one function, and saves the whole result in one transaction. The rule was checked against everything it depends on, so all of it has to be saved together.
- **Point at other groups by ID.** An `Order` holds a `CustomerId`, not a `Customer` ([Axiom 20](../chapter2/axiom-20-value-objects.md#identity-and-typed-ids)). Each group stays small and independent.
- **Keep the group small.** A large one is slow to load, and two users are more likely to change it at the same time. If two rules don't have to be true at the same instant, split them into two groups.

For a longer lifecycle, the function returns events or actions instead of the new value. That is the Decider of [Axiom 25](../chapter2/axiom-25-pure-functions-returning-actions.md) and the state machine of [Axiom 26](../chapter2/axiom-26-state-machines.md).

## Why

- **One place per rule.** The question "where is the limit of 100 lines?" has one answer ([Axiom 9](../chapter2/axiom-09-cohesion.md)).
- **The function sees everything it needs.** It gets the whole value, so it can check a rule that spans several children before it returns.
- **It is tested without a database.** An order goes in, an order or a failure comes out ([Chapter 4](../chapter4/01-what-to-test.md)).

## C#/Java example

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public sealed record OrderLine(ProductId Product, int Quantity, Money UnitPrice);
public sealed record Order(OrderId Id, CustomerId Customer, IReadOnlyList<OrderLine> Lines);

// The only way to "change" an Order: whole value in, whole value out (or a failure).
public static Result<Order, string> AddLine(Order order, OrderLine line)
{
    if (line.Quantity <= 0)
        return new Failure<Order, string>("quantity must be positive");
    if (order.Lines.Count >= 100)
        return new Failure<Order, string>("an order cannot have more than 100 lines");

    return new Success<Order, string>(order with { Lines = [.. order.Lines, line] });
}
```

</td>
<td>

```java
public record OrderLine(ProductId product, int quantity, Money unitPrice) {}
public record Order(OrderId id, CustomerId customer, List<OrderLine> lines) {}

// The only way to "change" an Order: whole value in, whole value out (or a failure).
public static Result<Order, String> addLine(Order order, OrderLine line) {
    if (line.quantity() <= 0)
        return new Failure<>("quantity must be positive");
    if (order.lines().size() >= 100)
        return new Failure<>("an order cannot have more than 100 lines");

    var newLines = Stream.concat(order.lines().stream(), Stream.of(line)).toList();
    return new Success<>(new Order(order.id(), order.customer(), newLines));
}
```

</td>
</tr>
</table>

The rule about one line (its quantity) is checked here to keep the example short. It belongs in a `Quantity` type, and then `AddLine` checks only the rule about the group.

## Trade-offs & when NOT to

- **The compiler doesn't force callers through the function.** `Order` is a public record, so code can still build one with 101 lines. A method on a class with private state closes that door. A type whose only way in is a [smart constructor](../chapter2/axiom-20-value-objects.md) closes it too, and is worth it when a wrong order would be expensive.
- **The whole group is loaded to change one part of it.** That is the price of checking a rule against everything it depends on. When it hurts, the group is probably too large.
- **Two changes at the same time.** Both load the same order, both pass the check, and the second one overwrites the first. The function can't see that. The shell needs a version check ([Chapter 5](../chapter5/04-shared-state.md#in-the-database-version-checked-writes)).
- **When no rule spans the objects,** there is no group. Load and save them on their own.
- **A rule that spans two groups and must hold at every instant** needs both in one transaction, or it means they are really one group. If it can become true a little later, that is a saga or a process manager, which is out of scope for this book.

## What might change tomorrow

- How the load and the save look, once [*Immutable data persistence*](01-immutable-data-persistence.md) is written.
- Whether the smart constructor should be the default for the whole group, not the exception.
