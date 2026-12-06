---
name: modern-swift
description: Use when writing async/await code, enabling strict concurrency, fixing Sendable errors, migrating from completion handlers, managing shared state with actors, or using Task/TaskGroup for concurrency.
---

# Modern Swift (6.2+)

Swift 6.2 concurrency specifics and migration guidance. General async/await, actor, and TaskGroup usage is assumed knowledge.

## Defaults

- Start single-threaded (main actor). Add `@concurrent` or actors only when profiling shows a need.
- With `NonisolatedNonsendingByDefault` (on under Xcode 26's Approachable Concurrency setting), nonisolated async functions run on the caller's actor; use `@concurrent` to explicitly move work off it. Default main-actor isolation is a separate setting (`-default-isolation MainActor`).
- Prefer `async`/`await` over completion handlers, `@MainActor` over `DispatchQueue.main`, actors over locks, `TaskGroup` over `DispatchGroup`.

## Reference Loading Guide

Load the references relevant to the task at hand.

| Reference | Load When |
|-----------|-----------|
| **[Swift 6 Concurrency](references/swift6-concurrency.md)** | Using `@concurrent`, `nonisolated(unsafe)`, isolated conformances, or actor patterns |
| **[Strict Concurrency](references/strict-concurrency.md)** | Enabling Swift 6 strict mode or fixing Sendable errors |
| **[Modern Attributes](references/modern-attributes.md)** | Using `@preconcurrency`, `@backDeployed`, `package`, `noasync` |
| **[Migration Patterns](references/migration-patterns.md)** | Modernizing completion handlers, delegates, or UIKit code |

## Common Mistakes

1. **`@unchecked Sendable` as a quick fix** — It opts out of compiler checking and hides real data races. Fix the underlying isolation instead.

2. **`isCancelled` checks that don't stop work** — Checking `Task.isCancelled` without returning or throwing silently ignores cancellation. Prefer `try Task.checkCancellation()` in loops.

3. **Long-lived tasks retaining `self`** — An unstructured `Task` that loops or awaits indefinitely keeps `self` alive. Use `[weak self]` there, or SwiftUI's `.task`, which cancels with the view's lifetime. Short-lived tasks don't need it.

4. **Missing `@MainActor` on UI types and test suites** — `@Observable` models driving UI and test suites that touch them need main-actor isolation unless the module defaults to it.

5. **Actor re-entrancy** — State can change across any `await` inside an actor method. Re-check invariants after each suspension point.
