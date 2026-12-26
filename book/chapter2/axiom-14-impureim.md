# Axiom 14 — Impureim

**Effects at the edges, decisions in the middle: read the world, decide with pure functions, then write the world.**

- The **shell** is the impure part. It *gathers* values from the world before the decision and *acts* on the result after it.
- The **core** is the pure part. It *decides*, and touches nothing outside its parameters and its return value.
- The picture is a sandwich: impure, pure, impure. A request, message or job is one sandwich.

[Axiom 5](axiom-05-side-effects.md) named the effects, [Axiom 6](axiom-06-impure-functions.md) the functions that carry them, [Axiom 7](axiom-07-pure-functions.md) their opposite, and [Axiom 8](axiom-08-honest-total-signatures.md) the signature the core must have. This axiom puts those pieces into one shape. It is a concept, not a construct: it shows the target the rest of this chapter builds toward, so it stays short.

The name is Mark Seemann's: *impureim* is his contraction of impure/pure/impure [1].

> **A note on the name.** Gary Bernhardt calls the same split *functional core, imperative shell* [2], and that is the name most people know: talks, blog posts and sites like functional-architecture.org use it. This book says *impure* shell instead, on purpose. [*Imperative*](https://en.wikipedia.org/wiki/Imperative_programming) is a style: statements that change state step by step. *Impure* is a property: the code has effects. The two often go together, but not always. A Haskell shell is written functionally and is still impure, and a loop that sums a list into a local variable is imperative and still pure. What matters for the split is the effects, not the style, so this book names the effects and leaves the shell's style to you. Seemann's *impureim* makes the same choice. Eric Normand draws the split as actions around calculations [3], and [Ports and Adapters](https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)) is the same idea seen from the boundary: in Haskell, the type system forces IO to the edges and keeps the core pure [5]. [Chapter 7](../chapter7/README.md) compares the two in full.

Through [Axiom 10](axiom-10-connascence.md)'s lens, the sandwich improves the *locality* of a [Connascence of Execution](axiom-10-connascence.md#connascence-of-execution-coe). The gather → decide → act order, which would otherwise be scattered through a call tree, gets one visible home. A wrong order can still be written, but a reader sees the whole order in one place.

---

## Definitions

> For each unit of work (one request, one message, one job), every effect happens in a gather or an act step, and every decision in the pure step between them. That step can be one pure call or several, as long as no effect sits between them.

A unit of work that fits the shape runs three steps, in this order:

- **Gather (impure).** Read what the world holds right now: the database row, the queued message, the HTTP request body, the current time, the configuration. Each read returns a value. Nothing is decided yet.
- **Decide (pure).** Turn those values into a result: validate, apply the rules, work out what should change. No I/O, no clock, no logging, and no `throw` on bad input: every outcome is named in the return type ([Axiom 8](axiom-08-honest-total-signatures.md)).
- **Act (impure).** Carry out the decision: save the row, publish the message, write the response, log. Nothing is left to decide.

**The shell is all the code with effects.** The **boundary** is the line where a component meets what it doesn't control: its callers, its framework, the database, the clock. The shell is the code on that line. An **entry point** is a shell method the framework calls: a controller action, an event subscription, a background service, a command-line command.

Start with the whole shell in the entry point. A controller that receives a `DbContext` and a message publisher, reads, calls the core, then saves and publishes, is a complete sandwich. It needs no other class, and no test of its own: it is tested as part of the component ([Chapter 4](../chapter4/README.md)). A part moves out only when it earns its own home:

- **It holds state between calls:** a connection, a cache, a counter.
- **It hides a system owned by others:** a payment provider, an external feed.
- **It names a query** that is hard to read inline.
- **It is a library's API.** A library usually has no entry point; its callers call its public methods.
- **Several entry points repeat it,** or it is the whole application behind its entry point. That is a use case (below).

"To test it alone" and "controllers should be thin" are not on the list. The new home is a static method, or a concrete class when it holds state or many dependencies, with no interface for a single implementation.

**Use case.** A shell method that runs one whole unit of work, for one goal of one actor: a user, another system, or time. Entry points call it, and each turns its result into what its framework expects: an HTTP status code, an ACK or a NACK.

- **When it earns its place.** Two entry points run the same unit of work: a user cancels a subscription from the UI, and a nightly job cancels it the same way. Two triggers for the same goal can already justify one. Before you extract it, keep [Axiom 9](axiom-09-cohesion.md#what-dry-is-for) in mind: share the pure decision first, and make sure the two entry points do the same thing for the same reason, not just something that looks alike ([Axiom 9](axiom-09-cohesion.md#wait-before-you-share)).
- **No interface, no port.** By default, a static method that takes everything it needs as parameters: the dependencies the entry point already received (a `DbContext`, a publisher) and the request turned into values. Never the framework's own types, such as the `HttpContext`, or only that one entry point could call it. `static` doesn't make it pure: every effect still comes in through a parameter, never from a static field or a global ([Axiom 1](axiom-01-explicit-over-implicit.md)), and it lives in the shell, apart from the core's modules. When the dependencies grow too many to pass, a plain class with constructor injection does the same job.
- **A use case never calls another.** Chaining two whole units of work interleaves their effects (see *Why*, point 4). Two units of work share a pure decision or a query, not a whole use case.
- **Or it is the whole application.** A command-line tool runs one long process: many steps, many dependencies, one command that starts it. An entry point can't hold that and stay readable, and the framework's types would leak into every step. The process then lives in a use case in a library, and the entry point becomes a thin adapter: it turns what the user typed into values, calls the use case, and turns its result into an exit code. A web server or a desktop GUI added later is one more thin adapter on the same use case. This is the oldest reason for the split: Cockburn's Ports and Adapters lets an application be driven equally by users, programs, tests or batch scripts [9], and Fowler's Service Layer puts an application's operations behind one boundary because each kind of interface would otherwise repeat them [10]. It is still a use case: one unit of work, for one goal, so every rule above holds. One entry point and a long process are the reason, not a guess that more entry points will come.

The name is old. Jacobson's *entity–control–boundary* (1992) gives a use case its own class: a boundary "encapsulates interaction with external actors (users or external systems)", and a control "coordinates, sequences controls other objects involved in the use case" [8]. The name says what the code is for, a goal someone has, where a name like *orchestrator* would only say how it works.

A use case is a tool, not a layer, and not the default. It is extracted when it is needed, not created for every request in advance. Most units of work never need one: the entry point runs the sandwich itself. Simplicity first. A short unit of work stays in its entry point even when a second front end might come one day; move it when the second one arrives.

**One round is the goal; more is a smell.** Sometimes a read depends on a decision: fetch the shipping rates only for a cart that passed its checks. Then the shell runs a second round: gather, decide, gather more, decide again, act. That is allowed, but every extra round is one more place where effects interleave, and a reader has to follow the order again. Seemann, who named the sandwich, draws the line at two impure phases, and warns: "We shouldn't be cavalier about adding more impure slices to the sandwich" [6]. So treat a second round as a sign to restructure, not as a rule broken:

- **Read everything up front.** Fetch the rates for every cart, even the ones that will fail their checks. Seemann calls this speculative prefetching: "It often turns out that you can fetch all the data before passing them to a pure function" [7].
- **Split the unit of work.** If the second read belongs to a later step of the business process, it may be a second request, not a second round.

When neither works, keep the second round, written out in the shell where a reader sees it. This is a smell to look into, not a number to meet.

Either end of the shell can be empty. A query reads, decides and returns, with nothing to write. A scheduled cleanup may have nothing to read. The rule is "effects at the edges, decisions in the middle"; the full sandwich is the common case, not the only one.

You recognize the shape by the core's signature: its parameters are the gathered values, and its return value is everything the act step needs. If the core reads the clock, logs, or throws on bad input, the sandwich collapses back into a mixed function.

**The core and the shell use classes differently.** The core is `static` functions over immutable data ([Axiom 7](axiom-07-pure-functions.md)), grouped in static classes that work as modules ([Axiom 3](axiom-03-data-is-not-behavior.md)). The shell is ordinary object-oriented code: a controller is a class, its dependencies (a `DbContext`, an HTTP client) arrive through its constructor, and it holds state where state is needed, such as a cache or a connection. Nothing in this book takes classes, dependency injection or state away from the shell. They just stay out of the core. **The framework shapes the shell's entry points; this book shapes what runs inside them.** A controller, an event subscription, a background worker or a UI callback has the signature, attributes and lifecycle its framework requires ([Axiom 3](axiom-03-data-is-not-behavior.md#when-not-to)). Behind that entry point, the shell's steps and the core's decisions follow these axioms.

The shape is an older rule, lifted one level. **[Command–query separation](https://en.wikipedia.org/wiki/Command%E2%80%93query_separation)** (CQS) asks each *method* to either return a value (a query) or change state (a command), never both [4]. Impureim draws the same line around the whole unit of work: gather is all query, act is all command, and the line between them is a step boundary rather than a naming convention per method. The core goes further than CQS asks: a CQS query may still read mutable state, while the core reads nothing outside its parameters.

---

## Example

A shell that prices an order. It gathers and acts; the pure function in the middle decides.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public async Task PriceOrderAsync(OrderId id)
{
    // Impure — gather
    var cart  = await cartStore.GetAsync(id);
    var rules = await rulesStore.GetAsync(cart.CustomerId);
    var now   = clock.GetUtcNow();

    // Pure — decide
    var priced = CalculatePrice(cart, rules, now);

    // Impure — act
    await orderStore.SaveAsync(priced);
    logger.LogInformation("Priced order {Id} at {Total}", priced.Id, priced.Total);
}

private static PricedOrder CalculatePrice(
    Cart cart, DiscountRules rules, DateTimeOffset now)
{
    var subtotal = cart.Lines.Sum(l => l.UnitPrice * l.Quantity);
    var discount = rules.ActiveAt(now).Apply(subtotal);
    var net      = subtotal - discount;
    var tax      = net * rules.TaxRate;
    return new PricedOrder(cart.Id, subtotal, discount, tax, net + tax);
}
```

</td>
<td>

```java
public void priceOrder(OrderId id) {
    // Impure — gather
    Cart cart = cartStore.get(id);
    DiscountRules rules = rulesStore.get(cart.customerId());
    Instant now = clock.instant();

    // Pure — decide
    PricedOrder priced = calculatePrice(cart, rules, now);

    // Impure — act
    orderStore.save(priced);
    logger.info("Priced order {} at {}", priced.id(), priced.total());
}

private static PricedOrder calculatePrice(
        Cart cart, DiscountRules rules, Instant now) {
    BigDecimal subtotal = cart.lines().stream()
        .map(l -> l.unitPrice().multiply(BigDecimal.valueOf(l.quantity())))
        .reduce(BigDecimal.ZERO, BigDecimal::add);
    BigDecimal discount = rules.activeAt(now).apply(subtotal);
    BigDecimal net = subtotal.subtract(discount);
    BigDecimal tax = net.multiply(rules.taxRate());
    return new PricedOrder(cart.id(), subtotal, discount, tax, net.add(tax));
}
```

</td>
</tr>
</table>

The shell has six lines that matter: three reads, one pure call, two writes. Move the clock read into `CalculatePrice`, or an eligibility check into the shell, and the steps stop being separable: either the core is no longer pure, or the shell starts deciding.

---

## Problem / forces

Most line-of-business code that serves a request interleaves: read a value, decide something, call a service, read another value, decide again. Each step is simple, and the body reads fine from top to bottom.

The cost shows up as soon as you do anything with that code other than run it:

- **Testing** means stubbing every effect, in the right order, with the right return values. The test mirrors the runtime environment.
- **Reusing a decision** means pulling it out of the interleaving first, which is the same work as building the sandwich.
- **Retries, replays and concurrency** have to be thought through again for every line that touches the world.

Impureim removes none of the effects. The program still reads the cart, prices it and saves the order. It rearranges them so the decisions sit in one place and the effects in another. The price is paid at the seams (see *Trade-offs*).

---

## Why

**1. The core's signature is its whole contract.**
With no hidden inputs and no hidden outputs, the signature says everything the function does. Every richer tool this book builds from here on (types that name every outcome, values that can't be invalid) depends on that, so all of them go into the core. None of them can be applied to a function that mixes effects with logic.

**2. The core is tested with values, and the shell has nothing left to decide.**
The core gets the plain tests of [Axiom 7](axiom-07-pure-functions.md#why) (point 3): inputs in, output checked. The shell only moves values between the world and the core, so it is covered by component tests against real dependencies ([Chapter 4](../chapter4/README.md)), not by stubbing each call. Case coverage and effect simulation end up in different tests, and each can be done well.

**3. Each question has one place to look.**
"Where does this time come from?" The gather. "What happens if this save fails?" The act. "Does this decision handle an empty cart?" The core. In an interleaved body, every question means scanning the whole body.

**4. The cores compose.**
Two pure decisions combine into one larger pure decision, and the shell around them is still one gather and one act. Sandwiches don't compose that way: chaining them interleaves effects again. So grow the core and keep the shell thin. A shell may call another shell as one gather or act step, if it owns the order and the step returns every outcome it needs; a read that depends on a decision is a second round inside one shell (see *Definitions*).

**5. A boundary follows a reason to change, not a technical role.**
A new class, layer or interface costs a name, a signature and a jump for the reader. It pays for that when it has a reason to change that its caller doesn't have ([Axiom 9](axiom-09-cohesion.md)). Drawing it by role instead, because every entry point "needs a service", fails in two opposite ways:

- **It splits what changes together.** A service that only forwards to a repository changes whenever its caller does. It repeats the same names and types one step further away ([Axiom 10](axiom-10-connascence.md)) and hides no decision.
- **It joins what changes apart.** Ten event handlers that all forward to one service put ten reasons to change in one class, with the dependencies of all ten in its constructor.

The usual remaining reason for the service is a place to put a mock, and a pure core doesn't need one. A class that hides a system owned by others, or serves callers you don't control, does pay. The history shows which case you have: a class that nearly always changes with its caller separates nothing, and a class that changes for every feature joins too much.

---

## Trade-offs

- **The shell gathers up front.** It has to read everything the core might need before the core runs. Mixed code reads the discount rules only when the cart turns out to be non-empty. The sandwich either reads them every time, sometimes for nothing, or moves the emptiness check into the shell, where it is a decision in the wrong place. When a read really depends on a decision, see *One round is the goal* in *Definitions*.
- **A long-running process is many sandwiches.** One request fits one sandwich. A process that consumes a stream of events and keeps state between them runs one sandwich per event, and the state between events lives in the shell. The shape still holds; it just no longer fits in one diagram.

---

## When NOT to

Two cases where the shape would be ceremony (see the [decisions-vs-ceremony test](../chapter1/README.md#enforce-decisions-not-ceremony) in [Chapter 1](../chapter1/README.md)):

- **Code that decides nothing.** Some shells only move things around: forward a request, copy a value, fan a message out to N subscribers, or run a fixed list of effects where any failure ends the run. The whole body is shell. Don't invent an empty core to satisfy the shape.
- **A tiny script.** A throwaway tool that reads one file, prints one summary and exits gains nothing from three steps. The shape pays off where reuse, testing and reasoning matter; below that, write the three lines.

---

## References

[1] **Mark Seemann**, *Impureim Sandwich*, ploeh blog, 2 March 2020. Names the shape: gather data from impure sources, call a pure function, then act on its result through impure code.
<https://blog.ploeh.dk/2020/03/02/impureim-sandwich/>

[2] **Gary Bernhardt**, *Functional Core, Imperative Shell*, Destroy All Software screencast, 12 July 2012. The same split under the name most people know: "This functional core is surrounded by a shell of imperative code."
<https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell>

[3] **Eric Normand**, *Grokking Simplicity*, Manning Publications, 2021. Also cited in [Axiom 6](axiom-06-impure-functions.md) and [Axiom 7](axiom-07-pure-functions.md). Its recurring picture of actions at the edges and calculations in the middle, with data flowing between them, is the same shape.
<https://www.manning.com/books/grokking-simplicity>

[4] **Bertrand Meyer**, *Object-Oriented Software Construction* (2nd ed.), Prentice Hall, 1997. The source of **command–query separation**: a method either returns a value or changes observable state, never both.

[5] **Mark Seemann**, *Functional architecture is Ports and Adapters*, ploeh blog, 18 March 2016. In Haskell the split is enforced by the type system: impure IO code at the edges, pure functions at the core, which is Ports and Adapters falling out of the language.
<https://blog.ploeh.dk/2016/03/18/functional-architecture-is-ports-and-adapters/>

[6] **Mark Seemann**, *What's a sandwich?*, ploeh blog, 9 October 2023. An Impureim sandwich "may have at most two impure phases, but from one to three pure slices"; more tiers make "a Dagwood sandwich which is clearly a gimmick of little practicality".
<https://blog.ploeh.dk/2023/10/09/whats-a-sandwich/>

[7] **Mark Seemann**, *A conditional sandwich example*, ploeh blog, 14 February 2022. A read that seems to depend on a decision, restructured by speculative prefetching.
<https://blog.ploeh.dk/2022/02/14/a-conditional-sandwich-example/>

[8] **Ivar Jacobson et al.**, *Object-Oriented Software Engineering: A Use Case Driven Approach*, Addison-Wesley, 1992. The origin of *use case*, and of a class of its own for one; quoted here through Wikipedia's summary.
<https://en.wikipedia.org/wiki/Entity%E2%80%93control%E2%80%93boundary>

[9] **Alistair Cockburn**, *Hexagonal Architecture* (2005), later named *Ports and Adapters*; and with Juan Manuel Garrido de Paz, *Hexagonal Architecture Explained*, 2024. Its intent: an application driven equally by users, programs, automated tests or batch scripts, and developed and tested apart from its eventual devices and databases. Paraphrased; to check against the original.

[10] **Martin Fowler**, *Patterns of Enterprise Application Architecture*, Addison-Wesley, 2002, *Service Layer* (by Randy Stafford). Data loaders, user interfaces and integration gateways need the same interactions with an application; writing them in each interface duplicates them, so one layer defines the application's boundary and operations. Paraphrased; to check against the original.

---

← Previous: [Axiom 13 — Pattern matching](axiom-13-pattern-matching.md) · Next: [Axiom 15 — Maybe](axiom-15-maybe.md) →
