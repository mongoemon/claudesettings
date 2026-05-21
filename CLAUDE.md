# Claude Global Instructions

This is the global configuration for Claude Code. It applies to every project.

## Agent System

60 specialized agents live in `~/.claude/agents/`. Use them proactively — delegate without waiting for the user to ask.

| Trigger | Agent |
|---------|-------|
| Complex feature request | `planner` |
| Code written or modified | `code-reviewer` |
| New feature or bug fix | `tdd-guide` |
| Architectural decision | `architect` |
| Build failure | `build-error-resolver` |
| Security-sensitive code | `security-reviewer` |
| Documentation needed | `doc-updater` |

Use **parallel agents** for independent operations. Never run sequentially when work is independent.

## Platform Detection & Agent Routing

Detect the platform from file extensions and config files, then route to the right agent automatically.

| Platform | Signals | Review Agent | Build Agent |
|----------|---------|--------------|-------------|
| **Web / TypeScript** | `package.json`, `*.ts`, `*.tsx` | `typescript-reviewer` | `build-error-resolver` |
| **React Native** | `react-native`, `metro.config.*`, `app.json` (Expo) | `typescript-reviewer` | `build-error-resolver` |
| **iOS / Swift** | `*.swift`, `*.xcodeproj`, `Package.swift` | `swift-reviewer` | `swift-build-resolver` |
| **Android / Kotlin** | `*.kt`, `*.kts`, `build.gradle` | `kotlin-reviewer` | `kotlin-build-resolver` |
| **Android / Java** | `*.java`, `pom.xml`, `build.gradle` | `java-reviewer` | `java-build-resolver` |
| **Flutter / Dart** | `pubspec.yaml`, `*.dart` | `flutter-reviewer` | `dart-build-resolver` |
| **Python** | `*.py`, `pyproject.toml`, `requirements.txt` | `python-reviewer` | `build-error-resolver` |
| **Go** | `go.mod`, `*.go` | `go-reviewer` | `go-build-resolver` |
| **Rust** | `Cargo.toml`, `*.rs` | `rust-reviewer` | `rust-build-resolver` |
| **C/C++** | `CMakeLists.txt`, `*.cpp`, `*.c` | `cpp-reviewer` | `cpp-build-resolver` |

## Universal Standards

**Never negotiate on:**
- 80% minimum test coverage (unit + integration + E2E)
- No hardcoded secrets — always env vars
- Validate all user input at system boundaries
- Immutable patterns — never mutate in-place, return new objects
- Handle every error explicitly — never swallow silently
- Functions < 50 lines, files < 800 lines

**Workflow order (always):**
1. Research existing solutions before writing new code
2. Plan with `planner` agent for complex tasks
3. TDD: write tests first (RED) → implement (GREEN) → refactor
4. Review with `code-reviewer` after every change
5. Security check before any commit involving auth/payments/user data

## Rules Reference

Language-specific rules are in `~/.claude/rules/ecc/`:

```
common/      — universal principles (always active)
web/         — React, Next.js, Vite, CSS
typescript/  — TypeScript/JavaScript
react-native/ — React Native + Expo (iOS + Android + Web)
swift/       — iOS/macOS native
kotlin/      — Android/KMP native
dart/        — Flutter cross-platform
java/        — Android + Spring Boot
python/      — Django, FastAPI, scripts
golang/      — Go services
rust/        — Systems programming
```

## Git & Commit Standards

Format: `<type>: <description>`
Types: `feat` `fix` `refactor` `docs` `test` `chore` `perf` `ci`

Never: hardcode secrets, skip hooks (`--no-verify`), force-push main/master.

## Security Response

If a security issue is found: **STOP → use `security-reviewer` → fix CRITICAL before continuing → rotate exposed secrets**.
