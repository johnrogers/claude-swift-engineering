# Swift Engineering Plugin

**Version:** 0.2.1

> ⚠️ **Experimental** — This plugin is actively developed. Skills and agents may change.

Modern Swift/SwiftUI toolkit for Claude Code: 17 skills covering Swift 6.2 concurrency, SwiftUI, TCA, SQLiteData/GRDB, testing, and recent Apple platform APIs, plus 4 agents for planning, testing, review, and modernization.

Skills load automatically when their description matches the task. Implementation happens in your main session with the relevant skills loaded; agents are reserved for work that benefits from a separate context.

## Skills

### Architecture & Patterns
| Skill | Purpose |
|-------|---------|
| `composable-architecture` | TCA patterns, reducers, effects, navigation, testing |
| `swiftui-patterns` | iOS 17+ SwiftUI (@Observable, @Bindable, navigation, accessibility) |
| `swiftui-advanced` | Gesture composition, adaptive layout, architecture decisions |
| `modern-swift` | Swift 6.2 concurrency (`@concurrent`, strict concurrency, Sendable, migration) |

### Frameworks & Libraries
| Skill | Purpose |
|-------|---------|
| `sqlite-data` | SQLiteData library (@Table, @FetchAll, migrations, CloudKit sync) |
| `grdb` | GRDB direct SQLite access (complex queries, ValueObservation) |
| `storekit` | StoreKit 2 in-app purchases and subscriptions |
| `foundation-models` | Apple on-device AI (iOS 26+, @Generable, structured output) |
| `swift-networking` | Network.framework (NWConnection, NetworkConnection, TCP/UDP) |

### Platform & Design
| Skill | Purpose |
|-------|---------|
| `ios-hig` | Human Interface Guidelines (accessibility, dark mode, touch targets) |
| `ios-26-platform` | iOS 26 features (Liquid Glass, new SwiftUI APIs, backward compatibility) |
| `haptics` | UIFeedbackGenerator, Core Haptics, AHAP patterns |
| `localization` | String Catalogs, pluralization, RTL layout |

### Development Tools
| Skill | Purpose |
|-------|---------|
| `swift-testing` | Swift Testing (@Test, parameterized tests, async) |
| `swift-style` | House style conventions (naming, access control, structure) |
| `swift-diagnostics` | NavigationStack, build, and memory debugging workflows |
| `generating-swift-package-docs` | On-demand API docs for Swift package dependencies |

If you have Point-Free's official `pfw-*` skills installed, they cover TCA, SQLiteData, StructuredQueries, and Dependencies from the library authors and can be used alongside or instead of `composable-architecture` and `sqlite-data`.

## Agents

| Agent | Purpose | Model |
|-------|---------|-------|
| `@swift-architect` | Plan a feature: TCA vs vanilla, TCA state/action design, UI analysis from mockups, persistence, files, test strategy. Writes `docs/plans/<feature>.md`; doesn't write code. | Opus |
| `@swift-test-creator` | Write and run Swift Testing tests (`TestStore` for TCA) | Inherit |
| `@swift-code-reviewer` | Review changes in a fresh context: concurrency, security, performance, HIG | Inherit |
| `@swift-modernizer` | Migrate legacy code (completion handlers, ObservableObject, UIKit) incrementally | Inherit |

## Workflow

```
@swift-architect  →  docs/plans/<feature>.md   (optional, for non-trivial features)
       ↓
Main session implements the plan (skills load as needed)
       ↓
@swift-test-creator   (or write tests in the main session)
       ↓
@swift-code-reviewer
```

Example:

```
@swift-architect Plan a settings screen with iCloud-synced preferences. Here's a screenshot: [image]
```

Then ask the main session to implement `docs/plans/settings.md`.

## Commands

| Command | Purpose |
|---------|---------|
| `/snapshot` | Write a short handoff summary to `.claude/snapshot.md` for a future session |
| `/restore-snapshot` | Resume from `.claude/snapshot.md`, then delete it |

## Scripts

- `scripts/bump-plugin-version.sh [patch|minor|major]` — bumps the version in `plugin.json`, `marketplace.json`, and this README
- `scripts/get-recent-simulator.sh` — prints the most recent available iOS simulator

## Conventions

- iOS 26+, Swift 6.2, strict concurrency (agents adapt to the project's actual deployment target)
- SwiftUI-first; TCA for complex state, `@Observable` for simpler features
- SQLiteData for persistence; SwiftData and Core Data only on request
- Swift Testing over XCTest

## Installation

```bash
/plugin marketplace add https://github.com/johnrogers/claude-swift-engineering
/plugin install swift-engineering
```

## Contributing

Contributions are welcome, especially skills for recent Apple APIs that models don't know well yet. Skills should cover what a model wouldn't already do correctly; skip general Swift knowledge. Test changes against a real Swift project and update both READMEs.

## License

MIT. See [LICENSE](LICENSE).

## Feedback

Report issues at the [GitHub repository](https://github.com/johnrogers/claude-swift-engineering/issues).
