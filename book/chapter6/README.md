# Chapter 6 — Logging: what the code says when nobody is watching

A log line is written long before anyone reads it. The person who finally does is often investigating an incident, in a hurry, with nothing else to go on. If the line is missing a value then, it is too late to add it.

This chapter is about writing the line so that it is complete on that day. It is about the code: who logs, what, and through which function. Which tool collects the lines, how long they are kept and what alerts on them is [out of scope](#scope).

> **Draft.** The position and its why are here. Tracing and metrics are still to do (see *Open questions*).

---

## Nobody checks a log line

Other code has a safety net. The compiler checks it, tests check it, a reviewer reads it, and a user complains when it is wrong. A log line has almost none of that:

- **Few developers look at it.** The feature works, so the line is assumed to work too.
- **Few reviewers run the branch** to see what it logs. They read the call, and the call has to be enough.
- **No user notices** that a value is missing.

So mistakes in log lines are found in production, by someone who needed the value. That makes the original error harder to understand, and sometimes impossible to reproduce.

Studies of real systems show both halves of the problem:

- **Lines get fixed too late.** In four open-source projects, 36% of the log messages had been modified at least once "as after-thoughts" [5].
- **Missing lines cost time.** Of 250 real failures in five systems, 57% had no log message about the failure. They took 2.2 times longer to diagnose than the ones that did [6].

**The answer is not to test log lines. I never do.** A test that asserts on a log line tests an implementation detail, and it repairs a symptom. If a test has to check that the caller passed the user id, the function allowed the caller to forget it. That is the cause, and it is where to fix it: [Axiom 2](../chapter2/axiom-02-hard-to-misuse.md).

---

## One function per event

**Every event gets its own function, and everything the event needs is a typed parameter.** It is the example of [Axiom 2](../chapter2/axiom-02-hard-to-misuse.md#example), repeated here in full because this whole chapter rests on it.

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

Microsoft recommends the same for .NET, because it brings "stronger typing" and keeps texts and levels out of the calling code [18].

What belongs in the signature:

- **What the reader will need,** and nothing else. The name of the function is the test: does this value help to understand *user logged in*?
- **Types, not strings.** Two strings can be swapped, and nobody will see it until the line is read ([Axiom 20](../chapter2/axiom-20-value-objects.md)).
- **No secrets, and no personal data that isn't needed.** A password or a token never goes into a log [1]. As a parameter it stands out in a review; inside an object that is logged whole, it doesn't.
- **Few enough to read.** Ten parameters usually mean two events, or a group of values that is missing a name and a type. The [start line](#start-and-stop) is the exception.

### One function, one caller

A log line answers two questions: what happened, and where in the code. For the second one, I search the code for the text of the line. That finds the log function, and its only caller is the place. With two callers, I have to guess, and with two functions that write the same text, I have to guess again.

**So no two log functions share a text, and a log function is called from one place.** When a publisher and a consumer both find their connection already closed, each text says whose connection it was. Both rules can be checked by reading the source, without running anything.

A second caller tells me one of two things:

- **Something different happened there.** Then it is another event, with its own function. A customer's refund is rejected; a nightly check finds an order that can't be refunded. Both may call the same pure rule, but the lines mean different things.
- **The same work is written twice.** Then the work moves into a [use case](../chapter2/axiom-14-impureim.md#definitions), and one call is left. Whether a web request or a command line started it goes in the [context](#what-goes-in-the-context), not in another function. If only a part of the work is repeated, that part moves into one gather or act step, which both call and which writes the line. A use case still never calls another.

**A helper that many callers share doesn't log.** A `Retry` that writes *attempt 2 failed* has one log call, but the line doesn't say what was being retried. Only the caller knows, so the caller passes in what to do before each retry ([Axiom 12](../chapter2/axiom-12-higher-order-functions.md)):

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
var refunded = await RetryAsync(
    () => payments.RefundAsync(order.Payment, amount),
    onRetry: (attempt, error) =>
        logger.LogRefundRetried(
            order.Id, attempt, error));
```

</td>
<td>

```java
var refunded = retry(
    () -> payments.refund(order.payment(), amount),
    (attempt, error) ->
        RefundLogs.logRefundRetried(
            logger, order.id(), attempt, error));
```

</td>
</tr>
</table>

The last failed attempt is not retried, so it writes no line here. It is the failure that `Retry` returns, and it is logged [where it is handled](#failures).

The advice is not new. Microsoft's early guidelines wanted an event id to identify the one place that logs it [23], and Henrik Warne makes every text "unique and easy to grep for" [30]. A study of over 4,000 log statements that share their text found where copies go wrong: in one pattern, the code was copied and the message still described the old place. It also found copies that the developers considered fine [31].

---

## Which events get a line

**Log when a decision is taken, and when something fails.** The person reading the log is trying to follow the path the code took. Decisions are where it branched, and failures are where it stopped. Developers already tend to log there: a study at Microsoft sorted the places where they log into five kinds, and branches in the logic, returned errors and exceptions are three of them [7].

### Decisions

In this book's code a decision is already a value: the pure core returns it, and the shell carries it out ([Axiom 25](../chapter2/axiom-25-pure-functions-returning-actions.md)). So the rule is easy to follow, and easy to check in a review: **each case gets its line where the shell handles it.**

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
var decision = DecideRefund(order, now);

decision.Handle(
    approved: a =>
    {
        logger.LogRefundApproved(order.Id, a.Amount);
        payments.Refund(order.Payment, a.Amount);
    },
    rejected: r => logger.LogRefundRejected(order.Id, r.Reason));
```

</td>
<td>

```java
var decision = decideRefund(order, now);

switch (decision) {
    case Approved a -> {
        RefundLogs.logRefundApproved(logger, order.id(), a.amount());
        payments.refund(order.payment(), a.amount());
    }
    case Rejected r ->
        RefundLogs.logRefundRejected(logger, order.id(), r.reason());
}
```

</td>
</tr>
</table>

- **The core never logs.** Logging is an effect ([Axiom 5](../chapter2/axiom-05-side-effects.md#when-not-to)). When the line needs a reason that only the core knows, the core returns it, as `Rejected` does here.
- **The line comes before the action.** If the refund then throws, the log already says what the code was trying to do.
- **Not every `if` is a decision.** It is one when it changes what the program *does*. An `if` that only changes how a value is calculated is not.

### Failures

[Axiom 18](../chapter2/axiom-18-result.md#the-ladder-eliminate-then-return-then-fail-fast) splits failures in two, and each kind has its own place:

- **A failure that is returned** (`Result`) gets its line where the shell handles it. **A failure you return, you don't log.** That holds for every function it passes through, including the wrapper that caught an exception and turned it into a `Result`. Otherwise one failure gets a line at every level.
- **A failure that is thrown** gets one line, at the top, where it is caught for good. Logging it and throwing it again gives one error several lines, and the reader has to work out that they are the same.

**A returned failure carries a message, not a stack trace.** The message names the step that failed and what went wrong outside: *couldn't count the orders*, then the database's error code and text. A stack trace says where in the code it happened, and you need that for a bug. A bug isn't turned into a `Result`; it is thrown, and keeps its stack trace.

A thrown exception gets a parameter of its own and stays out of the text [19]. The library then writes its type, message and stack trace as fields:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
[LoggerMessage(Level = LogLevel.Error,
    Message = "Refund of {OrderId} failed")]
public static partial void LogRefundFailed(
    this ILogger logger,
    Exception exception,
    OrderId orderId);
```

</td>
<td>

```java
public static void logRefundFailed(
        Logger logger,
        Exception exception,
        OrderId orderId) {
    logger.atError()
        .setCause(exception)
        .addKeyValue("orderId", orderId.value())
        .log("Refund failed");
}
```

</td>
</tr>
</table>

### Start and stop

Two events are neither a decision nor a failure, and still get a line:

- **The program started:** which version, in which environment, with which settings that change what it does. Never the secrets among them. Many investigations begin with "what was running?". This line may have many parameters, because it is one event with many values. Each setting stays a parameter of its own, so a secret among them stands out.
- **The program stopped on purpose.** Without this line, a log that just ends could be a crash or a deployment.

Both lines go to the log that will be read later. A line written before that log is configured may only reach the console. If one process runs several pieces of work, each with its own settings, each gets its own start and stop line.

**A cancellation is the one exception that is logged and thrown again.** It is a stop, not a failure. The code that knows which piece of work was cancelled writes the line and lets the exception continue. Whoever catches it above doesn't log it, so there is still only one line:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
try
{
    return await ImportAsync(file, cancellation);
}
catch (OperationCanceledException)
{
    logger.LogImportCancelled(importId);
    throw;
}
```

</td>
<td>

```java
try {
    return importRows(file);
} catch (InterruptedException e) {
    ImportLogs.logImportCancelled(logger, importId);
    throw e;
}
```

</td>
</tr>
</table>

### Levels

The level says what the reader has to do about it. Two questions decide it: did something misbehave, and does the code return a failure because of it?

| Level | When |
|---|---|
| **Debug** | Detail for one investigation. It is off in production, so nothing the reader will need goes here. |
| **Information** | Nothing misbehaved. A decision, including an expected *no*: a rejected refund, a wrong password. |
| **Warning** | Something misbehaved, and the result is still a success: a retry, a fallback. Nobody has to act, but it can explain a strange result later. |
| **Error** | Something misbehaved, and the work, or a part of it, is reported as failed. Someone has to look. |
| **Critical** | The whole program can't go on, and someone has to act now. SLF4J has no such level, so in Java it is an error. |

**The level follows the result.** Take a report that lists the machine it ran on:

- **One reading out of sixty fails and is skipped.** The report is still a success, so it is a warning.
- **The type of the disk can't be read,** and the report says *unknown*. Also a warning: the result is honest about it, and nobody has to act.
- **The memory is read from another source,** which may give another value. A warning, and the report has to say where the value came from. A log line doesn't make up for a result that hides it.
- **Half of the measurements are lost,** and the report is marked as incomplete. That part is reported as failed, so it is an error, even though the rest of the work went on.

If a warning feels too weak, look at the result first: perhaps the code should return a failure, and doesn't.

**A result you don't like is not a problem of the code.** A tool checks a service, and the service doesn't pass. The tool did its job, so the line is Information, and so is a result that is less precise than usual. The user learns about both from the [output](#output-for-the-user-is-not-a-log-line), not from the log level.

An expected *no* is not a warning. The code did its job. If every wrong password is a warning, nobody looks at warnings anymore.

---

## A line is an event with fields

A log line is not a sentence. It is **an event with a name and values**, and the sentence is only one way to print it. This is called *structured logging*, and one function per event already gives you most of it: the function is the event, and its parameters are the fields.

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// ❌ One text. Nobody can search by order.
logger.LogInformation(
    $"Refund of {amount} approved for {orderId}");

// ✅ A fixed text, with OrderId and Amount as fields
logger.LogRefundApproved(orderId, amount);
```

</td>
<td>

```java
// ❌ One text. Nobody can search by order.
logger.info("Refund of " + amount
    + " approved for " + orderId);

// ✅ A fixed text, with orderId and amount as fields
RefundLogs.logRefundApproved(logger, orderId, amount);
```

</td>
</tr>
</table>

Written as JSON, the ✅ line comes out roughly like this. The exact shape depends on the library:

```json
{ "level": "Information", "message": "Refund approved", "orderId": "42", "amount": "49.90" }
```

What is left to take care of:

- **The text never changes.** Only the fields do. That is what lets you count every approved refund, or find the ones of a single order, without a regular expression. In C#, an analyzer warns when the text isn't constant [8].
- **One name per field, everywhere.** It is always `orderId`, never `order_id` in one line and `id` in the next. It is the name the business uses ([Axiom 0](../chapter2/axiom-00-ubiquitous-language.md)). The examples in this chapter follow each language's habit, `OrderId` in C# and `orderId` in Java. If services in both languages write to the same place, choose one spelling, or a search can miss half the lines.
- **A number's field says its unit:** `DurationSeconds`, not `Duration`. A bare `90` could be anything, and a duration type prints in a format of its own: `00:01:30` in .NET, `PT1M30S` in Java. In Java the log function takes the `Duration` and converts it inside. A `[LoggerMessage]` method has no body to do that in, so in C# the caller passes the number, and the parameter's name says the unit.
- **The format follows the reader.** When a system searches the lines by field, write JSON. When a person reads them in an editor, as with a tool that runs on their own machine, text is easier to read.
- **The output has to keep the fields.** JSON keeps them all. A text layout shows only what its template names, so a value in the context that the template leaves out is lost without a warning.
- **The output has to escape the values.** In a plain-text log, a user name with a line break in it can fake a whole line. This is [log injection](https://owasp.org/www-community/attacks/Log_Injection), and it is why OWASP advises against unstructured text formats [1]. A JSON writer escapes the line break. With a text layout, that is your job: clean text from outside where it comes in.

---

## One line that sums up the request

Some teams also write one line at the end of every request, with everything important in it: what was asked, what was decided, how long it took. Stripe calls it a *canonical log line* [9], Amazon a *request log* [10], and others a *wide event* [11]. One line answers questions that would otherwise need several lines joined together, such as *which customers have the slowest refunds?*

The usual way to build it is a shared object per request. Any code can add a field to it, and a middleware writes it out at the end. In C#, Serilog's request logging works like this [12]. For the fields of the business, that is the shared context of [the first example](#one-function-per-event) again: nothing says which fields the line should have.

The entry point doesn't need it. It already holds the values, so the summary is one more event with its own function:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
var startedAt = Stopwatch.GetTimestamp();

var decision = DecideRefund(order, now);
CarryOut(order, decision);

logger.LogRefundRequestHandled(
    order.Id, decision,
    Stopwatch.GetElapsedTime(startedAt).TotalSeconds);
```

</td>
<td>

```java
var startedAt = System.nanoTime();

var decision = decideRefund(order, now);
carryOut(order, decision);

RefundLogs.logRefundRequestHandled(
    logger, order.id(), decision,
    Duration.ofNanos(System.nanoTime() - startedAt));
```

</td>
</tr>
</table>

- **It adds to the decision lines, it doesn't replace them.** It is written last, so if the work throws or the process dies, this line never appears. The decision lines do. Stripe writes it "in addition to their normal log traces" [9]. Others go further, and replace all the other lines with it [11].
- **Technical counters are different.** The number of database queries isn't known to the entry point, so something has to collect it along the way.

I don't have a settled position on it yet (see *Open questions*).

---

## What goes in the context

Logging libraries can attach values to every line that follows: a scope in .NET, the MDC in Java. **Only what every line of a unit of work carries goes there,** such as the correlation ID that arrives with a request. No function decides on it, so it is plumbing, not an input ([Axiom 1](../chapter2/axiom-01-explicit-over-implicit.md#when-not-to)). It is set once, where the unit of work starts, in a form that also removes it. For a web request, that is the entry point's plumbing:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
app.Use(async (context, next) =>
{
    var correlationId = ReadCorrelationId(context.Request);

    using (logger.BeginScope(
        "CorrelationId: {CorrelationId}", correlationId))
    {
        await next(context);
    }
});
```

</td>
<td>

```java
public final class CorrelationIdFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain chain) throws ServletException, IOException {
        var correlationId = readCorrelationId(request);

        try (var _ = MDC.putCloseable("correlationId", correlationId)) {
            chain.doFilter(request, response);
        }
    }
}
```

</td>
</tr>
</table>

Without a middleware, as in a command-line tool, the code that starts the work sets it: it creates the id of the run and puts it in the context. A part of the work can do the same for its own lines, such as the phase a long run is in.

Everything else is a parameter. A duration belongs to the one line that reports it, so it is a parameter of that line's function.

The reason to keep the context this small is that nobody can see it at the call. In Java it is also kept per thread: Logback's own manual warns that "a server that recycles threads might lead to false information contained in the MDC" [2], and a child thread may not get it at all ([Chapter 5](../chapter5/02-deterministic-concurrency.md#what-can-race)).

---

## Sync by default, async on a hot path

When `LogRefundApproved` returns, where is the line? That depends on how the library is configured to write, and it decides what is left after a crash:

| How the line is written | What it survives |
|---|---|
| **Async:** it goes into a queue in memory, and another thread writes it. | Nothing, until the other thread has written it. |
| **Sync:** it is handed to the operating system before the function returns. | A crash of the program, but not of the machine. |
| **Sync, and forced to disk.** | Both, but it is much slower. |

Sync is often described as "the line is on the disk". It isn't, unless the library also forces it there: a successful write "does not make any guarantee that data has been committed to disk" [13].

**Sync is the default, to the console or a local file.** The lines you need most are the last ones before a crash, and those are the ones a queue loses. It is also the simplest: Log4j's manual recommends it whenever measurements show no significant difference, "since it is the simplest" [14].

**Never write a line straight to something slow,** such as a database or a service across the network. A sync call would make the program wait for it on every line. Microsoft's advice is "don't write to it directly" [20]. Write to the console or a local file, and let another process send the lines on. That is also the Twelve-Factor rule: write "unbuffered, to `stdout`" [21].

**Async is for a hot path,** where a measurement shows that writing the line is what slows it down. Then:

- **Expect help with bursts, not with volume.** If the program always logs faster than the lines can be written, the queue fills up and the wait is back.
- **Decide what happens when the queue is full.** Either the code waits, or lines are dropped. Don't leave it to the default, because each library has its own: Serilog's async sink drops lines [15]. Logback's async appender starts dropping `INFO` and below when the queue is 80% full [16], and those are your decisions.
- **Flush the queue on shutdown,** or a normal stop loses lines too.
- **Check what you already have.** In .NET, the built-in console logger is async: it has a queue and a thread of its own, and waits when the queue is full [17].

**The code doesn't change.** Async is a setting of the library. The log function keeps its signature, returns nothing to wait for, and no caller knows the difference.

**Logging never breaks the work.** If a line can't be written, because the disk is full for example, the program goes on without it. Don't assume the library sees to that. I made the output fail in two moments:

| | Writing a line | Closing the log |
|---|---|---|
| **.NET's own logger,** with a provider that throws | **The caller gets the exception.** | The error is kept inside. |
| **Serilog,** writing to a file on a full disk | The line is dropped. | **The caller gets the exception.** |
| **Logback,** writing to a file on a full disk | The line is dropped. | The error is kept inside. |

- **Writing is the library's job,** so check that yours does it.
- **Closing is yours.** It happens in one place, at the end of the program. Catch its error there, or a program that did all its work ends as a failure.
- **Say once that the log is incomplete,** and not through the log that failed: one line to standard error is enough. Otherwise nobody finds out until they need it. In a command-line tool that line is [output for the user](#output-for-the-user-is-not-a-log-line), so it is tested. The libraries know: Serilog reports it to its `SelfLog`, Logback to its list of status messages.

An [audit trail](#an-audit-trail-is-not-a-log-line) is never async. The work may only go on once the record is kept.

---

## Where log functions live

**Next to the code that uses them.** `RefundLogs` sits in the folder of the refund slice. The events of a technology sit with that technology: *connection lost* belongs in `RabbitMq/`.

**The closest place is the class that logs,** as a private method. It adds no type and no file, and the compiler guarantees that nobody outside the class calls it. In C# that is a `private partial void LogRefundApproved(…)` with `[LoggerMessage]`, in Java a `private static` method.

**If you feel that a class has too many log functions, you can move them to a class of their own,** with the same name and the suffix `Logs`: the log functions of `Refund` go to `RefundLogs`, in a file next to it. I don't give a number, because none has a reason behind it. The rules stay the same: each function still has one caller, and only `Refund` uses `RefundLogs`. The examples in this chapter use this form, because it shows where each call goes.

A single `Logs` class for the whole component looks tidy, but every slice would have to change it, which is what a [vertical slice](../chapter7/02-vertical-slices.md) avoids. And a reader who wants to know what a refund logs would have to leave the refund to find out ([Axiom 1](../chapter2/axiom-01-explicit-over-implicit.md#why)).

How to name them is in [Chapter 3](../chapter3/01-naming.md#functions-every-one-gets-a-verb): `Log`, then the event.

---

## An audit trail is not a log line

A log line helps us understand the program. It can be filtered by level, sampled, or deleted after a week, and no promise is broken. An **audit trail** is a record someone is required to keep, often by a regulation: who approved this refund, and when.

**So it gets its own API and its own storage:** a table, a file, a separate system. Never the logger with a special level or a marker. In a regulated environment, anyone reading the code must be able to tell at a glance which of the two a line is:

<table>
<tr><th>C#</th><th>Java</th></tr>
<tr>
<td>

```csharp
// For the auditor: can fail, and then nothing is refunded
var recorded = auditTrail.RecordRefundApproved(
    order.Id, approved.Amount, approvedBy);

recorded.Handle(
    success: _ => payments.Refund(
                      order.Payment, approved.Amount),
    // For us
    failure: error => logger.LogRefundNotRecorded(
                          order.Id, error));
```

</td>
<td>

```java
// For the auditor: can fail, and then nothing is refunded
var recorded = auditTrail.recordRefundApproved(
    order.id(), approved.amount(), approvedBy);

recorded.handle(
    done  -> payments.refund(
                 order.payment(), approved.amount()),
    // For us
    error -> RefundLogs.logRefundNotRecorded(
                 logger, order.id(), error));
```

</td>
</tr>
</table>

| | Log line | Audit trail |
|---|---|---|
| **For** | Whoever runs the program | An auditor, a regulator, a customer |
| **Function** | `LogRefundApproved(…)` | `RecordRefundApproved(…)` |
| **If it can't be written** | The work goes on | The work doesn't happen, and the caller is told |
| **Can be filtered or dropped** | Yes | No |
| **Tested** | Never | Like any feature |

OWASP recommends the same separation: audit trails and security logs are "usually collected for different purposes", which "often means they should be kept separate" [1].

This is also the answer to "but this log line really matters, so I have to test it". If someone relies on it, it is not a log line. It is a feature, and it deserves its own API.

---

## Output for the user is not a log line

A command-line tool also prints lines: its progress, a table of results, *3 files were skipped*. The person who runs the tool reads them now. The log is for whoever investigates later.

**So this output gets its own API too,** such as `screen.ShowSkippedFiles(3)`, and never goes through the logger. A log level must not be able to hide a result. It is a feature, so it is tested like any other: *never test log lines* doesn't mean that nobody checks what the user sees.

One event can need both. *3 files were skipped* is for the user; which files, and why, is for the log. Keep the log out of the way: a file, or standard error, so that standard output holds only the results. If the tool shows a progress line that redraws itself, use the file: a terminal shows both streams, and log lines on standard error would break it.

---

## Trade-offs

- **More functions.** One per event, instead of one for everything. They are trivial, and next to each other they list everything a slice can report.
- **The signature protects the call, not the body.** The function can still forget to write a parameter. That is one place to review, and in C# the generator warns about it.
- **A log can't be trusted as a complete record.** Nothing here proves that a line was written. Where that proof matters, use an audit trail.
- **A line per decision is not a line per step.** Between two decisions the log is silent. The input and the decision are enough to follow a pure core, because the same input always gives the same decision ([Axiom 7](../chapter2/axiom-07-pure-functions.md)).
- **Sync logging makes the caller wait.** For most code that is too short to notice. If the disk or whatever reads the output is slow, the program is slow with it.

## Where others disagree

Most guidance agrees with this chapter. These are the points where it doesn't, and why I still choose what I do:

| | What others say | What I do, and why |
|---|---|---|
| **Waiting for the line** | Azure's guidance: logging should be "fire-and-forget so it doesn't block business operations", except for auditing [22]. | **Sync,** to the console or a local file. The wait is short there, and a queue loses the last lines before a crash. For a slow destination we agree: the code never waits for it. |
| **A wrong password** | An older Microsoft guideline gives "invalid authentication" as an example of a warning [23]. | **Information.** The code did its job. Microsoft's newer playbook says the same about an expected 403 [24]. Many wrong passwords in a row *are* a problem, but it takes a count to see it, not a level. |
| **The level in production** | Microsoft's playbook suggests warning and above, to save cost [24]. | **Information and above.** Decisions are Information, so a higher level hides the path the code took. Nicholas Blumhardt, who created Serilog, also keeps it on [25]. If the volume costs too much, write fewer lines. |
| **Testing log lines** | *Growing Object-Oriented Software* treats messages for the support team as a feature, and Steve Dunn tests them through an interface with one method per event [26]. Pete Hodgson does the same with a *domain probe* [27]. .NET even ships a `FakeLogger` for it. | **Never.** A feature needs someone who can say what it should do. Support can't, because they don't see the code. The developers can't either, because they don't know yet what will fail. A log line is a best guess, often corrected later [5], and a test would only freeze the guess. What support can specify is what they act on, such as an error code or a status page. That is a feature, and it isn't a log. |

## When NOT to

- **A decision taken a million times.** A batch that decides per row gets one line with the totals, plus one for each row that failed.
- **While you are debugging.** Printing a line to understand what the code does is the oldest debugging technique there is, and a quick `logger.LogDebug("here")` is fine on your machine. It doesn't get merged. If it showed you a decision or a failure that had no line, that event gets its own log function, and stays.
- **A small script** you run yourself and watch. You are the safety net.

---

## Scope

Logging as code: who logs, what, and through which function. How a line is written is included only where it decides whether the line exists after a crash. Collecting, storing, searching and alerting are operations, and out of scope for this book. Which logging library to use is a dated choice that belongs in an ADR.

## Open questions

- **Tracing and metrics.** Do they follow the same rules, or does the framework measure most of it already? OpenTelemetry now treats an event as a log line with a name [28], which fits this chapter.
- **The line that sums up the request.** Does every entry point get one? Is it a log line, or is it what a trace already records? OpenTelemetry says that an operation with a duration is a *span*, a step in a trace, not an event [29].
- **Trace-based testing.** A test runs an operation, then checks its result and the trace it left behind [32]. That could be a better way to prepare software for production than guessing at log lines: frameworks record many of the steps by themselves, and a trace shows what a response doesn't, such as a message that was never sent. My doubt is that a test which checks every step tests how the code works, and breaks with each refactoring ([Chapter 4](../chapter4/01-what-to-test.md#the-test-that-copies-the-method)). I haven't tried it yet.

---

## References

[1] **OWASP**, *Logging Cheat Sheet*. What to log, what to keep out of a log (*Data to exclude*), and why audit trails and security logs are often kept apart.
<https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html>

[2] **Logback**, *Manual, chapter 8: Mapped Diagnostic Context*. How per-thread context works, and why every `put` needs its `remove`.
<https://logback.qos.ch/manual/mdc.html>

[3] **SLF4J**, *User manual*, "Fluent Logging API". `addKeyValue`, used in the Java examples.
<https://www.slf4j.org/manual.html#fluent>

[4] **Microsoft**, *Compile-time logging source generation*. `[LoggerMessage]`, used in the C# examples; it also avoids boxing and parses the message once.
<https://learn.microsoft.com/dotnet/core/extensions/logging/source-generation>

[5] **D. Yuan, S. Park, Y. Zhou**, *Characterizing Logging Practices in Open-Source Software*, ICSE 2012. How often log messages are changed after the fact, and why.
<https://cs.uwaterloo.ca/~m2nagapp/courses/CS846/1171/papers/yuan_icse12.pdf>

[6] **D. Yuan et al.**, *Be Conservative: Enhancing Failure Diagnosis with Proactive Logging*, OSDI 2012. 250 real failures, and what a missing message costs.
<https://www.eecg.utoronto.ca/~yuan/papers/osdi12-errlog.pdf>

[7] **Q. Fu et al.**, *Where Do Developers Log? An Empirical Study on Logging Practices in Industry*, ICSE 2014. The other two kinds are assertion checks and observing points.
<https://www.microsoft.com/en-us/research/publication/developers-log-empirical-study-logging-practices-industry-2/>

[8] **Microsoft**, *CA2254: Template should be a static expression*.
<https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2254>

[9] **B. Leach**, *Fast and flexible observability with canonical log lines*, Stripe, 2019. Where the name comes from.
<https://stripe.com/blog/canonical-log-lines>

[10] **Amazon**, *Instrumenting distributed systems for operational visibility*. "Emit one request log entry for every unit of work."
<https://aws.amazon.com/builders-library/instrumenting-distributed-systems-for-operational-visibility/>

[11] **C. Majors**, *Logs vs Structured Events*, 2019. The strong version: "one event per request per service" instead of log lines. For the name *wide event* and a practical guide, see J. Morrell, [*A Practitioner's Guide to Wide Events*](https://jeremymorrell.dev/blog/a-practitioners-guide-to-wide-events/).
<https://charity.wtf/2019/02/05/logs-vs-structured-events/>

[12] **Serilog**, *Serilog.AspNetCore*, "Request logging". One event per request, to which other code can add fields. For Java I found nothing as established; a filter does the same.
<https://github.com/serilog/serilog-aspnetcore>

[13] **Linux manual**, *write(2)*, "Notes".
<https://man7.org/linux/man-pages/man2/write.2.html>

[14] **Log4j**, *Asynchronous loggers*. The benefits and drawbacks of async; it also recommends writing audit messages synchronously.
<https://logging.apache.org/log4j/2.x/manual/async.html>

[15] **Serilog**, *Serilog.Sinks.Async*. What happens when the buffer is full, and `blockWhenFull`.
<https://github.com/serilog/serilog-sinks-async>

[16] **Logback**, *Manual, chapter 4: Appenders*, "AsyncAppender".
<https://logback.qos.ch/manual/appenders.html>

[17] **Microsoft**, *ConsoleLoggerQueueFullMode*. Wait or drop, for the .NET console logger.
<https://learn.microsoft.com/dotnet/api/microsoft.extensions.logging.console.consoleloggerqueuefullmode>

[18] **Microsoft**, *Logging guidance for .NET library authors*, "Prefer source-generated logging".
<https://learn.microsoft.com/dotnet/core/extensions/logging/library-guidance>

[19] **OpenTelemetry**, *.NET logs: best practices*. "Avoid adding exception details into the message template."
<https://opentelemetry.io/docs/languages/dotnet/logs/best-practices/>

[20] **Microsoft**, *Logging in .NET*, "No asynchronous logger methods".
<https://learn.microsoft.com/dotnet/core/extensions/logging/overview>

[21] **Adam Wiggins**, *The Twelve-Factor App*, "Logs".
<https://12factor.net/logs>

[22] **Microsoft**, *Azure Well-Architected Framework*, on observability.
<https://learn.microsoft.com/azure/well-architected/operational-excellence/observability>

[23] **Microsoft**, *ASP.NET Logging: Guidelines*.
<https://github.com/aspnet/Logging/wiki/Guidelines>

[24] **Microsoft**, *Engineering Fundamentals Playbook*, "Logging". It also logs an exception only once, and the state of the service at startup.
<https://microsoft.github.io/code-with-engineering-playbook/observability/pillars/logging/>

[25] **Nicholas Blumhardt**, *Choosing the right log levels in development and production*, Seq blog.
<https://blog.datalust.co/choosing-the-right-log-levels>

[26] **Steve Dunn**, *Testing logging code*, 2021. He takes the idea from Freeman and Pryce's *Growing Object-Oriented Software, Guided by Tests*, which I cite through him.
<https://dunnhq.com/posts/2021/testing-logging/>

[27] **Pete Hodgson**, *Domain-Oriented Observability*, 2019. A domain probe is an object with one method per event, close to this chapter's log functions.
<https://martinfowler.com/articles/domain-oriented-observability.html>

[28] **OpenTelemetry**, *Deprecating Span Events API*, 2026. "events are logs with names".
<https://opentelemetry.io/blog/2026/deprecating-span-events/>

[29] **OpenTelemetry**, *Semantic conventions for events*, "When not to define events".
<https://opentelemetry.io/docs/specs/semconv/general/events/>

[30] **Henrik Warne**, *Good Logging*, 2020, "Grep-able Messages".
<https://henrikwarne.com/2020/07/23/good-logging/>

[31] **Z. Li, T.-H. Chen, J. Yang, W. Shang**, *Studying Duplicate Logging Statements and Their Relationships with Code Clones*, IEEE Transactions on Software Engineering, 2021. The authors reported 91 problematic cases in five open-source systems, and all were fixed.
<https://arxiv.org/abs/2106.00339>

[32] **OpenTelemetry**, *Trace-based Testing the OpenTelemetry Demo*, 2023. The term was made popular by Ted Young's talk *Trace Driven Development*, KubeCon 2018.
<https://opentelemetry.io/blog/2023/testing-otel-demo/>

---

← Previous: [Chapter 5 — Concurrency](../chapter5/README.md) · Next: [Chapter 7 — Plays](../chapter7/README.md) →
