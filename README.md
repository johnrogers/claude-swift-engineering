
<div align="right">
  <details>
    <summary >🌐 Language</summary>
    <div>
      <div align="center">
        <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=en">English</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=zh-CN">简体中文</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=zh-TW">繁體中文</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=ja">日本語</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=ko">한국어</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=hi">हिन्दी</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=th">ไทย</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=fr">Français</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=de">Deutsch</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=es">Español</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=it">Italiano</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=ru">Русский</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=pt">Português</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=nl">Nederlands</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=pl">Polski</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=ar">العربية</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=fa">فارسی</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=tr">Türkçe</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=vi">Tiếng Việt</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=id">Bahasa Indonesia</a>
        | <a href="https://openaitx.github.io/view.html?user=johnrogers&project=claude-swift-engineering&lang=as">অসমীয়া</
      </div>
    </div>
  </details>
</div>

# claude-swift-engineering

[![License](https://img.shields.io/badge/license-MIT-green)](#) [![Platform](https://img.shields.io/badge/platform-iOS%2026%2B%20%7C%20macOS-blue)](#)

> Claude Code plugin marketplace for modern Swift/SwiftUI development

The **swift-engineering** plugin gives Claude Code current knowledge of Swift 6.2, SwiftUI, TCA (The Composable Architecture), and recent Apple platform APIs:

- **17 skills** — Swift 6.2 concurrency, SwiftUI, TCA, SQLiteData/GRDB, StoreKit 2, Foundation Models, Network.framework, iOS 26/Liquid Glass, HIG, localization, haptics, testing, diagnostics
- **4 agents** — feature planning (`@swift-architect`), test creation, code review, and legacy modernization

## Installation

```bash
/plugin marketplace add https://github.com/johnrogers/claude-swift-engineering
/plugin install swift-engineering
```

See [plugins/swift-engineering/README.md](plugins/swift-engineering/README.md) for the full skill and agent reference and workflow.

## Repository Structure

```
claude-swift-engineering/
├── .claude-plugin/
│   └── marketplace.json        # Marketplace configuration
└── plugins/
    └── swift-engineering/
        ├── .claude-plugin/plugin.json
        ├── agents/
        ├── skills/
        ├── commands/
        ├── scripts/
        └── README.md
```

## Development

Bump the version after changes (updates `plugin.json`, `marketplace.json`, and the plugin README):

```bash
bash plugins/swift-engineering/scripts/bump-plugin-version.sh [patch|minor|major]
```

When adding a skill or agent, follow the existing ones in `skills/` or `agents/` and update both READMEs.

## Principles

- **Local-first** — SQLiteData and UserDefaults by default; SwiftData and Core Data only on request
- **Modern Swift only** — Swift 6.2 with strict concurrency, no deprecated APIs
- **Skills over agents** — Implementation happens in the main session with skills loaded; agents are used where a separate context helps (planning, review)

## License

MIT License — See [LICENSE](LICENSE) file for details.
