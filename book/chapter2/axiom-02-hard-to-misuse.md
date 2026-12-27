# Axiom 2 — Easy to use correctly, hard to misuse

**For every function you offer, ask two questions: what can a caller get wrong, and who tells them? Then shape the function so that a wrong call can't be written. Do it every time, not only where a mistake looks expensive.**

- The correct call is the obvious one, and the shortest one to write.
- A wrong call doesn't compile. Where that isn't possible, it fails the first time it runs, and says why.

[Axiom 1](axiom-01-explicit-over-implicit.md) is for the reader: what a call needs and does can be seen. This one is for the caller: what the call allows. They are not the same. `Transfer(Account from, Account to)` hides nothing, and it is still easy to call the wrong way round.

Like Axioms [0](axiom-00-ubiquitous-language.md) and [1](axiom-01-explicit-over-implicit.md), this one builds nothing on its own. Many of the axioms that follow are ways of applying it: each takes away one mistake a caller could make.

---

## Definitions

The name comes from Scott Meyers, who asks two things of an interface [1]:

- **Easy to use correctly.** People get it right "because that's the path of least resistance".
- **Hard to use incorrectly.** The interface anticipates the mistakes people might make, and makes them "difficult — ideally impossible — to commit".

An interface here is anything someone calls: a function, a type, a library, an HTTP API. Not the `interface` keyword.

### Who tells the caller?

As it stands, "hard to use incorrectly" is a wish. It becomes a rule when you ask, for each possible mistake, who tells the caller about it. From best to worst:

1. **The compiler.** The wrong call can't be written.
2. **The first run.** The wrong call compiles, but fails at once and says why, in a test or on the developer's machine.
3. **A person.** A reviewer who notices, or a comment someone has to read.
4. **Production.** Nobody notices until the damage is done.

