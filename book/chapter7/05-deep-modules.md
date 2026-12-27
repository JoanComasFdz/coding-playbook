# Deep Modules, Small Interfaces

A module is deep when it does a lot for its caller and asks the caller to know little. This Play is about how to get there: list what the caller has to know, and remove what it doesn't need. Depth is the result.

"Module" here means any unit with an interface and something behind it: a function, a class, a whole [component](../chapter2/README.md#components). That is Parnas's and Ousterhout's sense, wider than the static class of functions that [Axiom 3](../chapter2/axiom-03-data-is-not-behavior.md) calls a module.

## Problem / forces

- **Every split adds an interface.** Small pieces are easy to read one by one, but each has a name, parameters and rules that its callers must learn. Enough of them, and understanding how the pieces fit costs more than the pieces saved.
- **Every merge can hide too much.** One big function with a short signature looks simple, until a caller needs something the signature didn't say.
- **"Make it deep" doesn't say what to do.** It describes a good result, not a step toward it.

## Where this comes from, and what is wrong with it

The idea is older than its name. In 1972 Parnas chose each module's interface "to reveal as little as possible about its inner workings" [1]. In 1983 Lampson wrote that an interface "should capture the minimum essentials of an abstraction" [2]. Ousterhout gave it the name and the picture in 2018: a deep module offers a lot of functionality behind a simple interface [3].

The criticism is worth knowing, because part of it is right:

- **"Simple" is never defined.** Lebedev says so directly [4]. Koppel asks how you would test it, and finds that "intuition and experience are the sole arbiters here" [5]. I agree with both. Ousterhout himself uses depth "as an objective" [6], and an objective doesn't tell you what to do next.
- **A short signature can hide a big interface.** Ousterhout's own example of a deep module is the Unix file API, with five basic calls. Koppel answers that `open` alone may return 20 error codes, and that an annotated version of its standard takes over 3000 words [5]. Ousterhout replies that most people can do most of their work without those details, "even though they sometimes matter" [6]. Both are right, and that is the problem: the details still matter to whoever hits them.
- **Some good modules aren't deep.** Koppel's specification of a stack is longer than his implementation, and a stack is still a good abstraction [5].

Most of this criticism comes from blog posts and a mailing list, and I found no study that measures depth itself.

What I do about it is compare what the caller has to know with the module and without it. That isn't new either: Ousterhout's course notes already compare the time spent learning a class with the time it saves [7]. I only turn the comparison into a list you can write down.

**It is still not mechanical.** Two people can write different lists for the same function, and no tool will give you a score. I keep it because it is the question the other rules leave open. [Cohesion](../chapter2/axiom-09-cohesion.md) says what belongs together, and warns against [scattering one thought](../chapter2/axiom-09-cohesion.md#when-not-to) over many helpers. It doesn't ask what each new interface costs the people who call it. Someone has to.

## What I do today

- **List what the caller has to know.** Parameters, the order of the calls, failures, special values, side effects, and cost where it matters. All of it is the interface, whether the signature shows it or not.
- **For each item, ask whether the caller needs it for its own decision.** If it doesn't, move it inside. If it does, show it in the signature ([Axiom 8](../chapter2/axiom-08-honest-total-signatures.md)).
- **Remove knowledge with the tools this book already has.** A type replaces a rule to remember ([Axiom 20](../chapter2/axiom-20-value-objects.md)), and one function replaces a sequence of calls ([Axiom 2](../chapter2/axiom-02-hard-to-misuse.md#steps-the-caller-must-remember)). Khorikov has a quick check for the second: one goal of the caller should take one operation [8].
- **Imagine the module is gone.** If every caller would then have to know more, the module earns its interface. If nothing changes for them, it only passes the call through. This is the *deletion test* from Matt Pocock's design notes [9].

## Why

- **Both sides have the same unit.** Functionality divided by interface cost compares two different things. What the caller knows with the module and what it would have to know without it can be put next to each other.
- **What the caller knows is what it depends on.** Each item on the list is a [Connascence](../chapter2/axiom-10-connascence.md) between the caller and the module. A shorter list means fewer changes that reach the callers.
- **It keeps the signature honest.** Leaving a failure out makes a module look deeper, but the caller still has to know about it. The list has the same length, and now one item is invisible.

## C#/Java example

### Paying in installments

A customer pays 100 € in three parts. Each part is 33.33 €, and one cent is left over. `Money` holds cents, and `InstallmentCount` is never below one.

**Two small functions,** each one correct:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// ❌ every caller has to finish the job
var installment = CalculateInstallment(total, count);
var remainder = CalculateRemainder(total, count);
var last = new Money(
    installment.Cents + remainder.Cents);
```

</td>
<td>

```java
// ❌ every caller has to finish the job
var installment = calculateInstallment(total, count);
var remainder = calculateRemainder(total, count);
var last = new Money(
    installment.cents() + remainder.cents());
```

</td>
</tr>
</table>

**One function** that returns the finished plan:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// ✅ the module finishes it
public static IReadOnlyList<Money> SplitIntoInstallments(
    Money total, InstallmentCount count)
{
    var installment = new Money(total.Cents / count.Value);
    var remainder = total.Cents % count.Value;
    var last = new Money(installment.Cents + remainder);
    return Enumerable.Repeat(installment, count.Value - 1)
        .Append(last)
        .ToList();
}
```

</td>
<td>

```java
// ✅ the module finishes it
public static List<Money> splitIntoInstallments(
        Money total, InstallmentCount count) {
    var installment = new Money(total.cents() / count.value());
    var remainder = total.cents() % count.value();
    var last = new Money(installment.cents() + remainder);
    var equalOnes =
        Collections.nCopies(count.value() - 1, installment);
    return Stream.concat(equalOnes.stream(), Stream.of(last))
        .toList();
}
```

</td>
</tr>
</table>

| The caller has to know | Two functions | One function |
|---|---|---|
| The total and the number of installments | yes | yes |
| That there can be a remainder | yes | no |
| Which installment gets it | yes | no |
| That both functions need the same arguments | yes | no |

With the first version, a caller that forgets the remainder loses a cent, and nothing tells it. With the second, no caller can. If a caller wants to say on the screen why the last installment is higher, the returned list shows it.

Nothing here is a secret likely to change, and nothing touches a database. The function is small and pure, and it is deep, because of what its callers no longer need to know.

### Opening a file

Java's file streams are a published disagreement about this idea. To read a file efficiently, you wrap a `FileInputStream` in a `BufferedInputStream`, and nothing tells you if you forget. Ousterhout says the file stream should buffer by default [3]. Lebedev answers that reading and buffering are two responsibilities, and that joining them leads to duplicated code or an ugly utility class [4].

I think they answer different questions. Ousterhout talks about what the caller has to know, Lebedev about how the inside is organized. You can have both: separate classes inside, and one function outside that puts them together. Both platforms have one for text files:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// A StreamReader over a FileStream
using var reader = File.OpenText(path);
```

</td>
<td>

```java
// A BufferedReader over a file's input stream
try (var reader = Files.newBufferedReader(path)) {
    …
}
```

</td>
</tr>
</table>

The caller knows it wants to read a text file. Whoever needs the parts can still combine them.

## Trade-offs & when NOT to

- **Deep doesn't mean big.** The inside can be many small, [cohesive](../chapter2/axiom-09-cohesion.md) parts that callers never see. Depth is no excuse for a long method either: in a study of about 785,000 Java methods, those of up to 24 lines needed less maintenance [10].
- **Little code can be worth a lot.** A value object has almost nothing inside, but its callers stop checking whether the value is valid ([Axiom 20](../chapter2/axiom-20-value-objects.md)). Judge it by the list, not by its lines.
- **Fewer promises also mean fewer uses.** Beck proves it for layers of a system: a weaker specification has "fewer applications but more implementations" [11]. When some callers need a detail you removed, give them a second function instead of a flag on the first.
- **Not for entry points.** The framework calls a controller, not your code, so there is no caller whose knowledge you could reduce. A controller that only translates HTTP and calls one function is fine.
- **Not for generalizing early.** A more general interface can be deeper, but only for callers that exist. Making one for callers you imagine adds parameters today's callers have to learn.

## What might change tomorrow

- Better evidence. If a study measures what callers have to know, and not only the size of methods or signatures, the list could become a real measure.
- The list itself. If I keep finding the same item on it, that item probably deserves a rule of its own, as the forgotten step already has in [Axiom 2](../chapter2/axiom-02-hard-to-misuse.md#steps-the-caller-must-remember).

[*Information hiding*](03-information-hiding.md) is the neighbor of this Play. It starts from a decision likely to change and hides it. This one starts from the caller, and also applies when nothing is likely to change.

## References

[1] **D.L. Parnas**, *On the Criteria To Be Used in Decomposing Systems into Modules*, Communications of the ACM 15(12), 1972. Paper.
<https://www.win.tue.nl/~wstomv/edu/2ip30/references/criteria_for_modularization.pdf>

[2] **Butler W. Lampson**, *Hints for Computer System Design*, 1983. Paper. An interface is also "a contract to deliver a certain amount of service", at a reasonable cost.
<https://bwlampson.site/33-Hints/Acrobat.pdf>

[3] **John Ousterhout**, *A Philosophy of Software Design*, Yaknyam Press, 2018, ch. 4 ("Modules Should Be Deep"). Book.

[4] **Andrey Lebedev**, *Not My Philosophy of Software Design*, 2024. Blog post, and a critical review of the whole book: "The notion of simplicity is not clearly defined."
<https://andremoniy.medium.com/not-my-philosophy-of-software-design-13d9f1e09451>

[5] **Jimmy Koppel**, *Book Review: A Philosophy of Software Design*, 2018. Blog post. Likes the book overall, and argues that an interface is as complex as its specification.
<https://www.pathsensitive.com/2018/10/book-review-philosophy-of-software.html>

[6] **John Ousterhout and Jimmy Koppel**, discussion of that review, software-design-book mailing list, October 2018. Ousterhout's answer: aiming for simple specifications alone leads to many tiny classes, so depth "weights a module's interface complexity by the amount of functionality".
<https://groups.google.com/g/software-design-book/c/DvnQ1Bvqy30>

[7] **John Ousterhout**, *Modular Design*, lecture notes for CS 190, Stanford University, 2018. Also defines the interface as "anything about the module that must be known to other modules".
<https://web.stanford.edu/~ouster/cgi-bin/cs190-winter18/lecture.php?topic=modularDesign>

[8] **Vladimir Khorikov**, *What is an implementation detail?*, Enterprise Craftsmanship. Blog post. If one goal takes more than one operation, "the class is most likely exposing some implementation details".
<https://enterprisecraftsmanship.com/posts/what-is-implementation-detail/>

[9] *The /codebase-design Skill*, documentation of Matt Pocock's skills repository, 2026. Defines depth as how much behavior a caller can use per unit of interface it has to learn.
<https://www.aihero.dev/skills-codebase-design>

[10] **Shaiful Chowdhury, Gias Uddin, Reid Holmes**, *An Empirical Study on Maintainable Method Size in Java*, MSR 2022. Paper. Measures the size of methods, not their depth.
<https://arxiv.org/pdf/2205.01842>

[11] **Micah Beck**, *On the Hourglass Model*, draft of 2016; published in Communications of the ACM 62(7), 2019. Paper. The quote is from the draft.
<https://arxiv.org/pdf/1607.07183>
