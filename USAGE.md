# Claude Code — Quick Start

## New Project Setup (3 steps)

**1. Copy the project template**
```
copy C:\Users\nekoe\.claude\projects\template\CLAUDE.md <your-project>\CLAUDE.md
```
Or create manually — minimum required content:
```markdown
# My App
## Stack
- Platform: React Native + Expo
- Language: TypeScript
- Backend: Supabase
```

**2. Open the project in VS Code with Claude Code**
```
code <your-project>
```

**3. Tell Claude your first task**
```
plan a user authentication flow with email + password using Supabase
```
Claude detects the stack from `CLAUDE.md` and routes to the right agents automatically.

---

## Daily Workflow

```
Start feature   →  /plan
Write code      →  Claude codes, hooks auto-run (lint, type check)
Review          →  /review
Security check  →  /security-scan    (before any auth/payment commit)
Commit          →  /pr               (drafts conventional commit + PR)
```

---

## Slash Commands — Most Used

| Command | When to use |
|---------|------------|
| `/plan` | Before starting any non-trivial feature |
| `/review` | After writing or modifying code |
| `/security-scan` | Before committing auth, payments, or user data |
| `/pr` | Ready to open a pull request |
| `/checkpoint` | Save progress mid-task |
| `/flutter-review` | Flutter-specific code review |
| `/go-review` | Go-specific code review |
| `/rust-review` | Rust-specific code review |
| `/python-review` | Python-specific code review |

---

## Platform → Agent Cheat Sheet

| Your file | Claude uses |
|-----------|------------|
| `*.tsx` + `metro.config.js` | `react-native-reviewer` |
| `*.swift` / `*.xcodeproj` | `swift-reviewer` |
| `*.kt` / `build.gradle` | `kotlin-reviewer` |
| `*.dart` / `pubspec.yaml` | `flutter-reviewer` |
| `*.tsx` / `next.config.*` | `typescript-reviewer` |
| `*.py` / `requirements.txt` | `python-reviewer` |
| `*.go` / `go.mod` | `go-reviewer` |
| `*.rs` / `Cargo.toml` | `rust-reviewer` |

---

## Ask Claude Anything

```
"plan a login screen with biometric fallback"
"review the code you just wrote"
"fix the build error"
"look up TanStack Query v5 useInfiniteQuery using context7"
"run the E2E tests and show me the results"
"what's the performance issue in this list component?"
```

Claude picks the right agent, tools, and rules for the stack — you just describe what you want.

---

## Key Files

| File | Purpose |
|------|---------|
| `~/.claude/CLAUDE.md` | Global rules — always active |
| `~/.claude/CLAUDE-SETUP.md` | Full setup reference |
| `~/.claude/AGENTS.md` | Complete agent catalog |
| `<project>/CLAUDE.md` | Project stack + rules |
| `<project>/.claude/settings.json` | Project permissions |
