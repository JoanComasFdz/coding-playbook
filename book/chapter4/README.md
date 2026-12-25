# Chapter 4 — Testing

[Chapter 2](../chapter2/README.md) split every module into a pure core and an impure shell. That split also decides how the code is tested. This chapter says how. None of it depends on whether the shell talks to a database, a feed or a queue.

A test has two jobs. It has to find real faults, and it has to tell the reader what the code does. The first depends on what you test, and at which level. The second depends on how the test is written.

> **Draft.** The position and its why are here, with examples of function tests and persistence tests. Still to do: one full example, from the controller to its component test, and some sources (see each file's *Open questions*).

## Contents

1. **[What to test](01-what-to-test.md)**: which level each part of the code is tested at, and why nothing is mocked in between.
2. **[Readable tests](02-readable-tests.md)**: how to name a test, how to keep its setup from hiding what it says, and how to assert a union's case.

## Scope

This chapter is about tests as code: what to test, at which level, and how. CI pipelines, test environments as infrastructure and deployment are out of scope, as they are for the whole book. Tool picks (Testcontainers, ASP.NET Core's in-process test host, WireMock and similar) are dated choices that belong in ADRs.

---

← Previous: [Chapter 3 — Readability](../chapter3/README.md) · Next: [What to test](01-what-to-test.md) →
