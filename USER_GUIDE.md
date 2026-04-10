# codesight User Guide

A practical, step-by-step guide to getting the most out of codesight.

## Table of Contents

- [Quick Start](#quick-start)
- [Core Concepts](#core-concepts)
- [Usage by Scenario](#usage-by-scenario)
  - [Scenario 1: First Time Setup](#scenario-1-first-time-setup)
  - [Scenario 2: Using with Claude Code](#scenario-2-using-with-claude-code)
  - [Scenario 3: Using with Cursor](#scenario-3-using-with-cursor)
  - [Scenario 4: Using with GitHub Copilot](#scenario-4-using-with-github-copilot)
  - [Scenario 5: Using with OpenAI Codex](#scenario-5-using-with-openai-codex)
  - [Scenario 6: Team Onboarding](#scenario-6-team-onboarding)
  - [Scenario 7: Pre-Change Impact Analysis](#scenario-7-pre-change-impact-analysis)
  - [Scenario 8: Mapping Knowledge & Decisions](#scenario-8-mapping-knowledge--decisions)
- [Understanding the Output](#understanding-the-output)
- [MCP Server Setup](#mcp-server-setup)
- [Keeping Context Fresh](#keeping-context-fresh)
- [Configuration](#configuration)
- [Command Reference](#command-reference)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

**Requirements:** Node.js >= 18. No API keys, no dependencies to install.

```bash
# Navigate to your project root and run:
npx codesight
```

That's it. codesight scans your project and generates a `.codesight/` folder containing structured context files. Your AI assistant can now read these instead of spending thousands of tokens exploring your codebase manually.

---

## Core Concepts

**What codesight does:** It scans your codebase using AST parsing (for TypeScript) and regex detection (for 13 other languages), then outputs a structured map of your project — routes, database schema, components, dependencies, environment variables, and more.

**Why it matters:** Without codesight, every AI coding session starts with your assistant running dozens of `grep`, `glob`, and file reads to understand your project. This wastes 26K-47K tokens per session. codesight compresses this to ~3K-5K tokens in a single pre-compiled file.

**How AI assistants use it:** Your AI reads `.codesight/CODESIGHT.md` at the start of a session and immediately understands your project's architecture, routes, schema, and high-impact files.

---

## Usage by Scenario

### Scenario 1: First Time Setup

The recommended first-time workflow for any project:

```bash
# Step 1: Generate the context map
npx codesight

# Step 2: Generate the wiki for targeted queries
npx codesight --wiki

# Step 3: Generate AI tool config files (CLAUDE.md, .cursorrules, etc.)
npx codesight --init

# Step 4: (Optional) See token savings breakdown
npx codesight --benchmark

# Step 5: Commit the generated files
git add .codesight/ CLAUDE.md .cursorrules codex.md AGENTS.md .github/copilot-instructions.md
git commit -m "Add codesight context map and AI configs"
```

After this, every AI session in your project starts with full context from the first message.

### Scenario 2: Using with Claude Code

**Option A: Static files (simplest)**

After running `npx codesight --init`, a `CLAUDE.md` file is generated in your project root. Claude Code automatically reads this file at the start of every session.

```bash
npx codesight && npx codesight --init
```

**Option B: MCP server (most powerful)**

The MCP server lets Claude Code query your project context on demand — only loading what it needs.

1. Create or edit `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "codesight": {
      "command": "npx",
      "args": ["codesight", "--mcp"]
    }
  }
}
```

2. Restart Claude Code. It will now have access to 13 codesight tools.

Claude Code can now ask questions like "what routes exist?", "show me the schema for the user model", or "what's the blast radius if I change this file?" — all answered from cached context in milliseconds.

### Scenario 3: Using with Cursor

```bash
# Generate Cursor-specific config
npx codesight --profile cursor
```

This creates a `.cursorrules` file with your project context. Cursor reads it automatically.

For MCP integration, add to your Cursor settings:

```json
{
  "mcpServers": {
    "codesight": {
      "command": "npx",
      "args": ["codesight", "--mcp"]
    }
  }
}
```

### Scenario 4: Using with GitHub Copilot

```bash
npx codesight --profile copilot
```

This generates `.github/copilot-instructions.md` with your project context. Copilot reads it automatically in VS Code.

### Scenario 5: Using with OpenAI Codex

```bash
npx codesight --profile codex
```

This generates `codex.md` and `AGENTS.md`. For MCP support, add to `~/.codex/config.toml`:

```toml
[mcp_servers.codesight]
command = "npx"
args = ["codesight", "--mcp"]
startup_timeout_sec = 60
```

> **Tip:** Set `startup_timeout_sec = 60` because `npx` needs time to resolve the package on first run. For faster startup, install globally: `npm install -g codesight`.

### Scenario 6: Team Onboarding

Use the visual HTML report to onboard new team members:

```bash
npx codesight --open
```

This opens an interactive dashboard in the browser showing:
- All API routes with methods and tags
- Database schema with fields and relations
- Dependency hot files (most imported = highest risk)
- Environment variable audit
- Token savings breakdown

Share `.codesight/report.html` with your team for a quick project overview.

### Scenario 7: Pre-Change Impact Analysis

Before modifying a critical file, check what it will affect:

```bash
npx codesight --blast src/db/index.ts
```

This performs a BFS through your import graph and shows:
- All transitively affected files
- Affected routes
- Affected models
- How many hops deep the impact reaches

Use this before refactoring shared modules, database layers, or auth logic.

### Scenario 8: Mapping Knowledge & Decisions

If your team keeps decision records, meeting notes, or retrospectives in markdown:

```bash
# Scan current project's docs
npx codesight --mode knowledge

# Scan an Obsidian vault
npx codesight --mode knowledge ~/vault

# Scan a specific docs folder
npx codesight --mode knowledge ./docs
```

This generates `.codesight/KNOWLEDGE.md` — a compact summary of your team's decisions, open questions, and key context. Your AI can read both `CODESIGHT.md` (what the code does) and `KNOWLEDGE.md` (why decisions were made).

---

## Understanding the Output

After running `npx codesight`, the `.codesight/` folder contains:

| File | What It Contains | When to Read |
|------|-----------------|--------------|
| `CODESIGHT.md` | Combined context map — everything in one file | Start of every AI session |
| `routes.md` | API routes with methods, params, and tags (auth, db, cache, etc.) | When working on API endpoints |
| `schema.md` | Database models with fields, types, keys, and relations | When working with data models |
| `components.md` | UI components with their props | When working on frontend |
| `libs.md` | Library exports with function signatures | When using internal libraries |
| `config.md` | Environment variables and config files | When setting up environments |
| `middleware.md` | Auth, rate limiting, CORS, validation, logging | When working on middleware |
| `graph.md` | Import dependency graph and hot files | When refactoring or assessing risk |
| `report.html` | Interactive visual dashboard | For onboarding or project overview |

### Wiki files (with `--wiki`)

| File | What It Contains | Tokens |
|------|-----------------|--------|
| `wiki/index.md` | Catalog of all articles | ~200 |
| `wiki/overview.md` | Architecture and subsystems | ~500 |
| `wiki/auth.md` | Auth routes, middleware, session flow | ~300 |
| `wiki/database.md` | All models, fields, relations | ~400 |
| `wiki/payments.md` | Payment routes, webhooks, billing | ~300 |
| `wiki/[domain].md` | Other domain-specific articles | ~200-400 |

**Token efficiency:** Instead of loading the full 5K token `CODESIGHT.md`, your AI reads `index.md` (~200 tokens) and then pulls only the relevant article for each question.

---

## MCP Server Setup

The MCP server is the most token-efficient way to use codesight. Your AI queries only what it needs.

### Available MCP Tools

| Tool | Purpose | Tokens |
|------|---------|--------|
| `codesight_get_wiki_index` | Wiki catalog — read at session start | ~200 |
| `codesight_get_wiki_article` | Read one wiki article by name | ~200-400 |
| `codesight_lint_wiki` | Health check for wiki quality | varies |
| `codesight_scan` | Full project scan | ~3K-5K |
| `codesight_get_summary` | Compact overview | ~500 |
| `codesight_get_routes` | Routes (filterable by prefix, tag, method) | varies |
| `codesight_get_schema` | Schema (filterable by model name) | varies |
| `codesight_get_blast_radius` | Impact analysis for a file | varies |
| `codesight_get_env` | Environment variables | varies |
| `codesight_get_hot_files` | Most imported files | varies |
| `codesight_get_events` | Background events (queues, pub/sub) | varies |
| `codesight_get_coverage` | Test coverage map | varies |
| `codesight_refresh` | Force re-scan (cached per session) | 0 |

### Setup for Each Tool

**Claude Code** — add `.mcp.json` to project root:
```json
{
  "mcpServers": {
    "codesight": {
      "command": "npx",
      "args": ["codesight", "--mcp"]
    }
  }
}
```

**Cursor** — add to Cursor MCP settings (same JSON format).

**Codex CLI** — add to `~/.codex/config.toml`:
```toml
[mcp_servers.codesight]
command = "npx"
args = ["codesight", "--mcp"]
startup_timeout_sec = 60
```

---

## Keeping Context Fresh

As your code changes, the context map becomes stale. Three options to keep it current:

### Option 1: Watch Mode (development)

Automatically re-scans when source files change:

```bash
npx codesight --watch

# With wiki auto-regeneration:
npx codesight --wiki --watch
```

### Option 2: Git Hook (per commit)

Regenerates context on every commit:

```bash
npx codesight --hook
```

### Option 3: CI Pipeline (per push)

Add to your GitHub Actions workflow:

```yaml
name: codesight
on: [push]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm install -g codesight && codesight
      - uses: actions/upload-artifact@v4
        with:
          name: codesight
          path: .codesight/
```

**Recommendation:** Use `--hook` for solo development, CI for team projects. Watch mode is best during active development sessions.

---

## Configuration

codesight works with zero config, but you can customize it.

### Config File

Create any of these (in order of precedence):

1. `codesight.config.ts`
2. `codesight.config.js` or `.mjs`
3. `codesight.config.json`
4. `"codesight"` field in `package.json`

### Example Configuration

```typescript
// codesight.config.ts
import type { CodesightConfig } from "codesight";

export default {
  // Disable detectors you don't need
  disableDetectors: ["components", "libs"],

  // Add custom route tags
  customTags: {
    billing: ["stripe", "payment", "invoice"],
    notifications: ["email", "sms", "push"],
  },

  // Limit scan depth
  maxDepth: 8,

  // Custom output directory
  outputDir: ".ai-context",

  // Additional ignore patterns
  ignorePatterns: ["**/generated/**", "**/vendor/**"],

  // Max output tokens (trims lower-importance items)
  maxTokens: 50000,
} satisfies CodesightConfig;
```

### Ignore File

Create `.codesightignore` (uses gitignore syntax):

```
node_modules/
dist/
.git/
*.generated.ts
vendor/
```

---

## Command Reference

| Command | Description |
|---------|-------------|
| `npx codesight` | Scan current directory, generate `.codesight/` |
| `npx codesight ./path` | Scan a specific directory |
| `npx codesight --wiki` | Generate wiki knowledge base |
| `npx codesight --init` | Generate AI config files for all tools |
| `npx codesight --open` | Open interactive HTML report in browser |
| `npx codesight --html` | Generate HTML report (without opening) |
| `npx codesight --mcp` | Start as MCP server (13 tools) |
| `npx codesight --blast <file>` | Show blast radius for a file |
| `npx codesight --profile <tool>` | Generate config for: `claude-code`, `cursor`, `codex`, `copilot`, `windsurf` |
| `npx codesight --watch` | Re-scan on file changes |
| `npx codesight --wiki --watch` | Re-scan + regenerate wiki on changes |
| `npx codesight --hook` | Install git pre-commit hook |
| `npx codesight --benchmark` | Show token savings breakdown |
| `npx codesight --json` | Output as JSON instead of markdown |
| `npx codesight --mode knowledge` | Map markdown knowledge base |
| `npx codesight --mode knowledge <path>` | Map Obsidian vault or docs folder |
| `npx codesight --max-tokens <n>` | Trim output to fit token budget |
| `npx codesight --since <ref>` | Show only routes from recent commits |
| `npx codesight -o <dir>` | Custom output directory |
| `npx codesight -d <n>` | Limit directory depth |

---

## Troubleshooting

### "No routes/schema detected"

- **Expected for some projects.** If your project doesn't have API routes or ORM models, those sections will be empty. codesight only reports what it finds.
- **Check your framework is supported.** See the [supported stacks](README.md#supported-stacks) list. If your framework isn't listed, codesight uses regex fallback which may not detect custom patterns.
- **Check file depth.** If routes/models are deeply nested, try increasing depth: `npx codesight -d 15`.

### "Scan is slow"

- **Large monorepos (10K+ files)** may take 1-3 seconds. This is normal.
- **Add ignore patterns** for generated code, vendor directories, or build output in `.codesightignore`.
- **Disable unused detectors** in your config to speed up scanning.

### "MCP server won't start"

- Ensure Node.js >= 18 is installed.
- For Codex, set `startup_timeout_sec = 60` — `npx` needs time to resolve the package on first run.
- For faster startup, install globally: `npm install -g codesight`, then use `"command": "codesight"` instead of `"command": "npx"`.

### "Wiki articles are empty or missing"

- Run `npx codesight --wiki` (not just `npx codesight`) to generate wiki articles.
- Wiki articles are generated from detected routes, schema, and middleware. If these are empty, wiki will be sparse.
- Use `codesight_lint_wiki` (MCP) to check for orphan articles or missing cross-links.

### "TypeScript AST not being used"

- AST parsing activates automatically when TypeScript is in your `node_modules/`.
- Check the output — it reports `AST: N routes, N models, N components` when using AST.
- If TypeScript is installed but not detected, ensure it's in the project being scanned (not a parent directory).

---

## Recommended Workflows

### Solo Developer

```bash
# One-time setup
npx codesight --init
npx codesight --wiki
npx codesight --hook   # auto-regenerate on commits

# Daily use: AI reads CLAUDE.md + wiki automatically
```

### Team Project

```bash
# One-time setup
npx codesight --init
npx codesight --wiki

# Add to CI (see Keeping Context Fresh section)
# Commit .codesight/ to git so everyone benefits

# Onboarding: new members run
npx codesight --open   # visual project overview
```

### Large Monorepo

```bash
# Scan specific workspace
npx codesight ./packages/api

# Or scan everything with token budget
npx codesight --max-tokens 50000

# Use MCP for targeted queries (most efficient)
```
