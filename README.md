# Agentic Coding Workflow — The PIV Loop

A portable AI layer for Claude Code that implements the **PIV Loop** (Plan → Implement → Validate) for reliable, repeatable AI-assisted development.

Drop the `.claude/` folder into any project and start building production-grade software with AI coding agents.

---

## The Problem

Most developers use AI coding agents like this: paste a prompt, get code, fix what's broken, repeat. It works for small things but falls apart on anything complex — the agent loses context, makes assumptions, and you spend more time debugging AI output than you would have spent writing it yourself.

## The Solution: The AI Layer + PIV Loop

Every codebase has two layers:

1. **The code** — your application
2. **The AI layer** — all the context that tells your coding agent how to work in your repo

This repo packages the AI layer as a set of reusable commands, skills, and templates that implement a structured workflow.

---

## How It Works

### The AI Layer (`.claude/` folder)

| Component | What It Does |
|-----------|-------------|
| **CLAUDE.md** (global rules) | Always loaded. Tech stack, patterns, testing standards. Keep it tight. |
| **On-demand context** | Docs, style guides, API references. Loaded only when relevant. |
| **Commands** | Reusable slash-command workflows: `/prime`, `/plan`, `/implement`, etc. |
| **Skills** | Packaged capabilities like browser automation for E2E testing. |

The whole thing is version-controlled. Check it into git, review in PRs, share with your team. AI improvements work exactly like code improvements.

### The PIV Loop

```
┌──────────┐     ┌──────────────┐     ┌──────────────┐
│   PLAN   │────▶│  IMPLEMENT   │────▶│   VALIDATE   │
│          │     │              │     │              │
│ /prime   │     │ Context      │     │ 5-layer      │
│ /plan    │     │ reset +      │     │ pyramid      │
│          │     │ /implement   │     │              │
└──────────┘     └──────────────┘     └──────┬───────┘
     ▲                                       │
     └───────────── iterate ─────────────────┘
```

**Plan**: `/prime` loads context (codebase tree, git log, Jira ticket). `/plan` produces a structured implementation plan with validation baked in. Subagents handle research in parallel — they get their own context windows, so you get massive exploration for a short summary.

**Implement**: Context reset. Fresh window. `/implement` executes the plan. The plan IS the context. A focused agent with a clean plan outperforms a cluttered agent with full conversation history every time.

**Validate**: A 5-layer pyramid:

```
        ┌─────────────────────┐
        │   Manual testing    │  ← You
        ├─────────────────────┤
        │    Code review      │  ← You + AI
        ├─────────────────────┤
        │   E2E / Integration │  ← Agent
        ├─────────────────────┤
        │     Unit tests      │  ← Agent
        ├─────────────────────┤
        │ Type check + Lint   │  ← Agent
        └─────────────────────┘
```

The goal: push the automation line as far down as possible.

---

## What's Inside

```
.claude/
├── CLAUDE-template.md              # Starter template for CLAUDE.md
├── commands/
│   ├── prime.md                    # Load full project context
│   ├── prime-server.md             # Prime backend context only
│   ├── prime-client.md             # Prime frontend context only
│   ├── prime-endpoint.md           # Prime for building new endpoints
│   ├── prime-components.md         # Prime for building UI components
│   ├── create-prd.md               # Generate PRD from conversation
│   ├── prd-interactive.md          # Step-by-step PRD with questions
│   ├── create-rules.md             # Generate CLAUDE.md from codebase
│   ├── create-stories.md           # PRD → Jira stories via MCP
│   ├── plan.md                     # Create implementation plan
│   ├── plan-feature.md             # Detailed feature planning
│   ├── implement.md                # Execute plan with validation loops
│   ├── execute.md                  # Run implementation tasks
│   ├── validate.md                 # Run lint + type check + tests
│   ├── review.md                   # Code review for PRs/files
│   ├── security-review.md          # Security-focused code review
│   ├── commit.md                   # Commit with descriptive messages
│   └── install.md                  # Install deps and start dev server
└── skills/
    └── agent-browser/
        └── SKILL.md                # Browser automation for E2E testing

.agents/
├── PRDs/                           # Generated PRDs land here
├── plans/                          # Implementation plans
├── stories/                        # Jira story manifests
├── reports/                        # Implementation reports
└── reviews/                        # Code review reports
```

### Command Reference

| Command | Purpose |
|---------|---------|
| `/prime` | Load codebase + external context for planning |
| `/prime-server` | Prime backend/server context |
| `/prime-client` | Prime frontend/client context |
| `/prime-endpoint` | Learn how endpoints are built in this codebase |
| `/prime-components` | Learn component patterns in this codebase |
| `/create-prd` | Generate a PRD from a brain dump |
| `/prd-interactive` | Step-by-step PRD with product manager questions |
| `/create-rules` | Generate or update CLAUDE.md for your codebase |
| `/create-stories` | Convert PRD into Jira stories (with Atlassian MCP) |
| `/plan` | Produce a detailed implementation plan |
| `/plan-feature` | Detailed feature-level planning |
| `/implement` | Execute a plan in a fresh context window |
| `/validate` | Run lint + type check + tests, report failures |
| `/review` | Code review for PRs, files, or folders |
| `/security-review` | Security-focused review |
| `/commit` | Commit with descriptive messages |

---

## Setup — Drop Into Any Project

1. **Copy `.claude/` and `.agents/` into your repo**

2. **Generate your CLAUDE.md**:
   ```
   /create-rules
   ```
   This analyzes your codebase and generates a tailored `CLAUDE.md` with your tech stack, patterns, and conventions.

3. **Start building**:
   ```
   /prime              # Load context
   /create-prd         # Brain dump → structured PRD
   /plan               # PRD → implementation plan
   /implement          # Plan → working code
   /validate           # Verify everything passes
   ```

4. **(Optional) Wire up Jira**: Add `.mcp.json` with Atlassian MCP to use `/create-stories` for automatic Jira issue creation from PRDs.

---

## The Four Golden Rules

1. **Context is king** — Reset between planning and implementation. Subagents for research only. On-demand context over a bloated CLAUDE.md.

2. **Command-ify everything** — If you type it twice, make it a command. Reusable, shareable, evolvable.

3. **Git log is memory** — Commit frequently and descriptively. Your agent reads this history every time it primes.

4. **System evolution** — Every bug your agent makes is a chance to improve the AI layer. The system compounds over time.

---

## Credits

This workflow is based on [Cole Medin's agentic coding framework](https://www.youtube.com/watch?v=goOZSXmrYQ4). Commands adapted from his [link-in-bio-page-builder](https://github.com/coleam00/link-in-bio-page-builder) and [AI transformation workshop](https://github.com/coleam00/ai-transformation-workshop) repos.

---

## License

MIT