Improving an interface means moving a mistake up this list. Rusty Russell scores interfaces in the same way, with ten steps instead of four [2]. It is also the order in which [Chapter 1](../chapter1/README.md#the-cheapest-oracle-is-the-compiler) ranks the places where a bug can show up, seen from the caller's side.

---

## Example

A hotel reservation, and a log line. The first is one call with confusing arguments, the second a call that only works after others.

### Arguments the caller can confuse

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// ❌ Which one is the room? April 3 or March 4? What is true?
Reserve("204", "1187", "03/04/2026", "06/04/2026", true);

// ✅
ReserveRoom(roomId, guestId, Stay.StartingOn(arrival, nights: 3));
```

</td>
<td>

```java
// ❌ Which one is the room? April 3 or March 4? What is true?
reserve("204", "1187", "03/04/2026", "06/04/2026", true);

// ✅
reserveRoom(roomId, guestId, Stay.startingOn(arrival, 3));
```

</td>
</tr>
</table>

| Mistake | Who told them before | Who tells them now |
|---|---|---|
| Swap the room and the guest. | Production. | The compiler: a `GuestId` is not a `RoomId`. |
| Read the date the wrong way round. | Production: the guest finds no room. | The compiler: `arrival` is a date, not a text. |
| Leave before arriving. | Production. | Nobody has to: there is no departure date to get wrong. |
| Pass `true` without knowing that it means *only hold the room*. | A person, if they look it up. | Nobody has to: holding a room is another function, `HoldRoom`. |
| Ask for 0 nights. | Production. | The first run: `Stay` refuses it, and says why. |

The last one is the second step of the list. The compiler can't tell 0 from 3, so `Stay` does, when it is built:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public sealed record Stay
{
    public DateOnly Arrival { get; }
    public int Nights { get; }

    private Stay(DateOnly arrival, int nights) =>
        (Arrival, Nights) = (arrival, nights);

    public static Stay StartingOn(DateOnly arrival, int nights) =>
        nights > 0
            ? new Stay(arrival, nights)
            : throw new ArgumentOutOfRangeException(
                nameof(nights), "A stay has at least one night.");
}
```

</td>
<td>

```java
public record Stay(LocalDate arrival, int nights) {
    public Stay {
        if (nights < 1)
            throw new IllegalArgumentException(
                "A stay has at least one night.");
    }

    public static Stay startingOn(LocalDate arrival, int nights) {
        return new Stay(arrival, nights);
    }
}
```

</td>
</tr>
</table>

### Steps the caller must remember

Every log line about a login must say who logged in, and how. In this design, the caller first adds the values to a shared context, then logs an event, then clears the context:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// ❌ The caller has to know the steps.
AppLog.AddContext("userId", userId);
AppLog.AddContext("method", method);
AppLog.Info(LogEvent.UserLoggedIn);
AppLog.ClearContext();
```

</td>
<td>

```java
// ❌ The caller has to know the steps.
AppLog.addContext("userId", userId);
AppLog.addContext("method", method);
AppLog.info(LogEvent.USER_LOGGED_IN);
AppLog.clearContext();
```

</td>
</tr>
</table>

What can a caller get wrong, and who tells them?

| Mistake | Who tells them |
|---|---|
| Leave out `method`. | Production: the line has no method when someone needs it. |
| Write `"user_id"` instead of `"userId"`. | Production: a search for the user doesn't find the line. |
| Add a value that has nothing to do with a login. | A person, if they know the right list by heart. |
| Forget to clear the context. | Production: the next line carries this user's id. It isn't incomplete, it is *wrong*. |

All four compile, run and look fine in a review, because nothing in the code says which values this event needs. Now one function per event, with everything the event needs as a parameter:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public static partial class LoginLogs
{
    [LoggerMessage(Level = LogLevel.Information,
        Message = "User {UserId} logged in with {Method}")]
    public static partial void LogUserLoggedIn(
        this ILogger logger, UserId userId, LoginMethod method);
}

// ✅ The call
logger.LogUserLoggedIn(userId, LoginMethod.Password);
```

</td>
<td>

```java
public final class LoginLogs {
    private LoginLogs() {}

    public static void logUserLoggedIn(
            Logger logger, UserId userId, LoginMethod method) {
        logger.atInfo()
            .addKeyValue("userId", userId.value())
            .addKeyValue("method", method)
            .log("User logged in");
    }
}

// ✅ The call
LoginLogs.logUserLoggedIn(logger, userId, LoginMethod.PASSWORD);
```

</td>
</tr>
</table>

| Mistake | Who tells them |
|---|---|
| Leave out `method`. | The compiler: an argument is missing. |
| Swap the two values. | The compiler: a `LoginMethod` is not a `UserId`. |
| Misspell a key. | The caller doesn't write keys anymore. |
| Forget to clear the context. | There is no context to clear. |
| Add a parameter that doesn't belong, such as `cpuCount`. | A person, and now it is easy: it stands out in the signature, next to a name that says *user logged in*. |

One mistake is left, and it isn't the caller's: the body of `logUserLoggedIn` can still forget to write a parameter. It is made and reviewed in one place instead of at every call. In C#, the generator behind `[LoggerMessage]` even warns about it.

One detail in the C# version: `{UserId}` prints whatever `ToString()` returns, and a record's default is `UserId { Value = 42 }`. So `UserId` overrides `ToString()` to return its value.

---

## Problem / forces

Nobody sets out to design an interface that is easy to misuse. It happens because:

- **The author knows the rules.** Whoever writes the function knows the order of the steps and the meaning of each argument. The mistakes are invisible from the inside.
- **A flexible interface looks like less work.** One `Info(event)` for everything is shorter to write than one function per event. The knowledge doesn't disappear: every caller has to carry it.
- **Discipline looks free.** "Remember to clear the context" costs nothing to write down. It is paid at every call, by everyone, forever.
- **A test at the call hides the problem.** When a call is easy to get wrong, the usual reaction is to test that each caller got it right. That treats the symptom. The cause is an interface that allows the mistake.

---

## Why

**1. It works for every caller.**
A comment helps the callers who read it. A review helps the calls that get reviewed. A signature helps every call, including the ones written next year by someone who has never met the author.

**2. The fix is made once.**
Making one function harder to misuse is one change. Teaching its rules to every caller never ends.

**3. The mistakes nobody would see are the ones that matter most.**
A wrong amount on an invoice gets a phone call. A log line without its user id gets nothing, until the day it is the only evidence. The fewer people look at the result of a call, the more the call itself has to guarantee.

**4. One way is easier than choosing.**
"Do it where a mistake would hurt" sounds reasonable, but it is a second decision for every function, and two people will answer it differently. The function you judged harmless gets a new caller next year, and nobody judges it again. One more type or one more function takes minutes to write. Doing it always leaves nothing to debate.

**5. A review can look at what matters.**
When the compiler checks that nothing is missing or swapped, the reviewer can ask the question only a person can answer: is this the right thing to do here?

---

## How to find the mistakes

- **Write the call first.** Meyers: "Write calls to an API before the functions have been declared" [1]. The call you wish you could write is usually the one that is easy to get right.
- **Go through the mistakes one by one:** leave something out, swap two arguments, pass a value that makes no sense, call things in the wrong order, call twice, ignore the result.
- **When someone misuses it, change the interface.** Meyers again: "yes, modify the interface!" [1]. The second person to make a mistake is telling you about the function, not about themselves.

---

## Trade-offs

- **More types and functions, each doing less.** One function per event is more code than one function for all of them. Each is trivial, and the names form a list of everything that can happen.
- **A new requirement breaks every caller.** Inside one codebase that is the point: the compiler lists every place to fix. In a published library it is a breaking change, and has to be planned as one.
- **You won't think of every mistake.** Meyers asks for two things: anticipate what you can, and watch how the interface is misused [1].

---

## When NOT to

- **When the compiler can't know.** Whether an order number exists, or a file is there, is only known when the program runs. Then the second step of the list is the best there is: fail at once, and say why.
- **When the guarantee makes the correct call hard to write.** The first half of the name comes first. An interface nobody can misuse, because nobody can work out how to use it, is not an improvement.

---

## References

[1] **Scott Meyers**, *Make Interfaces Easy to Use Correctly and Hard to Use Incorrectly*, in Kevlin Henney (ed.), *97 Things Every Programmer Should Know*, O'Reilly, 2010. "The best way to prevent incorrect use is to make such use impossible."
<https://github.com/97-things/97-things-every-programmer-should-know/blob/master/en/thing_55/README.md>

[2] **Rusty Russell**, *How Do I Make This Hard to Misuse?*, 2008. A ten-step scale for interfaces, from "It's impossible to get wrong" and "The compiler/linker won't let you get it wrong" down to following a convention and reading the documentation.
<https://ozlabs.org/~rusty/index.cgi/tech/2008-03-30.html>

[3] **Mark Seemann**, *Poka-yoke Design: From Smell to Fragrance*, ploeh.dk, 2011. The same idea under its name from Lean, *poka-yoke* (mistake-proofing): "APIs that make it as hard as possible to do the wrong thing". Also cited in [Axiom 1](axiom-01-explicit-over-implicit.md).
<https://blog.ploeh.dk/2011/05/24/Poka-yokeDesignFromSmelltoFragrance/>

---

← Previous: [Axiom 1 — Explicit over implicit](axiom-01-explicit-over-implicit.md) · Next: [Axiom 3 — Data is not Behavior](axiom-03-data-is-not-behavior.md) →
