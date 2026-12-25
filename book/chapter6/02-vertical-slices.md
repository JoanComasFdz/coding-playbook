# Vertical Slices

A vertical slice takes full control of one responsibility: its entry points, its decisions, its data and its effects. The alternative is to spread that responsibility across technical layers: controllers, services, repositories, DTOs.

The idea is the same at every level. A project is a slice of the product, and a folder inside it can be a slice of the project. Only the size of the responsibility changes.

This is about how code is organized **inside one deployable**. All the projects here ship together. Splitting a system into services is system topology, and it is out of scope for this book.

Like every Play, this adds no new principle. It is [Cohesion](../chapter2/axiom-08-cohesion.md) and [Connascence](../chapter2/axiom-09-connascence.md) applied to projects and folders.

## Problem / forces

- **One feature lives everywhere.** In a layered layout it has a piece in the controllers, the services, the repositories and the DTOs. Adding one field means changing all of them.
- **Shared layers couple features to each other.** Change the shared service for feature A, and you risk breaking feature B.
- **Slicing only the folders leaves the biggest layers in place.** When the projects are `Domain`, `Application` and `Infrastructure`, one feature still touches every project, however well the folders inside are sliced.

## What I do today

### Slice at every level

- **A project is a slice of the product:** one of the responsibilities the application is made of. In Java, that is a Maven or Gradle module.
- **A folder can be a slice of its project,** when that responsibility has parts that stand on their own. Some projects have such parts, and some don't.
- **The level follows from the responsibility,** not from its size or its age. A project is not a folder that grew up.
- **Each unit of work in a slice is one [Impureim sandwich](../chapter2/axiom-13-impureim.md).** A slice usually has several: requesting a refund and listing refunds share rules and types, so they live together.

