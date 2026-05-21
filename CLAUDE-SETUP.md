# Claude Code Setup — Overview & Project Guide

> This document explains the complete Claude Code configuration at `~/.claude/` and how to apply it to any new or existing project.

---

## What This Setup Provides

A production-ready Claude Code configuration powered by the **ECC (Everything Claude Code)** framework. It covers:

- **61 specialized agents** — one for every language, platform, and workflow
- **Language rules** — always-active coding standards for 19 platforms
- **MCP servers** — live docs, browser automation, reasoning tools
- **Hook system** — automated quality checks on every file save
- **Slash commands** — 75+ workflow shortcuts

This setup is designed for multi-platform development across **Web**, **iOS**, **Android**, and **cross-platform** (React Native, Flutter).

---

## Directory Structure

```
~/.claude/
├── CLAUDE.md                  ← Global instructions (always loaded)
├── CLAUDE-SETUP.md            ← This file
├── AGENTS.md                  ← Full agent catalog and orchestration rules
├── settings.json              ← Active permissions, MCP servers, theme
│
├── agents/                    ← 61 specialized sub-agents
│   ├── react-native-reviewer.md
│   ├── swift-reviewer.md
│   ├── kotlin-reviewer.md
│   ├── flutter-reviewer.md
│   ├── typescript-reviewer.md
│   ├── code-reviewer.md
│   ├── planner.md
│   ├── security-reviewer.md
│   └── ... (56 more)
│
├── rules/ecc/                 ← Always-active coding standards
│   ├── common/                ← Universal rules (all projects)
│   ├── react-native/          ← RN + Expo rules
│   ├── web/                   ← React, Next.js, CSS
│   ├── typescript/            ← TypeScript / JavaScript
│   ├── swift/                 ← iOS / macOS
│   ├── kotlin/                ← Android / KMP
│   ├── dart/                  ← Flutter
│   ├── java/                  ← Android + Spring Boot
│   ├── python/                ← Django, FastAPI, scripts
│   ├── golang/                ← Go services
│   ├── rust/                  ← Systems programming
│   └── ... (8 more)
│
├── commands/                  ← Slash commands (/plan, /review, /test, …)
├── hooks/                     ← ECC automated hook system
└── mcp-configs/               ← MCP server reference templates
```

---

## Active MCP Servers

| Server | Purpose | Config needed? |
|--------|---------|----------------|
| `context7` | Live docs for any library or framework | None |
| `playwright` | Browser automation, E2E, UI screenshots | None |
| `sequential-thinking` | Chain-of-thought for complex problems | None |
| `supabase` | Database operations (enabled via plugin) | Project ref |
| `unity` | Unity game dev integration | localhost:8080 |

**To activate remaining servers** (GitHub, Exa, Firecrawl, etc.), add your API keys to `settings.json` under `mcpServers` using the templates in `mcp-configs/mcp-servers.json`.

---

## Platform Coverage

| Platform | Rules | Review Agent | Build Agent |
|----------|-------|-------------|-------------|
| **React Native / Expo** | `react-native/` | `react-native-reviewer` | `build-error-resolver` |
| **Web (React/Next.js)** | `web/` + `typescript/` | `typescript-reviewer` | `build-error-resolver` |
| **iOS / Swift** | `swift/` | `swift-reviewer` | `swift-build-resolver` |
| **Android / Kotlin** | `kotlin/` | `kotlin-reviewer` | `kotlin-build-resolver` |
| **Flutter / Dart** | `dart/` | `flutter-reviewer` | `dart-build-resolver` |
| **Android / Java** | `java/` | `java-reviewer` | `java-build-resolver` |
| **Python** | `python/` | `python-reviewer` | `build-error-resolver` |
| **Go** | `golang/` | `go-reviewer` | `go-build-resolver` |
| **Rust** | `rust/` | `rust-reviewer` | `rust-build-resolver` |
| **C / C++** | `cpp/` | `cpp-reviewer` | `cpp-build-resolver` |

---

## Applying This Setup to a New Project

### Step 1 — Create a project `CLAUDE.md`

Every project needs a `CLAUDE.md` at its root. This is where you tell Claude what the project is and how to work on it.

**Minimal template:**

```markdown
# Project Name

## Stack
- Platform: React Native + Expo SDK 52
- Language: TypeScript 5.x
- State: Zustand + TanStack Query
- Backend: Supabase

## Agent Routing
| Task | Agent |
|------|-------|
| Feature planning | `planner` |
| Code changes | `react-native-reviewer` |
| Build failures | `build-error-resolver` |
| Security review | `security-reviewer` |

## Project-specific rules
- Min iOS target: 16.0
- Min Android SDK: 26
- All screens must have E2E coverage in Detox
```

The more context you give (stack, constraints, architecture decisions), the better Claude's responses will be.

### Step 2 — Create a `.claude/` directory (optional but recommended)

