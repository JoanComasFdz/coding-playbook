# Rules Across Several Objects

> *If `Order` has no methods, who protects its rules?*

> **Draft.** The core's half is here: where the rules live. The shell's half, loading and saving the whole value in one transaction, waits for [*Immutable data persistence*](01-immutable-data-persistence.md).

**The short answer:** its type. `Order` holds its lines, and the only way to build one is a `Parse` that checks the rules of the whole group. This is what [Axiom 20](../chapter2/axiom-20-value-objects.md) does for one value, applied to several. To change an order, a pure function builds a new one, through the same `Parse`.

DDD calls that group an **aggregate**: entities and value objects treated as one unit, with rules that always hold across the whole group.

## Problem / forces

- **Some rules belong to no single object.** "An order has at most 100 lines" is about the order and its lines together. No `OrderLine` can check it.
- **The usual home for such a rule is gone.** In object-oriented code, `Order` hides its list of lines, and `order.AddLine(…)` guards it. Here the data is immutable and has no methods ([Axiom 3](../chapter2/axiom-03-data-is-not-behavior.md)).
- **Everyone can see the data.** Without a clear home, every caller could check the rule in its own way, or forget it.

## What I do today

- **One immutable value holds the group.** The `Order` holds its `OrderLine` records ([Axiom 4](../chapter2/axiom-04-immutability.md)).
- **If the group has a rule, its constructor is private.** The only way in is a `Parse` that checks the rule and returns a `Result` ([Axiom 20](../chapter2/axiom-20-value-objects.md), [Axiom 18](../chapter2/axiom-18-result.md)). So an `Order` that breaks the rule can't exist, not even one loaded from the database.
- **If it has none, a plain record is enough.** `OrderLine` has no rule of its own: its `Quantity` already checked itself.
- **Pure functions change it.** They take the whole `Order` and return a new one, or a failure ([Axiom 7](../chapter2/axiom-07-pure-functions.md)). A line is never changed alone: the new order goes through `Parse`, so the rule is checked again. This is what DDD's "go through the root" means once there are no methods.
- **A rule about the change itself goes in the function.** "At most 100 lines" is about what an order is, so it lives in `Parse`. "No new lines once it has shipped" is about adding, so it would live in `AddLine`.
- **Save what you checked.** The shell loads the whole `Order`, calls one function, and saves the whole result in one transaction. The rule was checked against everything it depends on, so all of it has to be saved together.
- **Point at other groups by ID.** An `Order` holds a `CustomerId`, not a `Customer` ([Axiom 20](../chapter2/axiom-20-value-objects.md#identity-and-typed-ids)). Each group stays small and independent.
- **Keep the group small.** A large one is slow to load, and two users are more likely to change it at the same time. If two rules don't have to be true at the same instant, split them into two groups.

For a longer lifecycle, the function returns events or actions instead of the new value. That is the Decider of [Axiom 25](../chapter2/axiom-25-pure-functions-returning-actions.md) and the state machine of [Axiom 26](../chapter2/axiom-26-state-machines.md).

## Why

- **One place per rule.** The question "where is the limit of 100 lines?" has one answer ([Axiom 9](../chapter2/axiom-09-cohesion.md)).
- **Nobody can forget the check.** Building the value and checking it are one step. A public constructor would leave it to each caller to remember `AddLine` ([Axiom 2](../chapter2/axiom-02-hard-to-misuse.md)).
- **`Parse` sees everything it needs.** It gets the whole group, so it can check a rule that spans several children.
- **It is tested without a database.** An order goes in, an order or a failure comes out ([Chapter 4](../chapter4/01-what-to-test.md)).

## C#/Java example

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public sealed record OrderLine(
    ProductId Product,
    Quantity Quantity,
    Money UnitPrice);

// Equals and GetHashCode: left out here.
public sealed record Order
{
    public OrderId Id { get; }
    public CustomerId Customer { get; }
    public IReadOnlyList<OrderLine> Lines { get; }

    private Order(
        OrderId id,
        CustomerId customer,
        IReadOnlyList<OrderLine> lines)
    {
        Id = id;
        Customer = customer;
        Lines = lines;
    }

    // The only way in, and the home of the rule.
    public static Result<Order, string> Parse(
        OrderId id,
        CustomerId customer,
        IReadOnlyList<OrderLine> lines)
    {
        if (lines.Count > 100)
            return new Failure<Order, string>(
                "an order cannot have more than 100 lines");

        return new Success<Order, string>(
            new Order(id, customer, [.. lines]));
    }
}

public static class Orders
{
    // Whole value in, whole value out, or a failure.
    public static Result<Order, string> AddLine(
        Order order,
        OrderLine line) =>
        Order.Parse(
            order.Id,
            order.Customer,
            [.. order.Lines, line]);
}
```

</td>
<td>

```java
public record OrderLine(
    ProductId product,
    Quantity quantity,
    Money unitPrice
) {}

// equals and hashCode: left out here.
public final class Order {
    private final OrderId id;
    private final CustomerId customer;
    private final List<OrderLine> lines;

    private Order(
        OrderId id,
        CustomerId customer,
        List<OrderLine> lines
    ) {
        this.id = id;
        this.customer = customer;
        this.lines = lines;
    }

    public OrderId id() { return id; }
    public CustomerId customer() { return customer; }
    public List<OrderLine> lines() { return lines; }

    // The only way in, and the home of the rule.
    public static Result<Order, String> parse(
        OrderId id,
        CustomerId customer,
        List<OrderLine> lines
    ) {
        if (lines.size() > 100)
            return new Failure<>(
                "an order cannot have more than 100 lines");

        return new Success<>(
            new Order(id, customer, List.copyOf(lines)));
    }
}

public final class Orders {
    private Orders() {}

    // Whole value in, whole value out, or a failure.
    public static Result<Order, String> addLine(
        Order order,
        OrderLine line
    ) {
        var lines = Stream.concat(
            order.lines().stream(),
            Stream.of(line)).toList();

        return Order.parse(
            order.id(), order.customer(), lines);
    }
}
```

</td>
</tr>
</table>

Outside `Order`, a constructor call with 101 lines doesn't compile, and in C# neither does `order with { Lines = … }`. In Java, `Order` is a `final class`, because a record can't have a private constructor ([Axiom 20](../chapter2/axiom-20-value-objects.md#definitions)). Two orders are equal when their IDs are, so the equality members that the example leaves out compare only the ID ([Axiom 20](../chapter2/axiom-20-value-objects.md#identity-and-typed-ids)).

## Trade-offs & when NOT to

- **More code than a record.** A private constructor and a `Parse`, and in Java the accessors too. That is why only a group with a rule gets them.
- **Loading can fail in one more way.** An order read from the database goes through `Parse`, so the shell has to handle a `Failure`. It matters most when a rule gets stricter: old orders that broke no rule when they were saved no longer load. Decide what happens to them before you change the rule.
- **Every change checks everything again.** `AddLine` runs all the rules of the order, not only the one about lines. For a group small enough to load whole, that costs little.
- **The whole group is loaded to change one part of it.** That is the price of checking a rule against everything it depends on. When it hurts, the group is probably too large.
- **Two changes at the same time.** Both load the same order, both pass the check, and the second one overwrites the first. `Parse` can't see that. The shell needs a version check ([Chapter 5](../chapter5/04-shared-state.md#in-the-database-version-checked-writes)).
- **When no rule spans the objects,** there is no group. Load and save them on their own.
- **A rule that spans two groups and must hold at every instant** needs both in one transaction, or it means they are really one group. If it can become true a little later, that is a saga or a process manager, which is out of scope for this book.

## What might change tomorrow

- How the load and the save look, once [*Immutable data persistence*](01-immutable-data-persistence.md) is written.
- C# or Java may make a type with a closed constructor shorter to write.
