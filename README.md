# coding-playbook
A comprehensive guide on how I think programs should be coded nowadays.

## Introduction

I write this playbook to establish all my continuous learning about coding in my adventure to look for simplicity first.

The main and final goal of this playbook is to provide the building blocks that will allow any engineer working in high level, general purpose languages like C# and Java, to produce code that is as simple as possible, as honest as possible and as robust as possible.

I do this by cherry picking the concepts that I think are worth it, without marrying the whole paradigm, language, framework, design, architecture, etc.

## Scope

The target is the kind of code that makes up ordinary business software: line-of-business systems, web and desktop applications, internal services, integration code.

It is **not** aimed at real-time, low-latency, or high-throughput workloads. Those obey different constraints (cache locality, memory layout, lock-free structures) and the building blocks here will not always be the right tool for them.

For now it will be a collection of markdown files with principles, examples, justifications and decisions.

## Code examples

Examples in this playbook use the current LTS versions of each target language:

- **C# 14** on **.NET 10 LTS** (released November 2025)
- **Java 25 LTS** (released September 2025)

## This book changes

The axioms in [Chapter 2](book/chapter2/README.md) are small, stable ideas, and I don't expect them to change often. What changes is how languages express them, and what I learn from using them in real code. When that happens, I update this book. For example, if C# gets a better way to model a domain value than the value objects I use today, I may add or replace an axiom and update the Plays that build on it.

---

## Start reading here

**[Chapter 1](book/chapter1/README.md)**
