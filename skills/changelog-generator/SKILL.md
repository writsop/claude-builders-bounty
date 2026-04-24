# Skill: CHANGELOG Generator

Generate a clean, readable CHANGELOG.md from any git repository's commit history.

## When to Use

Use this skill when a user asks you to:
- Generate a CHANGELOG for a project
- Summarize git history into release notes
- Create a CHANGELOG.md file
- Document what changed between versions/tags

## Instructions

### Step 1: Detect Version Tags

Run `git tag --sort=-version:refname` to list all tags. If tags exist, use them as version boundaries. If no tags exist, fall back to grouping commits by month.

### Step 2: Gather Commits

For each version range (or month), gather commits:

```bash
# Between tags:
git log v1.0.0..v1.1.0 --pretty=format:"%H|%s|%an|%ad" --date=short

# For unreleased (HEAD to latest tag):
git log v1.1.0..HEAD --pretty=format:"%H|%s|%an|%ad" --date=short

# No tags - all commits:
git log --pretty=format:"%H|%s|%an|%ad" --date=short
```

For monorepos, add path filtering: `git log -- path/to/package`

### Step 3: Classify Commits

Parse each commit subject line using Conventional Commits format:

| Prefix | Category |
|--------|----------|
| `feat:` | ✨ Features |
| `fix:` | 🐛 Bug Fixes |
| `docs:` | 📚 Documentation |
| `perf:` | ⚡ Performance |
| `refactor:` | ♻️ Refactoring |
| `test:` | 🧪 Tests |
| `build:`, `ci:` | 🔧 Build & CI |
| `chore:` | 🏗️ Chores |
| `BREAKING CHANGE` or `!:` | 💥 Breaking Changes |

For non-conventional commits, infer the category:
- Contains "add", "new", "feature", "implement" → Features
- Contains "fix", "bug", "patch", "resolve" → Bug Fixes
- Contains "doc", "readme", "comment" → Documentation
- Contains "test", "spec" → Tests
- Contains "refactor", "clean", "rename" → Refactoring
- Everything else → Other Changes

### Step 4: Handle Special Commits

- **Merge commits**: Skip commits matching `^Merge (branch|pull request|remote)` unless they contain meaningful descriptions
- **Squash merges**: Include these — they represent completed features
- **Revert commits**: Place in a "⏪ Reverts" category
- **Release commits**: Skip commits like `chore: release v1.2.3` or `bump version`

### Step 5: Generate Output

Use [Keep a Changelog](https://keepachangelog.com/) format:

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### ✨ Features
- Description of feature ([`abc1234`](link))

### 🐛 Bug Fixes
- Description of fix ([`def5678`](link))

## [1.1.0] - 2025-03-15

### ✨ Features
- New awesome feature ([`aaa1111`](link))

### 💥 Breaking Changes
- Removed deprecated API ([`bbb2222`](link))

## [1.0.0] - 2025-01-01

### ✨ Features
- Initial release

[Unreleased]: https://github.com/user/repo/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/user/repo/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/user/repo/releases/tag/v1.0.0
```

### Step 6: Generate Comparison Links

Detect the remote URL:
```bash
git remote get-url origin
```

Convert to HTTPS comparison URL format:
- GitHub: `https://github.com/user/repo/compare/v1.0.0...v1.1.0`
- GitLab: `https://gitlab.com/user/repo/-/compare/v1.0.0...v1.1.0`

Add comparison links at the bottom of the CHANGELOG.

### Step 7: Write the File

Write the generated content to `CHANGELOG.md` in the repository root (or the path requested by the user).

## Options

- **Path filter** (monorepo): Only include commits touching files under a specific path
- **Date range**: Only include commits after a certain date
- **Max entries per version**: Limit number of entries shown (default: no limit)
- **Include authors**: Add author attribution to each entry
- **No emojis**: Use text-only category headers (Added, Fixed, Changed, etc.)

## Example Usage

User: "Generate a CHANGELOG for this repo"

1. Run `git tag --sort=-version:refname` → found tags v2.0.0, v1.1.0, v1.0.0
2. Gather commits for each range
3. Classify each commit
4. Output formatted CHANGELOG.md
5. Write to file
