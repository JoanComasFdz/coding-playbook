# Chapter 1 — SOLID doesn't cut it, and CUPID stops short

> How many times has a code review ended with "this code breaks Liskov Substitution"?

> How many times have you stopped while coding and thought "I need Open/Closed here"?

> How many times have you wondered "should I apply Dependency Inversion here?"

> How many times was a code review really an argument about whether a class does too much?

For years, SOLID was my go-to vocabulary to justify a design. It looked like a method: learn five letters, apply them, get good code.

Then I noticed that I could recite SOLID, but it never changed a single decision I made at the keyboard. When I tried to use it to *create* a design, instead of judging one, it gave me nothing to act on:

- "Single responsibility" never told me where to draw the line.
- "Open/closed" never told me which part of the code would change.

What I had left was a set of words to name things **after** they had gone wrong. That is useful. But it is not a way to reason about code, and I had been using it as one.

This chapter explains why. I criticize SOLID on two levels:

- **In practice.** In most codebases I have worked on or reviewed, and in most of the write-ups below, SOLID means one way of working, and it is not what its authors intended. That is the only SOLID most people ever meet. When that version is criticized, the usual reply is "you're doing it wrong". Maybe. But it is not one critic doing it wrong, it is a large part of the industry, for decades. At that point the misreading *is* the principle as it exists, so that is what I judge.
- **In theory.** Even read charitably, SOLID wraps universal concerns (cohesion, coupling) in OOP-specific mechanisms. It helps you name a problem after the fact. It does not help you design.

Then I look at CUPID, the best alternative I know, and why it stops short too, and at Ousterhout's deep modules, which stop at the same place. Last, I set the goal the rest of this book aims at: a codebase that is a search oracle.

## The evidence: what others have said

I am not the first to feel this. Here is what others have argued, with sources, so you can follow each thread yourself.

### General

