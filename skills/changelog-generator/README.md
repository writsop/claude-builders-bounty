# CHANGELOG Generator Skill

A Claude Code skill that generates clean, readable `CHANGELOG.md` files from any git repository's commit history.

## Features

- **Version tag detection** — Automatically groups commits by semver tags
- **No-tag fallback** — Groups by month when no tags exist
- **Conventional Commits** — Parses `feat:`, `fix:`, `docs:`, etc. prefixes
- **Smart inference** — Categorizes non-conventional commits by keyword analysis
- **Monorepo support** — Filter commits by path for specific packages
- **Merge commit handling** — Skips noise, keeps meaningful squash merges
- **Keep a Changelog format** — Industry-standard output format
- **Comparison links** — Auto-generates GitHub/GitLab diff links between versions

## Installation

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
cp skills/changelog-generator/SKILL.md ~/.claude/skills/changelog-generator.md
```

Or add it to your project's `.claude/skills/` directory.

## Usage

Once installed, simply ask Claude Code:

> "Generate a CHANGELOG for this repo"

> "Create a CHANGELOG.md from the git history"

> "Summarize changes since v1.0.0"

> "Generate release notes for the packages/core directory"

## Output Format

The skill generates [Keep a Changelog](https://keepachangelog.com/) format:

```markdown
# Changelog

## [Unreleased]

### ✨ Features
- Add user authentication ([`abc1234`](link))

### 🐛 Bug Fixes
- Fix memory leak in parser ([`def5678`](link))

## [1.0.0] - 2025-01-15

### ✨ Features
- Initial release with core functionality

[Unreleased]: https://github.com/user/repo/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/user/repo/releases/tag/v1.0.0
```

## Commit Classification

| Prefix | Category |
|--------|----------|
| `feat:` | ✨ Features |
| `fix:` | 🐛 Bug Fixes |
| `docs:` | 📚 Documentation |
| `perf:` | ⚡ Performance |
| `refactor:` | ♻️ Refactoring |
| `test:` | 🧪 Tests |
| `build:`, `ci:` | 🔧 Build & CI |
| `BREAKING CHANGE` | 💥 Breaking Changes |

Non-conventional commits are classified by keyword analysis (e.g., "add" → Features, "fix" → Bug Fixes).

## Options

When requesting a CHANGELOG, you can specify:

- **Path filter**: "Generate CHANGELOG for `packages/core` only"
- **Date range**: "Changes since January 2025"
- **No emojis**: "Use plain text headers"
- **Include authors**: "Show who made each change"