Not every folder is a slice. A `RabbitMq/` folder that holds the messaging code of one slice is a concept folder ([*Anatomy of a component*](04-anatomy-of-a-component.md#what-i-do-today)). It controls no responsibility of its own.

### Find where a slice ends

Two questions, at every level:

- **Do they change for the same reason?** Then they belong in the same slice ([Axiom 8](../chapter2/axiom-08-cohesion.md)).
- **Do they write the same data?** Then they belong in the same slice, or one of them asks the other. Each piece of data is written by one slice.

The second one also settles how a slice and an [aggregate](01-DDD-tactical-patterns.md#aggregate) fit together. The slice organizes code, the aggregate protects consistency, and each aggregate is written by one slice.

Who may call whom, between slices and inside them, is in [*Anatomy of a component*](04-anatomy-of-a-component.md#who-calls-whom).

### Slice from the beginning, and expect to correct it

- **Name the responsibilities first,** and give each one a project.
- **When a slice takes on a second responsibility, move it out:** to its own project if it is one of the product's, to its own folder if it is a part of the same one. The signal is the extra responsibility, not the number of lines.

I have designed three applications this way from the start. Once, a slice turned out to hold a second responsibility, and it moved out to its own project.

### Share little

- **Code starts in the slice that needs it.** It moves to a shared place when a second slice needs it for the same reason ([Axiom 8](../chapter2/axiom-08-cohesion.md#what-dry-is-for)).
- **Shared code depends on no slice.** Between projects it is a project of its own; inside, its folders are named after concepts.
- **Only stable things go there:** [value objects](../chapter2/axiom-19-value-objects.md), and the technical helpers that must change together. Never a whole workflow.

## Why

- **Cohesion.** A responsibility changes together, so it lives together. [Axiom 8](../chapter2/axiom-08-cohesion.md) says it for a function, and the same metric works for a folder and a project. Bogard puts it as coupling "along the axis of change" [1]. [Axiom 13](../chapter2/axiom-13-impureim.md#why), point 5, shows what happens when a boundary follows a technical role instead.
- **Connascence: locality.** A layered layout spreads one feature's connascence (the names, types and meanings its parts share) across folders that sit far apart. A slice pulls it close. [Axiom 9](../chapter2/axiom-09-connascence.md): "High locality makes strong connascence tolerable."
- **Connascence: degree.** Slices share little, so the binding between them stays low. Bogard's rule is both lenses in one line: "Minimize coupling between slices, and maximize coupling in a slice" [1].
- **The compiler helps at the top.** A project sees only the projects it references, so the largest boundaries can't be crossed by accident. Between folders of one project, only a review or an architecture test can check.
- **Corrections stay cheap.** A slice already holds everything it needs, so moving it moves one project or folder, not a piece of each layer.
- **OCP, made actionable.** "New features only add code, you're not changing shared code and worrying about side effects" [1]. The unit that stays closed is the *slice*, not the class. "Does this change touch one slice or several?" is a question two reviewers answer the same way ([Chapter 1](../chapter1/README.md#ocp-did-not-die-it-moved-up-the-stack)).

## C#/Java example

A small shop, first in layers and then in slices:

<table>
<tr><th>Layers</th><th>Slices</th></tr>
<tr>
<td>

```text
Shop.Api/
├── OrdersController
└── RefundsController
Shop.Application/
├── OrderService
└── RefundService
Shop.Domain/
├── Order
├── Refund
├── IOrderRepository
└── IRefundRepository
Shop.Infrastructure/
├── OrderRepository
└── RefundRepository
```

</td>
<td>

```text
Shop.Host/        composition root
Shop.Ordering/    no slices inside
Shop.Refunding/
├── Requesting/   decides, writes refunds
└── Payout/       pays, writes payouts
Shop.Shared/
└── Money/
```

</td>
</tr>
</table>

Let a customer give a reason for a refund: on the left, all four projects change. On the right, one does. `Shop.Host` is not a slice: it only starts the others.

Inside `Requesting/`, the entry point runs the whole sandwich. The decision is the `DecideRefund` that [Chapter 4](../chapter4/01-what-to-test.md#testing-a-composed-core) tests.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
internal static class RefundEndpoint
{
    public static async Task<IResult> RequestRefundAsync(
        RefundRequest request,
        OrderReader orders,       // Ordering's API
        RefundingDbContext db,
        TimeProvider clock)
    {
        // Gather
        var order = await orders.FindAsync(request.OrderId);
        if (order is null)
            return Results.NotFound();
        var now = clock.GetUtcNow();
        var today = DateOnly.FromDateTime(now.UtcDateTime);

        // Decide
        var decision = Refunds.DecideRefund(order, request, today);

        // Act
        return await decision.Match(
            issued => SaveRefundAsync(db, request.OrderId, issued),
            rejected => Task.FromResult(Results.Conflict(rejected.Reason)));
    }

    private static async Task<IResult> SaveRefundAsync(
        RefundingDbContext db, int orderId, RefundIssued issued)
    {
        var refund = new Refund(orderId, issued.Amount);
        db.Refunds.Add(refund);
        await db.SaveChangesAsync();
        return Results.Ok();
    }
}
```

</td>
<td>

```java
@RestController
class RefundController {
    private final OrderReader orders; // Ordering's API
    private final DSLContext db;
    private final Clock clock;

    // constructor

    @PostMapping("/refunds")
    ResponseEntity<String> requestRefund(
            @RequestBody RefundRequest request) {
        // Gather
        var order = orders.find(request.orderId());
        if (order.isEmpty())
            return ResponseEntity.notFound().build();
        var today = LocalDate.now(clock);

        // Decide
        var decision = Refunds.decideRefund(
            order.get(), request, today);

        // Act
        return switch (decision) {
            case RefundIssued issued ->
                saveRefund(request.orderId(), issued);
            case RefundRejected rejected ->
                ResponseEntity.status(HttpStatus.CONFLICT)
                    .body(rejected.reason());
        };
    }

    private ResponseEntity<String> saveRefund(
            int orderId, RefundIssued issued) {
        db.insertInto(REFUNDS)
            .set(REFUNDS.ORDER_ID, orderId)
            .set(REFUNDS.AMOUNT, issued.amount())
            .execute();
        return ResponseEntity.ok().build();
    }
}
```

</td>
</tr>
</table>

The order belongs to `Ordering`, so `Refunding` reads it through `Ordering`'s API and never writes it. The refund is its own, so it writes that directly.

### Two copies that aren't

In my [reference implementation](https://github.com/JoanComasFdz/reference-service-techstack-comparison/tree/main/performance-tester-dotnet), one slice samples a process and another samples the whole system. Both have a `Sampler`, with a `SamplerState`, a `SamplerStep` and a `SamplerAction` around it. They look like copies, but a failed read means different things. The process sampler keeps going, because the process is still there. The system sampler stops after too many failures in a row, because then the system can't be read. A shared `Sampler` would need a flag to tell them apart, and every change for one would risk the other.

## Trade-offs & when NOT to

- **Projects cost something.** Each one adds references to maintain and time to the build. A small application can be one slice in one project.
- **The first cut can be wrong.** The responsibilities are named before the code exists. That is why correcting them is part of the Play.
- **Duplication.** Slices repeat similar code. That is intended for workflows, and wrong for a rule that must stay the same everywhere (see *Share little*).
- **It takes judgment.** Bogard names the cost himself: the style "does assume that your team understands code smells and refactoring" [1]. Layers tell you where each file goes; slices ask you to decide.
- **Ceremony.** Vertical slices as practiced often come with a handler interface per request and a mediator library. Apply the [decisions-vs-ceremony test](../chapter1/README.md#enforce-decisions-not-ceremony) from [Chapter 1](../chapter1/README.md): remove it and ask what the reader lost. If the answer is nothing, leave it out.
- **Thin CRUD.** When every feature is the same thin read and write, slices add structure without adding information.

**A difference with Bogard.** He slices by request: "I treat each request as a distinct use case in how to approach its code" [1]. I slice by responsibility, because requests about the same thing usually share their rules and their data.

**What I haven't tested.** My reference implementation is a command-line tool, with no business data that several features could write. "Each piece of data is written by one slice" rests on the argument above, not on that code.

## What might change tomorrow

- How to tell two responsibilities apart early, before the code shows it.
- Whether two slices may write the same table when each owns different columns.
- Tooling picks (a mediator library or plain classes, an architecture test) are contextual choices. They go in an ADR when made.

## References

[1] **Jimmy Bogard**, *Vertical Slice Architecture*, 2018. The architecture is "built around distinct requests, encapsulating and grouping all concerns from front-end to back".
<https://www.jimmybogard.com/vertical-slice-architecture/>
