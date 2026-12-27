# Chapter 7 — Plays

[Chapter 2](../chapter2/README.md) gave the axioms. The chapters after it said how that code reads, how it is tested, how it runs in time and what it logs. If you have built software with services, entities and repositories, you now have questions: *fine, but how do I…?*

Each **Play** answers one of them.

## The questions

1. **My data is immutable and has no behavior. How do I read it from a database, and write it back, without entities?**
   [Immutable data persistence](01-immutable-data-persistence.md) (not written yet)
2. **If `Order` has no methods, who protects its rules?**
   [Rules across several objects](02-rules-across-several-objects.md) (draft)
3. **Where do my controllers, services and repositories go?**
   [Vertical slices](03-vertical-slices.md)
4. **What is public, what is private, and who may call whom?**
   [Anatomy of a component](04-anatomy-of-a-component.md) (draft)
5. **Without an interface for everything, how do I keep a third-party API from spreading through my code?**
   [Third-party systems](05-third-party-systems.md) (draft)
6. **I already have a codebase full of services and entities. Where do I start?**
   Existing code (not written yet)

## What a Play is

- **It starts with a question** that is still open after Chapters 1 to 6.
- **The earlier chapters don't answer it.** Where they do, a link is enough.
- **It answers with code,** in C# and Java, using the frameworks you use at work.

A Play adds no new principle. It applies the axioms and links to the ones it rests on. It is what I do today, so it can change, and each one says when not to use it.

Everything here happens inside one deployable. How to split a system into services, and how those services talk to each other, is out of scope for this book.

If you know Domain-Driven Design and wonder where its patterns went, [Chapter 8](../chapter8/README.md#where-ddds-patterns-went) lists them one by one.

---

← Previous: [Chapter 6 — Logging](../chapter6/README.md) · Next: [Chapter 8 — Next to Hexagonal Architecture and DDD](../chapter8/README.md) →
