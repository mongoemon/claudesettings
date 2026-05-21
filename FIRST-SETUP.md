# First Setup Guide

> ⚠️ This file is for humans only. Claude Code does NOT read or load this file automatically.
> It is purely a reference for setting up Claude Code on a new machine.

---

## What Gets Loaded Automatically vs What Doesn't

| File | Auto-loaded by Claude? |
|------|----------------------|
| `~/.claude/CLAUDE.md` | ✅ Yes — injected every session |
| `~/.claude/AGENTS.md` | ✅ Yes — injected every session |
| `<project>/CLAUDE.md` | ✅ Yes — injected when project opens |
| `~/.claude/rules/ecc/**` | ✅ Yes — matched by file extension |
| `~/.claude/hooks/hooks.json` | ✅ Yes — fires on every edit |
| `~/.claude/settings.json` | ✅ Yes — always active |
| `USAGE.md` | ❌ No — human reference only |
| `CLAUDE-SETUP.md` | ❌ No — human reference only |
| `FIRST-SETUP.md` (this file) | ❌ No — human reference only |

---

## Step 1 — Install Required Software

**Windows**
```powershell
# 1. Claude Code — download installer from claude.ai and run it

# 2. Node.js 18+ — download from nodejs.org and run installer

# 3. Python + uv (optional — only for Jira/memory MCPs)
pip install uv
```

**Mac**
```bash
# 1. Claude Code — download from claude.ai, drag to Applications

# 2. Node.js — use nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20

# 3. Python + uv (optional — only for Jira/memory MCPs)
brew install uv
```

---

## Step 2 — Copy the Claude Config Folder

**Windows**
```powershell
# On old PC — zip it
Compress-Archive -Path "C:\Users\$env:USERNAME\.claude" -DestinationPath "claude-config.zip"

# On new PC — extract to same location
Expand-Archive -Path "claude-config.zip" -DestinationPath "C:\Users\$env:USERNAME\"
```

**Mac**
```bash
# On old Mac — zip it
zip -r ~/claude-config.zip ~/.claude

# On new Mac — extract
unzip ~/claude-config.zip -d ~/

# Alternative — rsync over SSH (both Macs on same network)
rsync -av ~/.claude/ user@new-mac-ip:~/.claude/
```

> The config folder contains: 61 agents, rules for 19 platforms, ECC hooks, and MCP configs.

---

## Step 3 — Fix Line Endings (Mac only, if config came from Windows)

**Mac**
```bash
find ~/.claude/scripts -name "*.sh" -exec sed -i '' 's/\r//' {} +
```

**Windows** — not needed.

---

## Step 4 — Verify Node.js Is on PATH for Hooks

Hooks run in a non-interactive shell — if `npx` isn't found, hooks silently skip.

**Windows**
```powershell
# Check if Node is on PATH
node --version
npx --version

# If missing, add Node.js install directory to System PATH via:
# Control Panel → System → Advanced → Environment Variables
```

**Mac**
```bash
# Check what Claude Code's shell will see
/usr/bin/env node --version
/usr/bin/env npx --version

# If those fail but node works in terminal, add nvm to shell profile:
echo 'export PATH="$HOME/.nvm/versions/node/$(nvm current)/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

---

## Step 5 — Re-enable the Supabase Plugin

Both platforms — open Claude Code → **Settings → Plugins → enable Supabase**.

The plugin is registered through Claude Code's plugin system, not just a file in `~/.claude/`.

---

## Step 6 — Add API Keys (if needed)

Both platforms — edit `~/.claude/settings.json` under `mcpServers`:

**Windows path:** `C:\Users\<name>\.claude\settings.json`
**Mac path:** `/Users/<name>/.claude/settings.json`

```json
"github": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "your-pat-here"
  }
}
```

Full templates for all servers: `~/.claude/mcp-configs/mcp-servers.json`

---

## Step 7 — iOS Development (Mac only)

**Mac**
```bash
# Xcode command line tools (required for any Swift/iOS work)
xcode-select --install

# Then install full Xcode from the App Store for simulator support
```

**Windows** — iOS development requires a Mac. Not applicable.

---

## Starting a New Project

### Step 1 — Create a `CLAUDE.md` at the project root

Minimum required content:

```markdown
# My App
## Stack
- Platform: React Native + Expo
- Language: TypeScript
- Backend: Supabase
```

Claude detects the stack from this file and routes to the right agents automatically.

### Step 2 — Add project permissions (optional)

Create `.claude/settings.json` inside the project root:

**Windows**
```powershell
mkdir .claude
New-Item .claude\settings.json
```

**Mac**
```bash
mkdir -p .claude && touch .claude/settings.json
```

Content:
```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(npx expo *)"
    ]
  }
}
```

### Step 3 — Start working

Open the project in Claude Code and describe your task in plain language.
Claude picks the right agent, rules, and tools from the stack you declared.

---

## MCP Servers — What Works Out of the Box

No API keys needed — works immediately after setup:

| Server | Purpose |
|--------|---------|
| `context7` | Live documentation for any library |
| `playwright` | Browser automation and E2E testing |
| `sequential-thinking` | Step-by-step reasoning for complex problems |

Needs API keys (add to `settings.json` when ready):

| Server | Key needed |
|--------|-----------|
| `github` | GitHub Personal Access Token |
| `exa-web-search` | Exa API key |
| `firecrawl` | Firecrawl API key |

---

## Quick Sanity Check After Setup

Ask Claude these to verify everything is working:

```
"What stack is this project using?"          ← tests CLAUDE.md is loaded
"Look up React Navigation v7 using context7" ← tests context7 MCP
"Review the code in this file"              ← tests agent routing
```
