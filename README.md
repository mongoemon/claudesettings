# Claude Code Global Settings

A production-ready Claude Code configuration for multi-platform development — **Web, iOS, Android, React Native, and Flutter**.

Powered by the [ECC (Everything Claude Code)](https://github.com/everything-claude-code/ecc) framework.

---

## What's Inside

| Folder / File | Contents |
|---------------|----------|
| `CLAUDE.md` | Global instructions — injected into every Claude session |
| `AGENTS.md` | Full agent catalog and orchestration rules |
| `agents/` | 61 specialized sub-agents (one per language/platform/workflow) |
| `rules/ecc/` | Always-active coding standards for 19 platforms |
| `commands/` | 75+ slash commands (`/plan`, `/review`, `/pr`, …) |
| `hooks/` | ECC automated hook system (lint, format, type-check on every edit) |
| `mcp-configs/` | MCP server reference templates |
| `settings.example.json` | Sanitized settings template — copy to `settings.json` and fill in keys |

---

## Platform Coverage

| Platform | Rules | Review Agent | Build Agent |
|----------|-------|-------------|-------------|
| React Native / Expo | `rules/ecc/react-native/` | `react-native-reviewer` | `build-error-resolver` |
| Web (React / Next.js) | `rules/ecc/web/` + `typescript/` | `typescript-reviewer` | `build-error-resolver` |
| iOS / Swift | `rules/ecc/swift/` | `swift-reviewer` | `swift-build-resolver` |
| Android / Kotlin | `rules/ecc/kotlin/` | `kotlin-reviewer` | `kotlin-build-resolver` |
| Flutter / Dart | `rules/ecc/dart/` | `flutter-reviewer` | `dart-build-resolver` |
| Python | `rules/ecc/python/` | `python-reviewer` | `build-error-resolver` |
| Go | `rules/ecc/golang/` | `go-reviewer` | `go-build-resolver` |
| Rust | `rules/ecc/rust/` | `rust-reviewer` | `rust-build-resolver` |

---

## Setup on a New Machine

See **[FIRST-SETUP.md](FIRST-SETUP.md)** for the full step-by-step guide (Windows + Mac).

**Quick version:**

```bash
# 1. Clone this repo to your home directory
git clone https://github.com/mongoemon/claudesettings ~/.claude

# 2. Copy and fill in the settings template
cp ~/.claude/settings.example.json ~/.claude/settings.json
# Edit settings.json — add your API keys where placeholders say YOUR_X_HERE

# 3. Install Claude Code from claude.ai

# 4. Install Node.js 18+ from nodejs.org

# 5. Re-enable the Supabase plugin in Claude Code → Settings → Plugins
```

---

## Starting a New Project

1. Create a `CLAUDE.md` at your project root:

```markdown
# My App
## Stack
- Platform: React Native + Expo
- Language: TypeScript
- Backend: Supabase
```

2. Claude detects the stack and routes to the right agents automatically.

See **[USAGE.md](USAGE.md)** for the full quick-start guide.

---

## MCP Servers

| Server | Needs key? | Purpose |
|--------|-----------|---------|
| `context7` | No | Live docs for any library |
| `playwright` | No | Browser automation + E2E |
| `sequential-thinking` | No | Complex reasoning |
| `github` | Yes (PAT) | PRs, issues, repos |
| `supabase` | Yes (project ref) | Database operations |
| `exa-web-search` | Yes | Web research |

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Auto-loaded — global rules every session |
| `USAGE.md` | Human reference — quick-start guide |
| `CLAUDE-SETUP.md` | Human reference — full setup overview |
| `FIRST-SETUP.md` | Human reference — new machine setup (Win + Mac) |
| `settings.example.json` | Copy → `settings.json` and fill in API keys |

### Custom Endpoints and Gateways

ECC does not override Claude Code transport settings. If Claude Code is configured to run through an official LLM gateway or a compatible custom endpoint, the plugin continues to work because hooks, skills, and any retained legacy command shims execute locally after the CLI starts successfully.

Use Claude Code's own environment/configuration for transport selection, for example:

```bash
export ANTHROPIC_BASE_URL=https://your-gateway.example.com
export ANTHROPIC_AUTH_TOKEN=your-token
claude
```
