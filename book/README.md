# Coding Playbook

*As simple as possible, as honest as possible, as robust as possible. In that order.*

Here is a function:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
decimal ApplyDiscount(
    decimal price,
    decimal discount)
```

</td>
<td>

```java
BigDecimal applyDiscount(
    BigDecimal price,
    BigDecimal discount)
```

</td>
</tr>
</table>

Is a discount of `10` ten percent or ten euros? Can the price go below zero? What happens when the discount isn't allowed? To find out, you have to open it. So does everyone who calls it.

Here it is again:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
Result<Price, DiscountError> ApplyDiscount(
    Price price,
    Percentage discount)
```

</td>
<td>

```java
Result<Price, DiscountError> applyDiscount(
    Price price,
    Percentage discount)
```

</td>
</tr>
</table>

Now the signature answers, and the compiler checks many of the mistakes you could make. Nothing here needs a framework or an architecture. It needs a few decisions, made the same way every time.

This book is about those decisions: which ones I make, why, and when not to.

## Who it is for

You write business software in a language like C# or Java: web and desktop applications, internal services, integrations. You have heard plenty of principles, and you still argue in code reviews about where to draw the line.

This book focuses on simplicity, on making entire types of bugs impossible, and on code that says as much as possible about what it does. It has not been written with performance in mind, so applications that need very low latency or very high throughput may not be able to take full advantage of it.

## What to expect

- **Opinions, with their reasons.** I take the ideas I think are worth it, without marrying the paradigm, language or framework they come from.
- **Trade-offs.** Each idea says what it costs and when I would not use it.
- **Examples in C# and Java,** in the current LTS versions: C# 14 on .NET 10, and Java 25.
- **Changes.** The axioms in [Chapter 2](chapter2/README.md) are small, stable ideas. What changes is how languages express them, and what I learn from using them in real code. When that happens, I update this book.

## The chapters

1. [SOLID doesn't cut it, and CUPID stops short](chapter1/README.md): why the principles I used for years never helped me design.
2. [Fundamentals](chapter2/README.md): the axioms, small ideas that build on each other, from naming a concept to making illegal states impossible to write.
3. [Readability](chapter3/README.md): how to name things, and which layout choices matter.
4. [Testing](chapter4/README.md): what to test, at which level, and how to write tests that explain the code.
5. [Concurrency](chapter5/README.md): which steps may overlap, and what can go wrong when they do.
6. [Logging](chapter6/README.md): writing the line that is complete on the day someone needs it.
7. [Plays](chapter7/README.md): answers to the questions you still have by then: how to use a database without entities, where the services go, how to talk to other systems.
8. [Next to Hexagonal Architecture and DDD](chapter8/README.md): how the result compares, and when to use which.

Some chapters are still drafts, and they say so at the top. The [concept registry](concept-registry.md) lists every idea I have considered, and where it landed.

## Start here

For years I justified my designs with SOLID. Then I noticed that it never changed a single decision I made at the keyboard.

**[Chapter 1 — SOLID doesn't cut it, and CUPID stops short →](chapter1/README.md)**
