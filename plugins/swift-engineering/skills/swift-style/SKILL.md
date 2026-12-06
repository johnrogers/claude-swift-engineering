---
name: swift-style
description: Swift code style conventions for clean, readable code. Use when writing Swift code to ensure consistent formatting, naming, organization, and idiomatic patterns.
---

# Swift Style

House conventions on top of the Swift API Design Guidelines. Follow the project's existing style (and any SwiftFormat/SwiftLint config) where it differs.

## Naming

- No abbreviations except URL, ID, UUID: `configuration`, not `cfg`; `manager`, not `mgr`.
- Avoid vague type names (`Manager`, `Helper`, `Handler`, `Utils`). Name the responsibility: `PaymentProcessor`, `ImageCache`.

## Structure

- Keep the happy path at the left margin: `guard` early, don't nest `if`.
- Group protocol conformances in extensions with `// MARK: - ProtocolName`.
- Namespace constants with a case-less `enum`.

## Syntax

- Omit `self` unless the compiler requires it.
- Omit `get` on read-only computed properties.
- Use trailing closure syntax only when there's a single closure parameter.
- Use shorthand types: `[String]`, `[String: Int]`, `String?`.
- Annotate empty collections: `var names: [String] = []`.
- Use `guard let self else { return }` after a `[weak self]` capture.

## Access Control

- `private` over `fileprivate`.
- Never write `internal`; it's the default.
- Access modifier comes first: `private static let`, not `static private let`.

## Comments

- Explain why, not what. Delete comments that restate the code.
- Use `//` and `///`, not `/* */`.

Code should compile without warnings.
