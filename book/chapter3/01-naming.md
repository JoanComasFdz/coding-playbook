# Naming

> "Clearly, only requiring 'meaningful', 'descriptive', or 'self-documenting' names is insufficient."
> — Florian Deissenboeck and Markus Pizka [1]

"Use descriptive names" is advice everybody gives and few explain. This file says what it means and how to do it.

Two parts of naming already have a home. [Axiom 0](../chapter2/axiom-00-ubiquitous-language.md) says where the words come from: one word per concept, taken from the domain. [Axiom 3](../chapter2/axiom-03-data-is-not-behavior.md#definitions) says which form they take: nouns for data, verbs for functions. What is left is which words go into a name, and when it has enough of them.

> **Work in progress.** What is missing is under *Open questions*.

---

## The test

**A name is descriptive when the reader can use the thing without opening it.**

It can fail in three ways:

- **Wrong.** The name says something the code doesn't do: a `ContainsField` that returns the field. The reader trusts it and is misled.
- **Too general.** The name is true, and doesn't help. Deissenboeck and Pizka's example is a function that computes a permutation. `transformation` satisfies most coding conventions, but it could mean many things. `permutation` is the name [1].
- **Too detailed.** The name says how, so it changes when the implementation does, and its callers with it.

So a good name is true, specific, and about *what*, not *how*.

---

## Choosing the words

### Decide what to say, then how to say it

Feitelson and his colleagues studied how developers choose names and found three decisions [2]:

1. **Which concepts** belong in the name?
2. **Which word** stands for each one?
3. **In which order** do they go?

The first matters most. Ask what the thing holds or does, and what it is used for. When you feel a comment is needed to explain it, the words of that comment probably belong in the name.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// Don't: a limit on what?
const int Limit = 3;

// Do: what is counted (payment attempts),
// that it is a maximum, and per what
const int MaximumPaymentAttemptsPerOrder = 3;
```

</td>
<td>

```java
// Don't: a limit on what?
static final int LIMIT = 3;

// Do: what is counted (payment attempts),
// that it is a maximum, and per what
static final int MAXIMUM_PAYMENT_ATTEMPTS_PER_ORDER = 3;
```

</td>
</tr>
</table>

In their experiment, two judges compared names chosen with these three steps to names chosen without them. Where the judges agreed, they preferred the first kind two to one [2]. A later study confirmed it, and found that only telling people "longer names are better" doesn't help [3]. The thinking helps, not the length.

### Start honest, then improve

The right name rarely comes first. Arlo Belshee treats naming as a series of small renames [4]. In short:

1. **Say one true thing** the function does.
2. **Say everything it does** that a caller relies on, however ugly the name gets.
3. **Read that name.** If two parts have nothing to do with each other, the function may need splitting (see *Long names are fine*).
4. **Say why the caller wants it.** `StoreFlightToDatabaseAndShowOnScreen` becomes `BeginTrackingFlight`.

You can stop at any step, and the code is better than before.

### Imagine a second implementation

Kent Beck's exercise for functions: imagine a second, very different implementation, and ask whether it would have the same name [5]. `LinearSearchFor` wouldn't. `SearchFor` might. `Includes` would, because it says what the caller wants to know.

---

## What to leave out

**Leave out what the reader can see on the same line, not what they could look up.**

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// Fine: the argument says what is added and saved
employees.Add(newEmployee);
orderStore.Save(order);

// Don't: get what?
var result = repository.Get();

// Do
var samples = samplesRepository.GetSamples();
```

</td>
<td>

```java
// Fine: the argument says what is added and saved
employees.add(newEmployee);
orderStore.save(order);

// Don't: get what?
var result = repository.get();

// Do
var samples = samplesRepository.getSamples();
```

</td>
</tr>
</table>

Some guidelines go further and leave out everything the type or the class already says [6]. `samplesRepository.Get()` follows them, and I still write `GetSamples()`:

- **`Get` only works if the variable is well named,** and each caller picks that name. `GetSamples` works for all of them.
- **The reader may not remember the type.** It is declared somewhere else, and going back and forth is what a good name avoids.
- **It can be searched.** `GetSamples` finds its callers; `Get` finds everything.
- **It leaves room.** `GetSampleById` and `GetExpiredSamples` fit next to it.

So a function that returns something says what it returns. A generic type is the exception: `List<T>` and `IRepository<T>` have no noun to use.

What never earns its place is a word that fits anything: `data`, `info`, `value`, `Manager`, `Helper`. If nothing better comes to mind, see *When no name comes*.

---

## Long names are fine

A name is as long as it needs to be. What tells you something is how its parts are joined.

- **`For`, `When`, `If` narrow one action.** The function does one thing, in one situation:

  <table>
  <tr><th>C#</th><th>Java</th></tr>
  <tr>
  <td>

  ```csharp
  AddPickingJobForABackorderWhenStockArrives(…)
  AddPickingJobForASplitOrderWhenStockIsReserved(…)
  ```

  </td>
  <td>

  ```java
  addPickingJobForABackorderWhenStockArrives(…)
  addPickingJobForASplitOrderWhenStockIsReserved(…)
  ```

  </td>
  </tr>
  </table>

  These names are long because the business is. Each may be a few lines, and next to each other the long part is exactly what tells them apart. There is nothing to split. Moving each one to its own class is possible, and gives you classes with long names.

- **`And` joins two actions.** `ParseXmlAndStoreFlight` is a reason to ask whether they belong together. It is a question, not a rule. A shell function often does several steps, and then the answer is a name for the whole: `PlaceOrder`.

A situation in a name informs the caller; nothing checks it. When the function only makes sense in one state, let a type say it too ([Axiom 29](../chapter2/axiom-29-typestate.md)).

---

## The further away, the longer

The further a name is used from where it is declared, the more it has to say by itself. The Go team uses this as a rule of thumb [7].

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
var total = lines.Sum(l => l.Price);
```

</td>
<td>

```java
var total = lines.stream()
    .map(l -> l.price())
    .reduce(BigDecimal.ZERO, BigDecimal::add);
```

</td>
</tr>
</table>

`l` is enough here, because `lines` is right next to it. Sixty lines further down, the reader would have to remember `l` or scroll back. A public function is called from other files, so its name says the most.

---

## By kind

### Variables and parameters: the role, not the type

The type says what a value *is*. The name says what it is *for here* [8].

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// Don't: repeats the type
void Restock(WidgetFactory widgetFactory)

// Do: says why it is here
void Restock(WidgetFactory supplier)
```

</td>
<td>

```java
// Don't: repeats the type
void restock(WidgetFactory widgetFactory)

// Do: says why it is here
void restock(WidgetFactory supplier)
```

</td>
</tr>
</table>

This matters most when two parameters have the same type: `Transfer(Account from, Account to, Money amount)`, never `account1` and `account2`. When there is only one and its role is obvious, `Cart cart` is fine.

Could the type carry the role instead? Sometimes: see [Axiom 20](../chapter2/axiom-20-value-objects.md#when-not-to). When it does, `Seller seller` repeats itself. That is fine: the type stops the wrong call, and the name reads well in the body.

### Types: what it is

A noun that says what one instance is. If the only name that fits ends in `Manager` or `Helper`, the type probably has no single job ([Axiom 9](../chapter2/axiom-09-cohesion.md)).

### Functions: every one gets a verb

[Axiom 3](../chapter2/axiom-03-data-is-not-behavior.md#definitions) gives the rule. These are the details.

**The verb says which action runs.** A function called `Throughput` could calculate it, round it or format it; `CalculateThroughput`, `RoundThroughput` and `FormatThroughput` can't be confused. That holds for private helpers too. A step named after a domain phase keeps the domain's word and adds a verb: `RunEventTest`. When a word is both noun and verb, go by what the function does: `Report` fits a function that reports, not one that rounds a report.

**The verb is a promise.** Readers expect a `Contains` to return a boolean and a `Calculate` to change nothing. Høst and Østvold derived such expectations from a large body of Java code and call a method that breaks them a *naming bug* [9].

**Logging, tracing and metrics stay out of the name.** No caller relies on them, and they change whenever production needs them to, while the function's purpose stays the same. It is `SaveOrder`, never `SaveOrderAndLog`. They still make the function impure ([Axiom 5](../chapter2/axiom-05-side-effects.md#when-not-to)), so they belong in the shell.

The exception is a function whose whole job is to log. It starts with `Log` and names the event: `LogConnectionLost`. That includes log messages declared ahead of time, such as C#'s `[LoggerMessage]` methods and JBoss Logging's `@LogMessage` in Java. Their own documentation often leaves the prefix out (`PriorityItemProcessed`), but then the call reads like an event, not like a log line. What such a function takes, and when to call it, is in [Chapter 6](../chapter6/README.md).

**Some idioms count as verbs:**

- **Predicates** that start with `Is`, `Has` or `Can`: `IsValid`, `HasRole`. They read as a question where they are used: `if (order.IsPaid)`.
- **Conversions** named `ToX` or `FromX`: `ToTonnes`, `FromString`.
- **A factory named `Of`,** when it sits on the type it builds and always builds it: `Cart.Of(lines)` reads as "make a cart of these lines". One that may fail or build nothing gets a verb, such as `Parse` or `Calculate`. So does one on any other type, where `Of` hides what the function does: `MeanMargin.Of(samples)` returns a number, so it is `CalculateMeanMargin(samples)`.

**Three kinds of code are named differently,** for a good reason:

- **A name fixed by the language or a framework.** When you override or implement a member, it keeps the name you were given: Java's `hashCode()` and `iterator()`, C#'s `ToString()`.
- **A [domain-specific language](https://en.wikipedia.org/wiki/Domain-specific_language) (DSL), including one you build.** A SQL builder or a test helper follows the style of the language it imitates: `From`, `Where`, `Given`, `When`, `Then`. Verbs would make it harder to read for anyone who knows that language.
- **A test.** Nobody calls it, so its name states a fact instead of an action ([Chapter 4](../chapter4/02-readable-tests.md#a-test-name-states-a-fact)).

**Not every convention agrees.** Swift names a function by whether calling it changes anything: one that only computes an answer reads as a noun phrase (`x.distance(to: y)`), and verbs are kept for calls that change something (`x.sort()`) [8]. That tells the reader at the call whether it has an effect. This book follows C# and Java.

---

## When no name comes

Often the name isn't the problem:

- **The thing does too much,** so no word covers it. Split it ([Axiom 9](../chapter2/axiom-09-cohesion.md)).
- **It does too little,** and the name only repeats the line inside it. Put the line back.
- **You don't know the concept yet.** Ask someone who knows the domain ([Axiom 0](../chapter2/axiom-00-ubiquitous-language.md)). Until then, an honest ugly name beats a nice vague one.

---

## What the research says

- **Full words help.** 72 professional C# developers found defects 19% faster on average with words than with letters or abbreviations [10].
- **There is no single right name.** Two developers choose the same name for the same thing with a median probability of 6.9%. Most still understand each other's names [2]. So in a review, ask whether a name is understood, not whether you would have chosen it.

I found experiments about variables and functions, but none about types. What I say about types is experience and advice.

---

## Trade-offs & when NOT to

- **Long names fill the line.** I accept that; [Formatting](02-formatting.md#parameters-all-on-one-line-or-one-per-line) says where to break it.
- **Good names take time,** and the first one is often wrong. A rename is cheap inside one codebase. In a public API it breaks callers, so spend the time there first.
- **Conventional short names are fine where everyone knows them:** `i` in a short loop, `x` and `y` for coordinates, `id`.
- **An existing codebase has its names.** One consistent word that isn't ideal beats two good ones.

---

## Open questions

- **This book's own examples.** Some use a bare `Get`, `Find` or `Load` (`cartStore.GetAsync(id)`). Should they say what comes back?
- **The coding rules.** The [C#](../chapter2/coding-rules-csharp.md) and [Java](../chapter2/coding-rules-java.md) files have the verb rule, the logging rule and the rule for test names. Which others belong there?

---

## References

[1] **Florian Deissenboeck and Markus Pizka**, *Concise and Consistent Naming*, Software Quality Journal 14, 2006, pp. 261–282. Defines a *correct* name as the concept's own name or a more general one, and a *concise* name as exactly the concept's name.
<https://itestra.com/media/publications/concise-consistent-naming-journal.pdf>

[2] **Dror Feitelson, Ayelet Mizrahi, Nofar Noy et al.**, *How Developers Choose Names*, IEEE Transactions on Software Engineering. The three-step model, the 6.9% and the two-to-one result.
<https://arxiv.org/abs/2103.07487>

[3] **Alpern, Feitelson et al.**, *Reproducing, Extending, and Analyzing Naming Experiments*, 2024.
<https://arxiv.org/abs/2402.10022>

[4] **Arlo Belshee**, *Naming as a Process*, Deep Roots, 2019. The full version has more steps. The flight example is adapted from it.
<https://www.digdeeproots.com/articles/on/naming-process/>

[5] **Kent Beck**, *Smalltalk Best Practice Patterns*, Prentice Hall, 1997, "Intention Revealing Selector", pp. 49–51: "Name methods after what they accomplish."

[6] **Bob Nystrom**, *Long Names Are Long*, 2016. A name should be *clear* (you know what it refers to) and *precise* (you know what it does not refer to); anything beyond that is left out, including what the type or the surrounding context already says.
<https://journal.stuffwithstuff.com/2016/06/16/long-names-are-long/>

[7] **Andrew Gerrand**, *What's in a name?*, 2014: "The greater the distance between a name's declaration and its uses, the longer the name should be."
<https://go.dev/talks/2014/names.slide>

[8] **Swift.org**, *API Design Guidelines*: "Name variables, parameters, and associated types according to their roles, rather than their type constraints." The `supplier` example is theirs. Functions that only compute an answer "should read as noun phrases, e.g. `x.distance(to: y)`, `i.successor()`"; functions that change something read as imperative verb phrases, e.g. `print(x)`, `x.sort()`.
<https://www.swift.org/documentation/api-design-guidelines/>

[9] **Einar W. Høst and Bjarte M. Østvold**, *Debugging Method Names*, ECOOP 2009, pp. 294–317. The `ContainsField` example is theirs. In a sample of 50 reported naming bugs, the authors judged 30% to be false alarms.

[10] **Johannes Hofmeister, Janet Siegmund and Daniel V. Holt**, *Shorter Identifier Names Take Longer to Comprehend*, SANER 2017.
<https://www.se.cs.uni-saarland.de/publications/docs/HoSeHo17.pdf>

### Sources to verify

- **Eran Avidan and Dror Feitelson**, *Effects of Variable Names on Comprehension*, ICPC 2017. Cited by others for the finding that misleading names are worse than meaningless ones. A small study (nine developers), not yet read in the original.
- **Robert C. Martin**, *Clean Code*, 2008, the chapter on names; **Steve McConnell**, *Code Complete*, the chapter on variable names; **Felienne Hermans**, *The Programmer's Brain*, 2021, the chapter on naming.

---

← [Chapter 3 Contents](README.md) · Next: [Formatting](02-formatting.md) →
