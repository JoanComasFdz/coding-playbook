# Anatomy of a Component

> **Work in progress.** This draft covers two parts of the Play: how the code inside a component is laid out by visibility, and who may call whom. The rest is still to do (see *Still to write*). The layout is the one my [reference implementation](https://github.com/JoanComasFdz/reference-service-techstack-comparison/tree/main/performance-tester-dotnet) uses.

A [component](../chapter2/README.md#components) is a deployable unit or a library. Its callers see its API and nothing else. This Play is about the inside view: where the public code goes, where the private code goes, and how a reader tells them apart without opening every file.

Like every Play, it adds no new principle. It is [Axiom 1](../chapter2/axiom-01-explicit-over-implicit.md#encapsulation-read-precisely)'s "hide only secrets" and the [*Information hiding*](03-information-hiding.md) Play, applied to the folder layout of one component.

## Problem / forces

- **The public surface is scattered.** In a typical project, public and internal types sit side by side in the same folders. To learn what a component offers, a caller (or a reviewer) has to open every file and read its access modifier.
- **A name is not a boundary.** A folder or namespace called `Internal` tells the reader something, but the compiler doesn't check it. ASP.NET Core used `*.Internal` namespaces for types that stayed `public`, called "pubternal" APIs, and made most of them truly `internal` in .NET Core 3.0, because leaving them public "was confusing to customers" [3].
- **The language decides what can be enforced.** C# has an assembly boundary (`internal`). Java's package-private stops at the package, and a subpackage is an unrelated package (see *Java*).
- **Frameworks have their own conventions for registration.** In .NET, a library registers itself through an `Add{Service}` extension method on `IServiceCollection` [4]. The layout has to leave room for it.

## What I do today

- **The root of the component is its public API:** the classes callers use, the data they return, the events they report, and the registration, `ServiceCollectionExtensions.cs`, with the `Add{Feature}` method the composition root calls. Every public type lives there, except the value objects (below).
- **Everything else is `internal`, in a folder named after its concept:** `Sampling/`, `RabbitMq/`, even with one file. Never after visibility or role (`Internal/`, `Models/`). The keyword says who may use a type; the folder says what it is about.
- **One type per file, named after it.** A union and its cases are one type. Listing the root then shows the whole API, with no `Api.cs` to maintain.
- **The API is concrete:** a class when it holds state or many dependencies, a static method otherwise ([Axiom 13](../chapter2/axiom-13-impureim.md#definitions)). An interface only when there are several implementations.
- **Value objects go in `ValueObjects/`,** the one folder named after a role, because the API and several concepts share them. The ones in the API's signatures are public; inside, they are already-validated data ([Axiom 19](../chapter2/axiom-19-value-objects.md)).
- **Visibility and purity are two different splits.** A concept folder can hold both pure code (static modules) and shell code (an adapter). The layout says who may use a type and what it is about, not whether it has effects. [Axiom 13](../chapter2/axiom-13-impureim.md) still decides that.
- **A project is a slice, and a folder inside it can be one too** ([*Vertical slices*](02-vertical-slices.md#slice-at-every-level)). Each project has this same layout, and the compiler closes everything but its API.

### Who calls whom

Inside a component:

- **An entry point runs the sandwich.** It gathers, calls the core, and acts, through its own data access and adapters ([Axiom 13](../chapter2/axiom-13-impureim.md#definitions)). Where several entry points repeat the same unit of work, or the unit of work is the whole application, they call one use case instead, which does the same. A use case never calls another. Either may call other shell code as one gather or act step.
- **The core calls only the core.**
- **Effects go down, never sideways.** Slices can nest: `Sampling/` may hold `Cpu/` and `Memory/`. A slice may cause effects in itself and in the slices nested inside it. It reads a sister slice only through that slice's read-only API, and never writes to it. This is a rule Jeremy Meyer uses, and I adopt it. A write that needs two sister slices is a sign that the boundary is in the wrong place, or that the data belongs together, which is the question an aggregate answers ([*DDD tactical patterns*](01-DDD-tactical-patterns.md#aggregate)).
- **A feature that spans slices lives in the closest slice that contains them all,** as one sandwich. It gathers through each nested slice's reads, composes their pure decisions, and acts through their writes, in one transaction where they share a database. The logic stays in the nested slices; only the calls move up. It doesn't run their sandwiches: chaining them interleaves effects ([Axiom 13](../chapter2/axiom-13-impureim.md#why)).

To other components:

- **Only through their API.** A component never reads another component's database, the same black box its component tests respect ([Chapter 4](../chapter4/README.md)).
- **Systems owned by others sit behind an adapter** in a folder of its own (`RabbitMq/`), with a small surface in domain words ([*Information hiding*](03-information-hiding.md)).

## Why

- **The surface is visible.** "What does this component offer?" is answered by listing the root folder. That is [Axiom 1](../chapter2/axiom-01-explicit-over-implicit.md) at folder grain: what a caller needs is visible where it looks.
- **The compiler enforces it, not convention.** In C#, a caller can't reach an `internal` type, whatever its folder.
- **So the folder's name is free to say something else.** An `Internal/` folder repeats the keyword, and moves every concept one level down, behind a name that says nothing about the component. `Sampling/` tells the reader what the component does.
- **What changes together sits together.** A concept's state, decision and actions share a folder, so a change to sampling stays in `Sampling/` ([Axiom 8](../chapter2/axiom-08-cohesion.md)). A folder like `Models/` would spread it.

## C# example

The component that samples a process's CPU and memory in my reference implementation:

```text
ProcessMonitoring/
├── ProcessMonitor.cs                the class callers inject
├── ProcessMetrics.cs                the data it returns
├── ProcessMonitorProgress.cs        the events it reports, a union
├── ServiceCollectionExtensions.cs   AddProcessMonitoring()
├── Sampling/                        all internal
│   ├── CpuSample.cs
│   ├── CpuUsage.cs
│   ├── Observation.cs
│   ├── Sampler.cs                   the pure decision
│   ├── SamplerAction.cs
│   ├── SamplerState.cs
│   ├── SamplerStep.cs
│   └── SamplingTarget.cs
└── ValueObjects/
    ├── ServiceName.cs
    └── ThreadCount.cs
```

The four files at the root are what a caller has to know. `ProcessMonitor` is the shell: it reads the process, lets `Sampler` decide, and carries out the actions. It is a concrete class, registered as itself, with no interface next to it.

## Java

Java has no assembly boundary. Package-private access stops at the package, and `com.example.monitoring.sampling` is a different package from `com.example.monitoring`, so a type in the subpackage has to be `public` to be used from the root. That brings back the pubternal problem. Two ways out:

- **Keep the internals in the same package as the API,** package-private. Enforced by the compiler, but there are no concept folders, and the reader tells API from internals by the modifier.
- **Use a JPMS module** (Java 9 and later). The `module-info.java` exports the root package and not the concept packages, so code outside the module can't reach them, however `public` their types are.

> **To do.** Which one I pick, and the example.

## Trade-offs & when NOT to

- **A check the compiler doesn't make.** Nothing stops a `public` type in a concept folder, or an `internal` one at the root. A review rule or an architecture test closes the gap; the tool is a choice for an ADR.
- **Tests that need internals.** `InternalsVisibleTo` lets a test project see `internal` types. Internal pure functions can be function-tested that way; everything else is tested through the API ([Chapter 4](../chapter4/README.md)).
- **The folder doesn't say its types are internal.** A reader has to know the rule, or open a file. An `internal` folder is the better choice where the name is what enforces it: in Go, a package under a directory named `internal` can only be imported from the tree rooted at its parent [1]. The Eclipse platform has the same rule as a naming convention: other components must not reference a package with `internal` in its name [2].
- **A large API makes a long root.** One component of my reference implementation has more than thirty public files there. I accept that: it is the size of what callers have to know, and a sign to check whether they need all of it.
- **`ValueObjects/` costs callers a `using`,** because a folder is a namespace.
- **A shared kernel is all API.** When every type is there for others to use, there is nothing to hide, and public types are grouped in concept folders too.
- **Generated or framework-required types.** Some frameworks need public types (a controller, a serializer target). They go where the framework needs them, and the layout bends.

## What might change tomorrow

- The Java choice: same package, or a JPMS module.
- Whether the same layout works for a deployable service, which adds a composition root and its own dependencies.
- Whether a slice reads another slice through its API, or through a read model of its own, once the reads get heavy.
- How deep slices should nest before the nesting itself becomes the thing a reader has to learn.

## Still to write

From the scope in the [Chapter 6 README](README.md):

- **How to design the API first,** as [Chapter 4](../chapter4/README.md) requires of component tests.
- **The entry points** (and use cases, where one is needed) as ordinary classes, and **the core's static modules.**
- **The adapters** to systems owned by others.
- **A service vs. a library:** the composition root and the service's own dependencies.

## References

[1] **Go**, *Go 1.4 Release Notes*, "Internal packages", 2014. An `internal` directory's packages can only be imported from the tree rooted at its parent; the design is in Russ Cox's document at golang.org/s/go14internal.
<https://go.dev/doc/go1.4>

[2] **Jim des Rivières**, *How to Use the Eclipse API*, Eclipse Corner, 2001. Packages with `internal` in their name are not API; clients must not reference another component's internal packages.
<https://eclipse.googlesource.com/www.eclipse.org/articles/+/refs/heads/master/Article-API-Use/index.html>

[3] **Microsoft**, *Breaking changes in .NET Core 3.0*, "Pubternal APIs removed". Most types in `*.Internal` namespaces became truly `internal`.
<https://learn.microsoft.com/dotnet/core/compatibility/3.0>

[4] **Microsoft**, *Options pattern guidance for .NET library authors*. Registration methods are named `Add{Service}`, in a static class named `{Type}Extensions`.
<https://learn.microsoft.com/dotnet/core/extensions/options-library-authors>

> **Sources to verify before citing:** Simon Brown, "Package by component", in Robert C. Martin, *Clean Architecture* (2017), ch. 34, "The Missing Chapter": one public interface per component, everything else package-private. So far read only in secondary summaries.
