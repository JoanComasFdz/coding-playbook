# Axiom 20 — Value objects

**A value object is a small immutable type whose only way in is a factory that checks the input and returns a `Result`: a `Success` holding a value the rest of the code can trust, or a `Failure` saying why not.**

- The check runs once, when the value is built. After that, the type itself is the proof that the rule holds.
- There is no other way to build one, so an invalid value can't exist.

[Axiom 8](axiom-08-honest-total-signatures.md#why) made functions total by narrowing their input types, with `NonZeroInt` as a placeholder. This axiom is how you build such types: a small immutable record ([Axiom 4](axiom-04-immutability.md)) whose construction *is* the check, and whose factory returns a `Result` ([Axiom 18](axiom-18-result.md)).

It is also where [Axiom 0](axiom-00-ubiquitous-language.md)'s names get teeth. The domain's word (`Username`, `EmailAddress`) becomes a type the compiler enforces, not a bare `string` that any other string can stand in for. And it is [Axiom 2](axiom-02-hard-to-misuse.md) applied to values: passing an invalid one, or one of the wrong kind, stops compiling.

Through [Axiom 10](axiom-10-connascence.md)'s lens, a value object turns a [Connascence of Meaning](axiom-10-connascence.md#connascence-of-meaning-com) (every call site re-checking what a bare string means) into a [Connascence of Type](axiom-10-connascence.md#connascence-of-type-cot). It also removes the [Connascence of Position](axiom-10-connascence.md#connascence-of-position-cop) between two parameters of the same type (see *Why*, point 3).

---

## Definitions

A [value object](https://en.wikipedia.org/wiki/Value_object) has three properties [1]:

- **Immutable.** No setters and no mutable internals ([Axiom 4](axiom-04-immutability.md)).
- **Equal by value.** Two instances with the same data are equal; there is no identity beyond the data. Records give you this for free. A hand-written class has to override `Equals`/`GetHashCode` (`equals`/`hashCode` in Java) consistently.
- **Valid by construction.** The constructor is private. The only way in is a static factory, `Parse` in C# and `parse` in Java, that checks the input once and returns `Result<T, string>`. Functional programmers call this a [smart constructor](https://wiki.haskell.org/Smart_constructors).

> **In Java, a value object is a `final class`, never a record.** A record's canonical constructor is always as visible as the record itself, so it can't be made private, and any caller can skip `parse`. A `final class` with a private constructor is the only way to keep `parse` as the one way in. It costs hand-written `equals` and `hashCode`; the example below shows them. C# has no such limit: a `sealed record` can have a private constructor.

The first two properties come from earlier axioms. The third is what this axiom adds: it turns a record from "some fields" into "proof that these fields follow a rule". A function that takes a `Username` never checks whether it is empty, because `Username.Parse` already did.

This axiom departs from three common defaults:

- **Bare primitives for domain concepts.** `CustomerProfile(string Username, string Email)` accepts any two strings, in either order, empty or not. Every function downstream re-checks, or trusts that someone else did.
- **A constructor that throws.** It moves the failure out of the return type and into the call stack, the dishonesty [Axiom 18](axiom-18-result.md#problem--forces) already ruled out. Building a value is not a special case.
- **A separate validation step.** With `Validate(profile)` called after `new CustomerProfile(...)`, the object exists before it is checked, and the next caller can forget the check. The only way to guarantee the check is to make building and checking one step.

The examples use `string` as the error type: cheap, readable in logs, and enough when the caller only reports the reason. When callers need to branch on the reason, use a typed error ([Axiom 18](axiom-18-result.md#trade-offs)).

---

## Example

The problem first: a record built from raw strings.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public sealed record CustomerProfile(string Username, string Email);

// All of these compile:
new CustomerProfile("", "joan@example.com");     // empty username
new CustomerProfile("joan", "not-an-email");     // malformed email
new CustomerProfile("joan@example.com", "joan"); // arguments swapped
```

</td>
<td>

```java
public record CustomerProfile(String username, String email) {}

// All of these compile:
new CustomerProfile("", "joan@example.com");     // empty username
new CustomerProfile("joan", "not-an-email");     // malformed email
new CustomerProfile("joan@example.com", "joan"); // arguments swapped
```

</td>
</tr>
</table>

Both arguments are strings, so the compiler has nothing to check: either order, either empty, either malformed.

The same record, built from value objects:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public sealed record Username
{
    public string Value { get; }
    private Username(string value) => Value = value;

    public static Result<Username, string> Parse(string raw)
    {
        if (string.IsNullOrWhiteSpace(raw))
            return new Failure<Username, string>("username is empty");
        if (raw.Length > 30)
            return new Failure<Username, string>("username is over 30 characters");
        return new Success<Username, string>(new Username(raw));
    }
}

public sealed record EmailAddress
{
    public string Value { get; }
    private EmailAddress(string value) => Value = value;

    public static Result<EmailAddress, string> Parse(string raw)
    {
        if (string.IsNullOrWhiteSpace(raw))
            return new Failure<EmailAddress, string>("email is empty");
        if (!raw.Contains('@'))
            return new Failure<EmailAddress, string>("email has no '@'");
        if (raw.Length > 254)
            return new Failure<EmailAddress, string>("email is over 254 characters");
        return new Success<EmailAddress, string>(new EmailAddress(raw));
    }
}

public sealed record CustomerProfile(Username Username, EmailAddress Email);
```

</td>
<td>

```java
public final class Username {
    private final String value;
    private Username(String value) { this.value = value; }
    public String value() { return value; }

    public static Result<Username, String> parse(String raw) {
        if (raw == null || raw.isBlank())
            return new Failure<>("username is empty");
        if (raw.length() > 30)
            return new Failure<>("username is over 30 characters");
        return new Success<>(new Username(raw));
    }

    @Override public boolean equals(Object o) {
        return o instanceof Username u && value.equals(u.value);
    }
    @Override public int hashCode() { return value.hashCode(); }
    @Override public String toString() { return "Username[" + value + "]"; }
}

public final class EmailAddress {
    private final String value;
    private EmailAddress(String value) { this.value = value; }
    public String value() { return value; }

    public static Result<EmailAddress, String> parse(String raw) {
        if (raw == null || raw.isBlank())
            return new Failure<>("email is empty");
        if (!raw.contains("@"))
            return new Failure<>("email has no '@'");
        if (raw.length() > 254)
            return new Failure<>("email is over 254 characters");
        return new Success<>(new EmailAddress(raw));
    }

    // equals, hashCode and toString as in Username
}

public record CustomerProfile(Username username, EmailAddress email) {}
```

</td>
</tr>
</table>

`new Username("")` no longer compiles. The only way in is `Username.Parse(...)`, which returns a `Result`, so the caller has to handle the failure before it gets a `Username`.

The payoff is where the values are used:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public static string FormatContactLine(CustomerProfile profile) =>
    $"{profile.Username.Value} <{profile.Email.Value}>";
```

</td>
<td>

```java
public static String formatContactLine(CustomerProfile profile) {
    return profile.username().value()
        + " <" + profile.email().value() + ">";
}
```

</td>
</tr>
</table>

No null check, no length check, no `@` check. They ran once, where the raw strings entered the program. `FormatContactLine` is total ([Axiom 8](axiom-08-honest-total-signatures.md)) because of its parameter type, and so is every function below it that takes these types.

---

## Problem / forces

- **Boilerplate against scattered rules.** A value object is a small file: a private constructor, a field, a factory and, in Java, `equals` and `hashCode`. Libraries such as CSharpFunctionalExtensions ship a base class that removes some of it [7]. A bare `string` costs nothing to write, and in a program with no rules to enforce it is the right choice. The trade reverses as soon as a rule exists. Once two functions disagree about what makes a username valid, or one caller forgets to check, the costs pile up: "how did an empty username reach the database?", defensive checks in every layer, and copies of the rule that drift apart. The value object pays that cost once, where the value is built.
- **The boundary speaks primitives.** Input arrives as primitives (JSON, form fields, query strings, database rows), and output leaves the same way. Value objects don't remove primitives; they push them to the edge. `Parse` turns a primitive into a value object on the way in, and `.Value` turns it back on the way out. The pure core works with value objects; the impure shell ([Axiom 14](axiom-14-impureim.md)) speaks both.

---

## Why

**1. The type is the proof.**
Once an `EmailAddress` exists, no other code needs to check that it is well formed. The rule and the type are one thing. This is [*parse, don't validate*](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) [2] at its smallest scale: a function that *validates* a string hands back a `bool` and the same string, and asks the caller to remember (the [boolean blindness of Axiom 8](axiom-08-honest-total-signatures.md#definitions)). A function that *parses* a string hands back the parsed type, so there is nothing to remember.

**2. The rule lives in one place.**
The same rule written at three call sites becomes three slightly different rules over time. Written in `Username.Parse`, it is one rule, and the type is the agreement. When it changes ("usernames can now be 50 characters"), you edit one file and its tests.

**3. Signatures say more.**
A parameter of type `Username` says the function expects a *valid* username, not any string. The reader learns the precondition without reading the body. And `Refund(Username, OrderId)` can't be called with its arguments swapped, because the two types differ: the compiler now does what code review used to do.

**4. Total functions become easy to write.**
[Axiom 8](axiom-08-honest-total-signatures.md#why) (point 3) reached totality by narrowing the input type. Value objects are how you narrow it. Once a precondition is a type, the body has nothing left to check, and every function written against value objects is shorter and about its actual job. It is also the job of encapsulation that [Axiom 1](axiom-01-explicit-over-implicit.md#encapsulation-read-precisely) keeps: the invariant is protected where the value is built, not by hiding its fields.

**Design by Contract, answered with types.** [Design by Contract](https://en.wikipedia.org/wiki/Design_by_contract) asks three things of a method: what must hold before it runs (the precondition), what it guarantees after (the postcondition), and what always stays true (the invariant) [3]. A value object answers two of them with types. Its factory is the invariant: a malformed `EmailAddress` can't exist. Taking one as a parameter discharges the precondition. The postcondition is the honest return type of [Axiom 8](axiom-08-honest-total-signatures.md). The difference from Eiffel is *when* the contract is checked: Eiffel's assertions run at runtime and can be turned off in production builds, while a type is checked by the compiler and can't be. Some contracts resist types, such as "the returned list is sorted" or a rule that spans several values. There, a runtime assertion or a property-based test still earns its place. Put into a type every contract a type can carry.

**Postel's law, reconciled.** The [robustness principle](https://en.wikipedia.org/wiki/Robustness_principle) says "be conservative in what you do, be liberal in what you accept from others" [4]. That sounds like the opposite of a strict factory, but the two apply to different things. Postel is about the *form* of the input; the factory is about its *meaning*. A `Parse` may accept several forms (trim whitespace, accept two date formats, ignore case), as long as it produces exactly one canonical value or a `Failure`. That is the part plain leniency was missing. The IETF has since reconsidered the principle [5]: accepting malformed input without normalizing it lets every consumer decide what it meant, and the format drifts toward whatever the most popular implementation accepts. Parsing at the boundary keeps the forgiving front door and stops the drift.

---

## Identity and typed IDs

Some things are not values. Two customers with the same name and email are still two customers (see *When NOT to*). Such things need identity, and the smallest building block for it comes from the same machinery.

- **A typed ID is a value object without the rule.** An `OrderId` wraps a `Guid`. Any `Guid` is a valid `OrderId`, so the factory doesn't need a `Result`. Its job is not checking but *telling types apart*, like Wlaschin's single-case union types [6]: `Refund(CustomerId, OrderId)` can't take its arguments swapped (see *Why*, point 3), where two bare `Guid`s could.
- **Things with identity are equal by key.** A value object is equal by all its data. A thing with identity is equal by one key field. Two snapshots of the same order, before and after shipping, differ in almost every field and are still the same order, because their `OrderId` matches. A value object needs no ID because its data *is* its identity.
- **The key has to live in the data.** [Axiom 10](axiom-10-connascence.md#connascence-of-identity-coi) called Connascence of Identity (two holders depending on *the same instance*) the strongest kind, and immutable values dissolve it: there is no shared mutable object to point at. The price is that "which thing is this?" can no longer be answered by the reference. Identity has to move into the data, as an explicit key field. That is what the typed ID is for.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
public readonly record struct OrderId(Guid Value)
{
    public static OrderId Create() => new(Guid.NewGuid());
}

// Equal by Id (the key), not by the rest of the data.
public sealed record Order(OrderId Id, Money Total, OrderStatus Status)
{
    public bool Equals(Order? other) => other is not null && Id == other.Id;
    public override int GetHashCode() => Id.GetHashCode();
}
```

</td>
<td>

```java
public record OrderId(UUID value) {
    public static OrderId create() { return new OrderId(UUID.randomUUID()); }
}

// Equal by id (the key), not by the rest of the data.
public record Order(OrderId id, Money total, OrderStatus status) {
    @Override public boolean equals(Object o) {
        return o instanceof Order other && id.equals(other.id);
    }
    @Override public int hashCode() { return id.hashCode(); }
}
```

</td>
</tr>
</table>

Two `Order` values with the same `Id` are the same order, however their `Total` or `Status` has changed. Two with different `Id`s are different orders, however alike their data.

---

## Values that point at something external

A folder path, a URL or a table name is a value that says *where to look*. It is tempting to let `Parse` look:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// ❌ The folder can be gone by the time it is read.
public static Result<InvoiceFolder, string> Parse(string raw)
{
    if (!Directory.Exists(raw))
        return new Failure<InvoiceFolder, string>(
            "folder not found");
    return new Success<InvoiceFolder, string>(
        new InvoiceFolder(raw));
}
```

</td>
<td>

```java
// ❌ The folder can be gone by the time it is read.
public static Result<InvoiceFolder, String> parse(String raw) {
    if (!Files.exists(Path.of(raw)))
        return new Failure<>("folder not found");
    return new Success<>(new InvoiceFolder(raw));
}
```

</td>
</tr>
</table>

Every other `Parse` in this axiom proves something that stays true. This one can't. Between the check and the use, anything can delete the folder. The bug has a name, [time-of-check to time-of-use](https://en.wikipedia.org/wiki/Time-of-check_to_time-of-use) [9], and Java's documentation is blunt about it: the result of `Files.exists` "is immediately outdated" [10]. So the type promises something nobody can keep, and the code that reads the folder has to handle "not found" anyway.

**A value object checks only its own value.** Whether the thing it points at exists, or answers, is found out by the code that uses it, and comes back as that code's expected failure:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// ✅ Only the text is checked.
public static Result<InvoiceFolder, string> Parse(string raw)
{
    if (string.IsNullOrWhiteSpace(raw))
        return new Failure<InvoiceFolder, string>(
            "invoice folder is empty");
    return new Success<InvoiceFolder, string>(
        new InvoiceFolder(raw));
}

// ✅ The read finds out whether the folder is there.
public static Result<IReadOnlyList<string>, FolderNotFound>
    ListInvoices(InvoiceFolder folder)
{
    try
    {
        var files = Directory.GetFiles(folder.Value);
        return new Success<IReadOnlyList<string>, FolderNotFound>(
            files);
    }
    catch (DirectoryNotFoundException)
    {
        return new Failure<IReadOnlyList<string>, FolderNotFound>(
            new FolderNotFound(folder));
    }
}
```

</td>
<td>

```java
// ✅ Only the text is checked.
public static Result<InvoiceFolder, String> parse(String raw) {
    if (raw == null || raw.isBlank())
        return new Failure<>("invoice folder is empty");
    return new Success<>(new InvoiceFolder(raw));
}

// ✅ The read finds out whether the folder is there.
public static Result<List<Path>, FolderNotFound> listInvoices(
        InvoiceFolder folder) throws IOException {
    try (var files = Files.list(Path.of(folder.value()))) {
        return new Success<>(files.toList());
    } catch (NoSuchFileException e) {
        return new Failure<>(new FolderNotFound(folder));
    }
}
```

</td>
</tr>
</table>

An `Exists` check right before the read doesn't help either. On [the ladder](axiom-18-result.md#the-ladder-eliminate-then-return-then-fail-fast) it looks like rung 1, but it eliminates nothing: the read can still fail. The failure belongs on rung 2, returned by the read. A check up front is only good for telling a person early, such as a form that says "this folder doesn't exist". No code may rely on it.

### What was read can be parsed

A fact from outside *can* be checked once and trusted afterwards, when the value is **what was read**, not where to read it. The shell performs the effect and passes the result to `Parse`, which stays pure ([Axiom 14](axiom-14-impureim.md)):

| Where to look | What was read |
|---|---|
| The path of a settings file | The text of the file |
| A connection string | The version the server reported when connecting |
| "This machine" | The number of processors it reported at startup |
| The path of a download | The checksum of the bytes that arrived |

The right column never becomes false, because it records what was seen at one moment. It says nothing about later. The server can be upgraded, and in Java even the number of processors "may change during a particular invocation of the virtual machine" [11]. So when the moment matters, put it in the name: `ServerVersionAtConnect`, not `ServerVersion`.

Three cases look like exceptions and aren't:

- **A path that must stay inside a folder.** Comparing two absolute, normalized paths is a check on text, so `Parse` can do it. Whether a [symbolic link](https://en.wikipedia.org/wiki/Symbolic_link) on that path leads out of the folder is a fact about the disk. If security depends on it, it has to be enforced where the file is opened.
- **Something that never changes,** such as a commit named by its hash. Its content is fixed, but it can still be missing or out of reach when you ask for it.
- **"A username that isn't taken".** That rule isn't about the username. It is about all the others, and they change. The insert finds out, through a unique constraint, and returns `UsernameTaken`.

---

## Trade-offs

- **The Java `final class` is more code.** Hand-written `equals` and `hashCode` for every value object (see *Definitions*). The cheaper alternative, a record whose public constructor only review keeps callers away from, gives up the guarantee this axiom is about.
- **Share the check, never the type.** When two value objects follow the same rule, both `Parse` methods can call one pure function, or inherit it from an abstract base ([Axiom 9](axiom-09-cohesion.md#what-dry-is-for)). Never use that base as a parameter type: a `NonEmptyText` parameter accepts either one, and the swap the two types prevented compiles again.
- **Code that works with any member takes a type of its own.** Some code really does treat every member of such a family alike: stopping a container works the same whatever runs in it. Give that code a type of its own, one nothing can inherit from, and let each member convert to it explicitly:

  <table>
  <tr><th>C#</th><th>Java</th></tr>
  <tr>
  <td>

  ```csharp
  public sealed record ContainerName : NonEmptyText
  {
      private ContainerName(string value) : base(value) { }
      internal static ContainerName Of(NonEmptyText name) =>
          new(name.Value);
  }

  public sealed record PostgresContainerName : NonEmptyText
  {
      // private constructor and Parse, as above
      public ContainerName ToContainerName() =>
          ContainerName.Of(this);
  }

  public sealed record RabbitMqContainerName : NonEmptyText
  {
      // private constructor and Parse, as above
      public ContainerName ToContainerName() =>
          ContainerName.Of(this);
  }

  // Can't be swapped
  void Configure(
      PostgresContainerName postgres,
      RabbitMqContainerName rabbitMq)

  // Any container
  Task StopAsync(ContainerName container)
  ```

  </td>
  <td>

  ```java
  public final class ContainerName extends NonEmptyText {
      private ContainerName(String value) { super(value); }
      static ContainerName of(NonEmptyText name) {
          return new ContainerName(name.value());
      }
  }

  public final class PostgresContainerName extends NonEmptyText {
      // private constructor and parse, as above
      public ContainerName toContainerName() {
          return ContainerName.of(this);
      }
  }

  public final class RabbitMqContainerName extends NonEmptyText {
      // private constructor and parse, as above
      public ContainerName toContainerName() {
          return ContainerName.of(this);
      }
  }

  // Can't be swapped
  void configure(
      PostgresContainerName postgres,
      RabbitMqContainerName rabbitMq)

  // Any container
  void stop(ContainerName container)
  ```

  </td>
  </tr>
  </table>

  Convert where the specific code calls the general code, not earlier: the swap is prevented for as long as the names keep their own types. `Of` is the only function that takes the base, because its result no longer says which member it was. A generic parameter (`where T : NonEmptyText`, or `<T extends NonEmptyText>` in Java) is the base type again, with more to read. And when the code *does* treat the members differently, one general type loses what it needs to know; a later axiom has the shape for that.
- **Mapping at the persistence boundary.** ORMs and serializers expect public constructors or settable properties. Map at the boundary instead (see *Problem / forces*): read the primitive, call `Parse`, and treat a `Failure` as an error, because it means the stored data breaks today's rule.
- **Several values, several Results.** Code that parses a request into three value objects has three `Result`s to handle. The combinators of [Axiom 19](axiom-19-result-combinators.md) apply directly: a factory is exactly the kind of step `Bind` chains. A later axiom builds on this to compose many.

---

## When NOT to

- **A primitive with no rule.** A field that can be any string gains nothing from a wrapper whose factory always succeeds. Use the primitive.
- **In the code that talks to the outside world.** The function that reads a JSON body or writes a database row speaks primitives (see *Problem / forces*). The value object lives one layer in; it doesn't belong inside the deserializer.
- **For things with identity.** A `Customer` is not a value object: two customers who share every field are still two customers. Use value objects for their attributes, and a typed ID for the identity (see *Identity and typed IDs*).
- **For a role that only one call gives.** In `Transfer(Account from, Account to, Money amount)`, the two accounts can be swapped, and it is tempting to make two types, `AccountFrom` and `AccountTo`. But sender is not what an account *is*. It is what it does in this one call, and tomorrow the same account receives. As subtypes of `Account` they also break equality: C# records of different types are never equal [8], so account 1 as a sender is no longer equal to account 1 as a receiver, and a check for "same account" never fires. Name the parameters for their role, and in C# name the arguments too: `Transfer(from: payer, to: payee, amount)`.

  **When the role has a rule, it earns a type.** If only an open account with enough money may send, that is worth proving once. Wrap the account instead of inheriting from it: a `FundedAccount` that holds an `Account`, built by a `Parse` that returns a `Result`. The swap no longer compiles, and the check can't be forgotten.
- **Throwaway code.** A one-off script or migration that lives for days doesn't pay back the cost. The benefit grows with reuse and with the number of callers that would otherwise re-check.

---

## References

[1] **Eric Evans**, *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003. The original Value Object: immutable, equal by value, no identity, as opposed to an Entity. The smart constructor returning a `Result` is not from Evans; the immutability and equality are.
<https://www.domainlanguage.com/ddd/>

[2] **Alexis King**, *Parse, Don't Validate*, 2019. Also cited in [Axiom 8](axiom-08-honest-total-signatures.md). A validating function returns a `bool` next to the original value; a parsing function returns a more precise type. This axiom is that essay applied to single values.
<https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/>

[3] **Bertrand Meyer**, *Object-Oriented Software Construction* (2nd ed.), Prentice Hall, 1997. Design by Contract: preconditions, postconditions and invariants, checked by assertions in Eiffel.

[4] **Jon Postel (ed.)**, *Transmission Control Protocol*, RFC 793, 1981, section 2.10: "be conservative in what you do, be liberal in what you accept from others". (RFC 760, 1980, states the same idea in other words.)
<https://www.rfc-editor.org/rfc/rfc793>

[5] **Martin Thomson and David Schinazi**, *Maintaining Robust Protocols*, RFC 9413, June 2023. Notes that the robustness principle "has been interpreted in a variety of ways", some of which "can negatively affect interoperability over time", and recommends active protocol maintenance instead.
<https://www.rfc-editor.org/rfc/rfc9413>

[6] **Scott Wlaschin**, *Designing with types: Single case union types*, fsharpforfunandprofit.com, 2013. Wraps a primitive in a one-case type with a smart constructor: the F# version of this axiom's records, part of a series that applies the idea to a whole domain model.
<https://fsharpforfunandprofit.com/posts/designing-with-types-single-case-dus/>

[7] **Vladimir Khorikov**, *CSharpFunctionalExtensions*. Also cited in [Axiom 18](axiom-18-result.md) and [Axiom 19](axiom-19-result-combinators.md). Its `ValueObject` base class handles equality for hand-written value objects in C#.
<https://github.com/vkhorikov/CSharpFunctionalExtensions>

[8] **Microsoft**, *Records (C# reference)*, "Equality in inheritance hierarchies": "For two record variables to be equal, the run-time type must be equal."
<https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record>

[9] **MITRE**, *CWE-367: Time-of-check Time-of-use (TOCTOU) Race Condition*. The state of a resource "can change between the check and the use in a way that invalidates the results of the check."
<https://cwe.mitre.org/data/definitions/367.html>

[10] **Oracle**, *`java.nio.file.Files.exists`*, Java SE 21 documentation: "If this method indicates the file exists then there is no guarantee that a subsequent access will succeed." The .NET documentation of [`File.Exists`](https://learn.microsoft.com/dotnet/api/system.io.file.exists) warns about the same gap.
<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html>

[11] **Oracle**, *`java.lang.Runtime.availableProcessors`*, Java SE 21 documentation. In .NET, [`Environment.ProcessorCount`](https://learn.microsoft.com/dotnet/api/system.environment.processorcount) is fixed when the runtime starts, so it can be the outdated one.
<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Runtime.html>

---

← Previous: [Axiom 19 — Result combinators](axiom-19-result-combinators.md) · Next: [Axiom 21 — Railway](axiom-21-railway.md) →
