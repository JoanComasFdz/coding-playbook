# Immutable Data Persistence

> *My data is immutable and has no behavior. How do I read it from a database, and write it back, without entities?*

> **Not written yet.** This page says what the Play has to answer, and what this book has already decided.

## What is already decided

- **Reading and writing live in the shell,** apart from the pure core. The gather step loads immutable records, and the act step turns the core's actions into commands ([Axiom 14](../chapter2/axiom-14-impureim.md)).
- **The shell uses the database directly,** features included, as the one in [Axiom 27](../chapter2/axiom-27-session-context.md) uses its `DbContext` or `DSLContext`. The database is not a secret to hide ([*Third-party systems*](05-third-party-systems.md#trade-offs--when-not-to)).
- **What is loaded gets parsed.** A row becomes a type the rules can trust ([Axiom 20](../chapter2/axiom-20-value-objects.md)), and a status column becomes one of the states it stands for ([Axiom 24](../chapter2/axiom-24-illegal-states.md#trade-offs)).
- **A complex query gets a name and a test** against a real database ([Chapter 4](../chapter4/01-what-to-test.md#persistence-tests)).

## What this Play has to show

- The same read and write in C# with EF Core, without change tracking, and in Java with jOOQ.
- How to save a whole value with its children (an `Order` and its lines) in one transaction.
- How the version check of [Chapter 5](../chapter5/04-shared-state.md#in-the-database-version-checked-writes) looks in both, and how a conflict becomes a value.
- When a load or save function earns its own name, because several entry points share it.
- What the caller gets when a row doesn't exist, and when the database fails.

## Sources to work from

- Vladimir Khorikov, [*Should you abstract the database?*](https://enterprisecraftsmanship.com/posts/should-you-abstract-database/) (2021): abstracting the database is "the false myth", but separating persistence from domain logic is a must-have.
- Jeremy Zawodny, [*Database Abstraction Layers Must Die!*](http://jeremy.zawodny.com/blog/archives/002194.html) (2004): the portability fallacy.
- Oren Eini, [*The evils of the repository abstraction layer*](https://ayende.net/Blog/4784/architecting-in-the-pit-of-doom-the-evils-of-the-repository-abstraction-layer) (2011).
- For the opposite view: Robert C. Martin, *Clean Architecture* (2017), ch. 30, "The Database Is a Detail" (not yet read).