```
your-project/
├── CLAUDE.md
└── .claude/
    └── settings.json     ← project-specific permissions and MCP overrides
```

**Minimal `.claude/settings.json`:**

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(npx *)",
      "Bash(git *)"
    ]
  }
}
```

### Step 3 — Let Claude detect the platform

Claude reads the file tree and picks the right agents automatically:

| If Claude sees… | It will use… |
|-----------------|-------------|
| `metro.config.js`, `app.json` | React Native rules + `react-native-reviewer` |
| `*.swift`, `*.xcodeproj` | Swift rules + `swift-reviewer` |
| `*.kt`, `build.gradle` | Kotlin rules + `kotlin-reviewer` |
| `pubspec.yaml`, `*.dart` | Dart rules + `flutter-reviewer` |
| `package.json`, `*.tsx` | TypeScript rules + `typescript-reviewer` |
| `go.mod`, `*.go` | Go rules + `go-reviewer` |
| `Cargo.toml`, `*.rs` | Rust rules + `rust-reviewer` |

---

## Applying This Setup to an Existing Project

### Step 1 — Check what's already there

```bash
ls CLAUDE.md .claude/
```

If neither exists, follow the new project steps above.

### Step 2 — Add platform context to `CLAUDE.md`

If a `CLAUDE.md` exists but has no platform/stack info, add a **Stack** section so Claude routes to the right agents from the first message.

### Step 3 — Set permissions for your toolchain

Common permission entries for each platform:

**React Native / Expo:**
```json
"allow": ["Bash(npm run *)", "Bash(npx expo *)", "Bash(npx eas *)"]
```

**Flutter:**
```json
"allow": ["Bash(flutter *)", "Bash(dart *)"]
```

**iOS / Swift:**
```json
"allow": ["Bash(xcodebuild *)", "Bash(swift *)"]
```

**Android / Kotlin:**
```json
"allow": ["Bash(./gradlew *)", "Bash(adb *)"]
```

---

## Standard Workflow for Any Feature

Claude follows this order automatically. You can reference these commands:

```
1. Plan          →  /plan  or  ask Claude to plan before coding
2. Write tests   →  /tdd   or  ask Claude to write tests first
3. Implement     →  Claude codes, hooks run automatically
4. Review        →  /review  or  Claude reviews after each change
5. Security scan →  /security-scan  before commit
6. Commit        →  conventional commit format (feat/fix/chore/…)
```

---

## Key Slash Commands

| Command | What it does |
|---------|-------------|
| `/plan` | Create an implementation plan before coding |
| `/review` | Run code review on current changes |
| `/security-scan` | Security audit (auth, secrets, input validation) |
| `/flutter-review` | Flutter-specific review |
| `/go-review` | Go-specific review |
| `/rust-review` | Rust-specific review |
| `/python-review` | Python-specific review |
| `/pr` | Create a pull request with full summary |
| `/checkpoint` | Save progress checkpoint |
| `/save-session` | Persist session context for later |

---

## Universal Standards (Always Active)

These apply to every project, every language, every platform:

| Standard | Rule |
|----------|------|
| Test coverage | 80% minimum (unit + integration + E2E) |
| Secrets | Never hardcoded — always env vars or secret manager |
| Input validation | Always at system boundaries (user input, API responses) |
| Immutability | Never mutate in place — return new objects |
| Error handling | Handle explicitly at every level — never swallow silently |
| Function size | < 50 lines |
| File size | < 800 lines — extract modules when larger |
| Nesting depth | < 4 levels — use early returns |

---

## Quick Reference: Which Agent for What

| Situation | Agent to use |
|-----------|-------------|
| Starting a new feature | `planner` |
| After writing any code | `code-reviewer` |
| React Native code changes | `react-native-reviewer` |
| iOS / Swift changes | `swift-reviewer` |
| Android / Kotlin changes | `kotlin-reviewer` |
| Flutter / Dart changes | `flutter-reviewer` |
| TypeScript / web changes | `typescript-reviewer` |
| Build is broken | matching `*-build-resolver` |
| Auth / payments / user data | `security-reviewer` |
| Need library docs | `docs-lookup` (uses context7) |
| E2E tests | `e2e-runner` (uses playwright) |
| Architectural decision | `architect` |
| Dead code / cleanup | `refactor-cleaner` |

---

## Troubleshooting

**Claude is using the wrong agent / language:**
→ Add a `## Stack` section to your `CLAUDE.md` naming the exact platform and language.

**Hooks not running:**
→ ECC hooks are in `~/.claude/hooks/hooks.json`. Verify the ECC plugin is enabled in `settings.json` under `enabledPlugins`.

**MCP server not connecting:**
→ Run `claude mcp list` in the terminal to see active servers and their status.

**Build errors not being fixed:**
→ Use the platform-specific build resolver explicitly: "use the kotlin-build-resolver agent to fix this".

**Context7 not finding docs:**
→ Use the full package name: "look up @tanstack/react-query v5 useQuery options using context7".