- "Principles" is the wrong word. They are patterns or properties that depend on context, not universal rules ([Henney, *SOLID Deconstruction* (slides)](https://www.slideshare.net/Kevlin/solid-deconstruction); [North, *Why Every Element of SOLID Is Wrong*](https://speakerdeck.com/tastapod/why-every-element-of-solid-is-wrong)).
- Applied rigidly, SOLID produces over-abstracted code that is hard to navigate: lots of tiny classes and interfaces ([Khoo, *Challenging the Gospel*](https://medium.com/@jeremykhoois/solid-principles-sucks-b5935b1235d7); [Mortenson, *SOLID — 25 Years Later*](https://dev.to/chriswritesstuff/solid-30-years-later-g79)).
- The definitions are not precise, so they are open to almost any interpretation ([Marston, *Not-so-SOLID OO Principles*](https://www.tonymarston.net/php-mysql/not-so-solid-oo-principles.html)).
- There are no concrete demonstrations: show me the bug, the fix, and the side effects ([Marston](https://www.tonymarston.net/php-mysql/not-so-solid-oo-principles.html)).
- They are second-order principles at best. They point in a direction but do not define a goal ([Mortenson](https://dev.to/chriswritesstuff/solid-30-years-later-g79)).
- They come from late-90s OO assumptions, and it shows ([nocomplexity, *Rise and Fall of SOLID*](https://nocomplexity.com/solid-programming/); [Dunn, *Is SOLID Still Relevant?*](https://dunnhq.com/posts/2021/solid-relevance/)).

### Per principle

#### S — Single Responsibility

- No working definition. "One reason to change" drifted into "one actor", and neither comes with a test you can apply ([Marston](https://www.tonymarston.net/php-mysql/not-so-solid-oo-principles.html)).
- Applied rigidly, it produces overly small classes for the sake of purity ([Khoo](https://medium.com/@jeremykhoois/solid-principles-sucks-b5935b1235d7)).

#### O — Open/Closed

- It requires predicting the future: which part of the code will vary next ([Khoo](https://medium.com/@jeremykhoois/solid-principles-sucks-b5935b1235d7)).
- "Extend by inheritance" caused the 90s inheritance overdose we are still recovering from ([Dunn](https://dunnhq.com/posts/2021/solid-relevance/)).
- Arguably redundant, because LSP already implies it ([Henney, *SOLID Deconstruction* (talk, NDC London 2016)](https://av.tib.eu/media/48932); [Dunn](https://dunnhq.com/posts/2021/solid-relevance/)).

#### L — Liskov Substitution

- Often misread as a *structural* rule ("same interface, so it is substitutable"). It is really a *behavioral* contract ([Henney (slides)](https://www.slideshare.net/Kevlin/solid-deconstruction); [Oldwood, *KISSing SOLID Goodbye*](https://accu.org/journals/overload/22/122/oldwood_1957/)).

#### I — Interface Segregation

- Cargo-culted into "one interface per class, even with a single implementation" ([Khoo](https://medium.com/@jeremykhoois/solid-principles-sucks-b5935b1235d7)).
- Arguably just SRP again, not a separate idea ([North](https://speakerdeck.com/tastapod/why-every-element-of-solid-is-wrong)).

#### D — Dependency Inversion

- Constantly confused with DI and DI frameworks. The principle is not the mechanism ([NDepend, *In Defense of SOLID*, noting the confusion](https://blog.ndepend.com/defense-solid-principles/)).
- Henney argues it reduces to SRP + LSP, so it is not a separate principle ([Henney, *SOLID Deconstruction* (talk, NDC London 2016)](https://av.tib.eu/media/48932)).
- The name is dated. "Inversion" comes from the structured-programming era; today it is just the normal direction of dependencies ([Dunn](https://dunnhq.com/posts/2021/solid-relevance/)).

### Paradigm fit

- It does not transfer well to functional programming or data pipelines. It works mainly in its original context: large Java/.NET monoliths ([Mikulski, *CUPID in Data Engineering*](https://mikulskibartosz.name/cupid-principles-in-data-engineering)).
- It does not work across microservice boundaries. You cannot inject an implementation over HTTP or AMQP, so OCP loses its meaning and DIP becomes coupling to a contract ([Van Couvering, *Applying SOLID to Services*](https://david-vancouvering.medium.com/applying-solid-principles-to-services-e56ef2382a26)).

### Proposed alternatives

- **CUPID**: Composable, Unix philosophy, Predictable, Idiomatic, Domain-based. Properties on a spectrum, not rules ([cupid.dev](https://cupid.dev/); [North, *CUPID — for joyful coding*](https://dannorth.net/2022/02/10/cupid-for-joyful-coding/)).
- **Patterns over principles**: treat SOLID as patterns you apply when you see the symptoms, not rules you always follow ([Henney, *SOLID Deconstruction* (slides)](https://www.slideshare.net/Kevlin/solid-deconstruction)).

## My read, part 1 — SOLID in practice

This builds on [the evidence](#the-evidence-what-others-have-said) instead of repeating it. Where a point picks up one of those sources, I say so. The reasoning is my own.

### What SOLID became

In most codebases, SOLID turned into a fixed project skeleton you just follow:

- an interface for every class: `IFoo` next to every `Foo`;
- a DI container to wire them;
- those interfaces injected through the constructor.

Khoo and Mortenson, above, describe the result: lots of tiny classes and interfaces, and the "one interface per class" habit Khoo pins on ISP.

That is just **D** and **I** turned into plumbing. **O** and **L** survive only as the excuse for the interface: you *could* swap the implementation, any other one *would* substitute. In production code, nobody does. The only second implementation is the mock in the tests.

Principles meant to guide judgment became boilerplate you set up once and stop thinking about. The problem is not that it is mechanical. It is that **the mechanism encodes nothing**: an `IFoo` next to its only `Foo` tells a reviewer nothing about the code.

### Why it became that

Most teams did not arrive at this skeleton by reading SOLID. Two other forces built it:

- **Unit tests based on mocks.** To replace a dependency with a mock, you need an interface. So every class gets one, even when there is only one implementation.
- **Framework defaults.** ASP.NET Core ships with a DI container, and Spring is built around one. Templates and tutorials wire everything through constructors from day one.

SOLID became the vocabulary used to *justify* this setup after the fact. "Why does `Foo` have an `IFoo`?" "Dependency Inversion." The real answer is usually "so the test can mock it". That reply is the confusion NDepend notes above: DIP the principle mistaken for DI the mechanism.

This is a known and debated pattern. DHH calls it *test-induced design damage*: code "warped out of shape solely to accomodate testing objectives" ([DHH](https://dhh.dk/2014/test-induced-design-damage.html)). Mark Seemann calls an interface with a single implementation a code smell ([Seemann, *Interfaces are not abstractions*](https://blog.ploeh.dk/2010/12/02/Interfacesarenotabstractions/)). On the other side, Feathers and Beck argue that code that is hard to test usually points to a real design problem ([Fowler, *Is TDD Dead?*](https://martinfowler.com/articles/is-tdd-dead/)).

Both are right, and the difference is the one in [Enforce decisions, not ceremony](#enforce-decisions-not-ceremony). Letting tests shape the design is good when the change carries information: splitting the pure decision from the I/O makes code easier to test *and* shows the reader where the side effects are. It is damage when the change exists only so the test can intervene: an `IFoo` whose only other implementation is a mock.

This matters for the rest of this book: a pure core, tested with plain values, does not need mocks. Without mocks, most of that interface layer loses its reason to exist. [Chapter 4](../chapter4/README.md), on testing, develops this.

### The letters survive mostly as symptoms, rarely by name

- In code review, people rarely say "Liskov violation". They say "this implementation behaves weird".
- In code review, people rarely say "SRP". They argue that the class does too much.
- The principle names are rarely used in practice. The symptom names won: blast radius, shotgun surgery, "why do I touch five files to add one thing?".

That answers the questions at the top of this chapter. The first three almost never happen. The fourth happens in almost every review.

### SRP survives because it is undefined

Marston, above, says SRP has no working definition. I agree, and I think that is exactly why it survives. Its vagueness is not a bug. It is the main place in SOLID where real judgment about [cohesion](../chapter2/axiom-09-cohesion.md) happens. The other letters became settled convention. SRP is still debated because it cannot be turned into a rule.

But vague judgment has a cost: two reviewers rarely draw the class boundary in the same place.

### Cohesion keeps the judgment and gives it something to point at

Cohesion cannot be checked by a tool either. Replacing SRP with it would just swap one vague word for another, unless it comes with something concrete. It does:

- **A smaller unit.** It applies to a function, not a class. "One reason to change" is far easier to agree on for ten lines than for a whole class.
- **Concrete checks.** One input shape, one decision, one output shape. If the honest description needs the word "and", it does two jobs. A `bool` or enum that switches the body is the visible symptom.
- **A clear metric.** Group and split code by reason to change, never by how similar it looks.
- **A partner for the outside.** [Connascence](../chapter2/axiom-10-connascence.md) names the kind of binding *between* units and ranks it, from what the compiler enforces to what only a convention keeps.

Cohesion will not make two reviewers always agree. It makes them agree far more often, and when they disagree, they disagree about something specific: which input, which decision, which output.

### A rule most people misread is not actionable

- Marston, above, says the definitions are open to almost any interpretation. This is the consequence: if most of an industry has misapplied a set of principles for decades, that is no longer about the readers. It says something about the principles: they are not specific enough to be applied correctly.
- An actionable rule is hard to misread. Two reviewers applying it to the same code should reach the same verdict.
- By that test, **SOLID as practiced is not actionable.** It does not help you reason about code. It only names what already went wrong.

## My read, part 2 — SOLID in theory

Now read SOLID charitably, the way its authors meant it. It still does not give you a way to design.

### SOLID splits in two

- **D, I, and the strategy-pattern form of O are structural.** Their usual *form* (an interface, an injected dependency) can be enforced by a convention, a container or a linter.
- **S and L are semantic.** They are about [cohesion](../chapter2/axiom-09-cohesion.md) and honest behavior. No tool can fully enforce them.

This split explains what happened in practice. The structural letters were easy to mechanize, so they became ceremony: an `IFoo` next to its only `Foo` is enforced, but it encodes no design decision. The semantic letters could not be mechanized at all, so they stayed vague. Neither half became something you can act on.

### Enforce decisions, not ceremony

Enforcing rules in the code is not the problem. The rest of this book wants exactly that. The problem is *what* gets enforced.

- **Ceremony** is structure that is enforced but carries no information.
- **A decision** is structure that is enforced *and* tells the reader something true about the code.

The decisions-vs-ceremony test: **remove it, and ask what the reader lost.**

- Remove the `IFoo` next to its only `Foo`: nothing. There was one implementation before and there is one now.
- Remove the `Result` return type: the reader no longer knows the call can fail, or how.

SOLID as practiced enforces the first kind. This book enforces the second.

### There are two OCPs, and the popular one is the bad one

- **Meyer's OCP** (extend by subclassing) tends to lead into the fragile-base-class trap. This is Dunn's "inheritance overdose" above.
- **Uncle Bob's OCP** (add a new implementation, never edit existing ones) is fine. But it is just "composition over inheritance" plus "program to an interface" with a new name.
- Khoo, above, says OCP requires predicting the future. It does, if you apply it in advance. OCP only makes sense **after the fact**, along an axis you have already seen change (the [rule of three](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming))). Applied in advance, it is speculative generality.

### OCP did not die, it moved up the stack

Its intent, "open for extension, closed for modification", lives on in Vertical Slice Architecture. In Bogard's words: "New features only add code, you're not changing shared code and worrying about side effects" ([Bogard](https://www.jimmybogard.com/vertical-slice-architecture/)).

The unit that stays closed moved from the *class* to the *slice*, and there it becomes actionable. "Does this change touch one slice or several?" is a question two reviewers answer the same way. The [Vertical slices](../chapter7/02-vertical-slices.md) Play ([Chapter 7](../chapter7/README.md)) builds it from Cohesion and Connascence.

### Refactoring to extract a shared concept is OCP working, not failing

- Extract once the axis of change is clear, even at the second occurrence. While it isn't, wait, following the rule of three. That one change makes the code closed for every future consumer.
- The health metric is not "zero edits ever". It is **extractions becoming rarer over time** as the domain model matures.
- If you still need big extractions years in, your domain model or design is probably wrong. That is not an OCP failure.
- Extract the *stable* domain concept (the aggregate). Tolerate duplication in the *volatile* workflow.

### LSP is a behavioral contract the types do not show

Henney and Oldwood, above, point out that LSP is often misread as a structural rule. Read correctly, LSP is about behavior: a subtype must keep the promises of its parent. But in a typical OO signature those promises are invisible. A method can throw, return `null` or have side effects without saying so. So LSP is checked by reading every implementation, or by tests that each one must pass.

[Honest, total signatures](../chapter2/axiom-08-honest-total-signatures.md) move much of the promise into the type, where the compiler checks it. Tests cover the rest.

### SOLID wraps universal concerns in OOP mechanisms

You rarely hear about SOLID in functional code, and Mikulski, above, notes it does not transfer well. Part of the reason is that most of the mechanisms SOLID corrects come from objects that bundle mutable state with behavior. In FP, [data and behavior are separate](../chapter2/axiom-03-data-is-not-behavior.md), so those mechanisms are gone. The concerns underneath are not.

| Letter | What it corrects in OOP | In FP | What remains |
|---|---|---|---|
| **S** | Classes collecting unrelated methods around shared state | Functions over separate data; no state to gather around | Modules can still mix reasons to change → [Cohesion](../chapter2/axiom-09-cohesion.md) |
| **O** | Changing behavior by editing or subclassing | Pass a [function](../chapter2/axiom-11-first-class-functions.md); no base class to inherit | Knowing which part will vary, still only after the fact |
| **L** | Subclasses breaking their parent's promises | No subclasses, but interfaces and type classes still have laws | Laws can still be broken → [honest signatures](../chapter2/axiom-08-honest-total-signatures.md) and tests |
| **I** | Fat interfaces forcing unused methods on clients | A function parameter asks for exactly one operation | Fat parameters: passing a whole record when one field is needed |
| **D** | Policy code creating or reaching for its details | Dependencies are passed in as values or functions | Direction still matters → the [Impureim sandwich](../chapter2/axiom-14-impureim.md) gives it a shape, no container needed |

Even Seemann, a careful defender of SOLID, argues that SOLID taken seriously leads to FP: push ISP to role interfaces and you end up with single-method interfaces, which *are* functions ([Seemann, *SOLID: the next step is Functional*](https://blog.ploeh.dk/2014/03/10/solid-the-next-step-is-functional/)).

The last column is the point. Those concerns are universal, and a pure FP codebase can fail at every one of them. They deserve tools that work in any paradigm: Cohesion gives concrete checks inside a unit, and [Connascence](../chapter2/axiom-10-connascence.md) gives a scale for the binding between units.

So SOLID is useful to name OOP smells, but it is not the level where design happens.

## What SOLID got right

Criticism is only fair if it also says what works. SOLID got a lot right:

- **It asked the right questions.** Every concern in the "What remains" column above is a SOLID concern: one reason to change, safe substitution, small interfaces, dependency direction. This book keeps all of them. My critique is about how SOLID answers them, not about what it asks.
- **It made design something teams talk about.** For many teams, the five letters were the first shared words for design. Even a vague vocabulary starts the conversation.
- **It pushed back on inheritance.** Uncle Bob's version of OCP, and LSP, steered people toward composition and interfaces, away from deep class hierarchies.
- **DIP at real boundaries is sound.** Policy should not depend on details. The [Impureim sandwich](../chapter2/axiom-14-impureim.md) keeps exactly that rule. It just gets there with a code shape instead of a container.

### When SOLID still fits

- **Real substitution.** Plugin systems, libraries and frameworks where an interface has several real implementations. There, OCP, LSP and ISP apply directly, and the interface carries information. It passes the "remove it and ask what the reader lost" test.
- **Large class-based codebases.** When the code is built around classes and changing paradigm is not an option, SOLID's vocabulary matches the code. Naming a smell is better than not naming it.
- **As a starting point.** For someone new to design, SOLID is a reasonable first set of questions, as long as nobody treats it as a method.

## CUPID — names the destination, not the route

The alternative I keep coming back to, and the first one listed in the evidence, is Dan North's **CUPID**: five *properties* (Composable, Unix philosophy, Predictable, Idiomatic, Domain-based) on a spectrum ([North, *CUPID — for joyful coding*](https://dannorth.net/2022/02/10/cupid-for-joyful-coding/)).

CUPID is about goals: "move toward this", not "comply or not". That is already a step up. **SOLID as practiced does not help you create a design; CUPID is an ally.**

But it hits the same ceiling. A property is something you *recognize*, not something you *do*. CUPID describes the **destination**, never the **route**. When you read each property, you end up reaching for the building blocks of the next two chapters to actually get there. **CUPID describes what good code looks like; the axioms are how you get there.**

### This is North's own framing

I am not reading a flaw into CUPID. North chose properties over principles on purpose:

- Principles are "rules: you are either compliant or you are not."
- Properties "define a goal or centre to move towards" and act as "a lens or filter to assess your code" ([North](https://dannorth.net/2022/02/10/cupid-for-joyful-coding/)).

A lens helps you assess code. It does not write it for you. North says the same about each property. For example, the things that make code Composable are "neither necessary nor sufficient to make any guarantees … useful heuristics", because "more is not necessarily better; it is all trade-offs" ([cupid.dev](https://cupid.dev/properties/composable/)).

To be fair: North also says there is "always a clear *direction* of travel". So "names the destination, not the route" is my phrasing, not his. He sees the open route as a feature. I see it as the ceiling. That is the main point where we disagree.

### Others reach the same conclusion

Jeremy Miller is no CUPID skeptic. He dismissed it at first, then made himself take it seriously, and concluded: "I don't find it to be specific enough to be **actionable**, but as a philosophical starting point it's pretty solid" ([Miller, *Putting SOLID into Perspective*](https://jeremydmiller.com/2022/08/10/putting-solid-into-perspective/)).

*Actionable* is the right word. CUPID gives even a fair, experienced reader a starting point, but no route. The next two chapters set out to provide that route.

### Mapping each property to this book

Every property maps to something I already reason with, or to a level above this book.

| Property | Where it lands | Why |
|---|---|---|
| **Composable:** small surface area | [Hard to misuse](../chapter2/axiom-02-hard-to-misuse.md) | The surface is everything the caller has to know; a type or a single function makes it smaller |
| **Composable:** intention-revealing | [Honest signatures](../chapter2/axiom-08-honest-total-signatures.md), [value objects](../chapter2/axiom-20-value-objects.md), [illegal states unrepresentable](../chapter2/axiom-24-illegal-states.md), [discriminated unions](../chapter2/axiom-23-discriminated-unions.md) | The type, not a comment, reveals the intent |
| **Composable:** minimal dependencies | Above this book (see the note below) | North means external packages, a packaging concern |
| **Composable:** composing itself | [Higher-order functions](../chapter2/axiom-12-higher-order-functions.md) and `Result` composition (map/bind/traverse) | Composability is built, with combinators |
| **Unix philosophy:** does one thing | [Cohesion](../chapter2/axiom-09-cohesion.md) | "One thing" from the caller's view: what the function takes, decides and returns |
| **Unix philosophy:** composes via pipes | [Connascence](../chapter2/axiom-10-connascence.md), plus the combinators above | Pieces connect cleanly only when what couples them is weak and explicit |
| **Predictable:** behaves as expected | [Honest signatures](../chapter2/axiom-08-honest-total-signatures.md) | What can come back is visible in the signature, not hidden in the body |
| **Predictable:** deterministic | [Pure functions](../chapter2/axiom-07-pure-functions.md) | A pure function is deterministic by definition |
| **Predictable:** observable | Mostly above this book | Operational: telemetry, monitoring. Writing the log lines is code, and has a place: [Chapter 6](../chapter6/README.md) |
| **Idiomatic:** language and team idioms | ADRs, as contextual choices (see the note below) | What feels natural depends on the reader, not on the code |
| **Domain-based:** language | [Value objects](../chapter2/axiom-20-value-objects.md) and the [DDD tactical patterns](../chapter7/01-DDD-tactical-patterns.md) Play | `Surname`, not `string`: close the gap between code and conversation |
| **Domain-based:** structure | The [Vertical slices](../chapter7/02-vertical-slices.md) Play | Projects and folders mirror the domain, not technical layers. Also where [OCP moved to](#ocp-did-not-die-it-moved-up-the-stack) |
| **Domain-based:** boundaries | Above this book | Module = deployment unit is architecture |

Two properties need more than a table cell:

- **Minimal dependencies.** At the level of a single function, it is *similar to*, but not the same as, two axioms: [purity](../chapter2/axiom-07-pure-functions.md) (the function depends only on its arguments) and [Impureim](../chapter2/axiom-14-impureim.md) (dependencies are handed in from the shell, never fetched).
- **Idiomatic.** My axioms sometimes go *against* the local idiom: `Result<int, string>` instead of the idiomatic `bool TryParse(string, out int)`.
  - I trade idiom for honesty (simplicity first: honest before familiar).
  - I pay the idiom back in the mechanics: records, `switch` expressions, pattern matching, LINQ.
  - North himself sends local idioms to ADRs. Idiomatic still matters; it just sits one level above the building blocks.

### The critique of CUPID that does exist

There is less direct criticism of CUPID than you would expect. Most write-ups just restate North and agree. But CUPID's precursor got one sharp reply worth keeping:

- Before the properties, North proposed "fits in my head" as his replacement for Single Responsibility: "you can only reason about something if it fits in your head" ([North, *the back story*](https://dannorth.net/blog/cupid-the-back-story/)).
- The reply on Hacker News: "any developer who wants to defend their code will simply claim a given spaghetti incident easily fit in *their* head" ([HN](https://news.ycombinator.com/item?id=26531079)).

That is the whole point in one line. A heuristic you can *recognize* but not *enforce* settles no argument. The sharpest critique of CUPID I have found is not about a property. It is about the missing mechanism behind one.

### What CUPID leaves above this book

This book is stacked by level: Chapter 1 is the motivation, [Chapter 2](../chapter2/README.md) the building blocks, [Chapter 3](../chapter3/README.md) how the code looks and reads, [Chapter 4](../chapter4/README.md) testing, [Chapter 5](../chapter5/README.md) concurrency, [Chapter 6](../chapter6/README.md) logging, [Chapter 7](../chapter7/README.md) the Plays. [Chapter 8](../chapter8/README.md) then sets the result next to hexagonal architecture and DDD. The parts of CUPID that do not map into Chapters 2 to 7 all point the same way: **up**.

- Observable, except for how a log line is written ([Chapter 6](../chapter6/README.md))
- Minimal dependencies, in the packaging sense
- Domain-based boundaries

They are not unmapped because they do not matter. They are unmapped because they live above the level of code. Everything that *is* at the level of code already has a place in the rest of this book.

## Deep modules — a goal worth knowing

John Ousterhout's **deep modules** are his answer to the advice that classes should be small: a good module offers a lot of functionality behind a simple interface; a *shallow* one costs almost as much to learn as it gives back (*A Philosophy of Software Design*, 2018).

The idea is older than its name. In 1972 Parnas chose each module's interface "to reveal as little as possible about its inner workings" ([Parnas](https://www.win.tue.nl/~wstomv/edu/2ip30/references/criteria_for_modularization.pdf)). In 1983 Lampson wrote that an interface "should capture the minimum essentials of an abstraction" ([Lampson](https://bwlampson.site/33-Hints/Acrobat.pdf)).

It also gets criticism, and part of it is right:

- **"Simple" is never defined.** Lebedev says so directly ([*Not My Philosophy of Software Design*](https://andremoniy.medium.com/not-my-philosophy-of-software-design-13d9f1e09451)). Koppel asks how you would test it, and finds that "intuition and experience are the sole arbiters here" ([Koppel's review](https://www.pathsensitive.com/2018/10/book-review-philosophy-of-software.html)).
- **A short signature can hide a big interface.** Ousterhout's own example is the Unix file API, with five basic calls. Koppel answers that `open` alone may return 20 error codes. Ousterhout replies that most people can do most of their work without such details, "even though they sometimes matter" ([their discussion](https://groups.google.com/g/software-design-book/c/DvnQ1Bvqy30)).
- **Some good modules aren't deep.** Koppel's specification of a stack is longer than his implementation, and a stack is still a good abstraction.

Most of this comes from blog posts and a mailing list, and I found no study that measures depth itself.

By this chapter's test, *deep* is not actionable. Two reviewers can agree that modules should be deep, and still disagree about the one in front of them. Ousterhout himself calls depth "an objective" in that discussion. Like CUPID, it names the destination.

It is still worth knowing, because it asks a question that is easy to forget: **what does this piece cost the people who call it?** Every split adds one more interface to learn. The route is in [Chapter 2](../chapter2/README.md):

- Give the caller one function instead of steps to remember, and a type instead of a rule ([Axiom 2](../chapter2/axiom-02-hard-to-misuse.md)).
- Show what the caller does have to know, such as a failure, instead of hiding it to look simpler ([Axiom 8](../chapter2/axiom-08-honest-total-signatures.md)).
- Before keeping a small function, check that it saves its callers something ([Axiom 9](../chapter2/axiom-09-cohesion.md#when-not-to)).

None of this turns depth into something you can measure. It gives you something specific to disagree about.

## So what do I reason with instead?

When reading and writing code, we need tools: a precise vocabulary to evaluate each line, each piece of data and each function, along several dimensions. Something to argue about trade-offs with, and to describe them properly.

SOLID does not give us that:

- In practice, it became ceremony that much of the industry applies by reflex, and the letters survive mostly as names for symptoms.
- In theory, it wraps universal concerns in OOP-specific mechanisms. Half of it is structure that can be enforced but says nothing; the other half is judgment that tools cannot enforce.

CUPID comes closer. It is an ally that points toward a destination, but it stops at the same ceiling: it cannot give you the route.

Both let me *name* what I am looking at. Neither helps me *create* it.

So the question is not "how do I obey five principles, or chase five properties?". It is:

**What building blocks give me a precise vocabulary and metrics to reason about code?**

And once I have them:

**How can I enforce them in the code itself, so I do not depend on anyone's discipline at review time?**

The compiler is the cheapest place to enforce them. But a compiler enforces ceremony just as happily: the `IFoo` next to its only `Foo` compiles fine. So what it enforces has to be a decision, not ceremony (see [*Enforce decisions, not ceremony*](#enforce-decisions-not-ceremony)). That leads to the goal of this book.

## The goal: a codebase that is a search oracle

### Correct means "matches a specification"

There is no correctness without a specification, and a real program's specification lives in three places:

- the **intent** in someone's head;
- the part **written down**: types, signatures, tests;
- the **implicit** properties nobody writes: no crash, no null dereference.

A machine can check only the last two. Whatever stays in someone's head is invisible to any checker, however strong.

### Oracles

An [oracle](https://en.wikipedia.org/wiki/Test_oracle) is anything you can hand a candidate and ask: *is this correct?* What matters is whether its answers can be trusted ([Barr et al., *The Oracle Problem in Software Testing: A Survey*](https://discovery.ucl.ac.uk/1471263/)):

- **Sound:** when it says *yes*, the answer really is correct.
- **Total:** sound, and it always gives a definite answer. A **partial** oracle can be trusted in only one direction.

A test suite is a partial oracle. A red test is trustworthy: something is wrong. A green test only means "not wrong in the ways these tests check". An empty method, or one that always returns `true`, can pass. Testing can show the presence of bugs, never their absence ([Dijkstra, *Notes on Structured Programming*](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD249.html)).

### Search oracles

A **search** produces many candidates and looks for one that is acceptable. A **search oracle** is an oracle that can drive that search ([Kumar, *A Type System Is a Search Oracle*](https://hiraditya.github.io/posts/a-type-system-is-a-search-oracle/)). It needs three things:

- **Sound:** its *yes* means correct. Otherwise the search stops on a wrong answer and never knows.
- **Fast:** a search asks many times.
- **Informative when it says no:** it says *where* and *why*, so the next candidate is better, not just different.

With a search oracle, brute force becomes a method: produce a candidate, ask, read the rejection, fix, ask again. With a sound oracle you end with a program that satisfies the written specification, or with nothing, and you know which. With a partial oracle the search "succeeds" on programs that are still wrong, and you are back to reading the code. Kumar puts it in two sentences: "A cheap verifier turns a mediocre generator into a good one. Brute force becomes admissible."

### What a search oracle did for mathematics

A proof written in [Lean](https://lean-lang.org/) is checked by its kernel: it either checks or it doesn't, and when it doesn't, Lean names the step that failed. That is a total search oracle.

- **AlphaProof** (Google DeepMind) learned to find Lean proofs by trying millions and keeping what Lean accepted. Together with AlphaGeometry 2 it reached silver-medal level at the 2024 International Mathematical Olympiad ([*Nature*, 2025](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/)).
- **Aristotle** (Harmonic) reached gold-medal-equivalent level in 2025, built on Lean proof search ([Achim et al., 2025](https://arxiv.org/abs/2510.01346)).

Other systems reached gold in 2025 with proofs in plain language, which humans had to grade. The Lean proofs needed no grader: the checker had already said yes.

Ordinary programming languages show it too. In a study Kumar cites, GPT-5 solved 22 of 56 problems in Idris, a strongly typed language with little training data. Fed the compiler's own errors, it solved 54 of 56 ([Li & Krishnamachari, 2026](https://arxiv.org/abs/2602.11481)).

### The cheapest oracle is the compiler

A bug can be found at many points, from far to near:

| Where the bug shows up | What it costs to ask |
|---|---|
| Performance test | A production-like environment, data, and a long run. |
| Product test | The whole product bootstrapped. |
| Component test | The component (a service or a library), its own dependencies, simulators for third parties. Still compile, bootstrap, run. |
| Function test | Milliseconds, but a separate step: someone has to decide to run it. |
| Compiler | Nothing. It answers while I type, and points at the line. |

Every rung down is faster, cheaper, and closer to the line that is wrong. This is [shift left](https://en.wikipedia.org/wiki/Shift-left_testing) taken to its end: not "test earlier", but **make the mistake fail to compile**.

It helps a human, who sees the error before the commit instead of in the incident review. It helps an LLM even more: a precise, instant *no* is what lets it fix its own code in a loop, without a human in it. The more the compiler knows, the further that loop goes on its own.

### A default compile promises too little

How sound the compiler's *yes* is depends, in Kumar's words, on "how much a successful compile promises". Out of the box, a C# or Java compile says that names resolve and types line up. It does not say:

- that nothing is `null`;
- that every failure is handled;
- that every case of a closed set is covered;
- that a `string` is a valid email;
- that an object is fully built.

Every gap is a place where a wrong program compiles.

This book is about closing those gaps through deliberate choices about what the code *is*. When teams talk about code quality, the conversation often turns to static analysis tools such as SonarQube. They are useful: they catch known patterns in code that already exists. But they inspect code after it is written. The choices in this book make whole classes of mistake impossible to write, so that a codebase that follows them everywhere is clean by design, not by inspection.

Every axiom in [Chapter 2](../chapter2/README.md) is chosen with one question: *does it move part of the specification into the compiler?*

- What a function needs and does is in its signature, not in a global or a locator ([Axiom 1](../chapter2/axiom-01-explicit-over-implicit.md)).
- What a caller can get wrong is caught by the compiler, not by a person or in production ([Axiom 2](../chapter2/axiom-02-hard-to-misuse.md)).
- A missing value becomes a type, not a `null` ([Axiom 15](../chapter2/axiom-15-maybe.md)).
- A failure becomes part of the signature ([Axiom 8](../chapter2/axiom-08-honest-total-signatures.md), [Axiom 18](../chapter2/axiom-18-result.md)).
- A malformed value can't be built ([Axiom 20](../chapter2/axiom-20-value-objects.md)), nor an illegal combination of fields ([Axiom 24](../chapter2/axiom-24-illegal-states.md)).
- A forgotten case is flagged by the compiler ([Axiom 13](../chapter2/axiom-13-pattern-matching.md), [Axiom 23](../chapter2/axiom-23-discriminated-unions.md)).
- A call in the wrong order doesn't compile ([Axiom 29](../chapter2/axiom-29-typestate.md)).
- [Axiom 10](../chapter2/axiom-10-connascence.md) names the line: *enforced by the compiler* versus *carried by convention*.

Each one moves a mistake, as Kumar says, "from the expensive category to the cheap one".

**When not to.** Even a total oracle converges on the specification you *wrote*, not the one you *meant*. If the written specification is wrong, the search returns a verified wrong program. Types check shape, not intent, so tests and people still own intent, algorithms and performance. The goal is not to replace them. It is to leave them only the questions the compiler cannot answer.

---

Next: [Chapter 2](../chapter2/README.md) →
