# Ralph - Autonomous Agent Template

Ralph is a template and methodology for autonomous AI agents that iteratively implement features from a Product Requirements Document (PRD). Named after Ralph Wiggum from The Simpsons, this system enables AI agents to work independently on software projects by breaking down work into discrete user stories and completing them one at a time.

## Overview

Ralph provides a structured approach to autonomous software development:

1. **Define requirements** in a structured `prd.json` file
2. **Run the agent loop** using `ralph.sh`
3. **Agent implements** one user story per iteration
4. **Quality gates** ensure each iteration passes tests before committing
5. **Progress tracking** maintains context across iterations
6. **Pattern learning** improves efficiency over time

## Template Structure

```
ralph-template/
├── CLAUDE.md          # Agent instructions (the "brain" of Ralph)
├── ralph.sh           # Agent loop runner script
├── README.md          # This file
├── prd.json           # (Created via /ralph skill) Product requirements
├── progress.txt       # (Created by agent) Execution log
├── tasks/             # (Created via /prd skill) Markdown PRDs
└── archive/           # (Created by agent) Previous run archives
```

When you use the `/prd` skill, it creates `tasks/prd-[feature-name].md`. Then `/ralph` converts this to `prd.json` at the project root.

## Prerequisites

### Install Ralph Skills (Claude Code)

```bash
# In Claude Code, install the ralph skills from marketplace
/plugin marketplace add snarktank/ralph
```

This provides two skills:
- `/prd` - Generate Product Requirements Documents interactively
- `/ralph` - Convert markdown PRDs to prd.json format

## Quick Start

### 1. Copy Template to Your Project

```bash
# Copy template files to your project root
cp ralph-template/CLAUDE.md your-project/
cp ralph-template/ralph.sh your-project/
chmod +x your-project/ralph.sh
```

### 2. Create Your PRD

**Option A: Interactive PRD Generation (Recommended)**

```bash
cd your-project
claude --print
```

Then in Claude Code:
```
/prd

# Describe your feature when prompted
# Answer clarifying questions
# PRD will be saved to tasks/prd-[feature-name].md
```

**Option B: Convert Markdown PRD to JSON**

If you have a markdown PRD:
```
/ralph

# Converts tasks/prd-[feature-name].md to prd.json
```

**Option C: Manual JSON**

Create a `prd.json` file directly:

```json
{
  "title": "My Feature",
  "description": "What this feature does",
  "branchName": "ralph/my-feature",
  "userStories": [
    {
      "id": "US001",
      "title": "First story",
      "description": "Detailed requirements",
      "priority": 1,
      "passes": false
    }
  ]
}
```

### 3. Run Ralph

```bash
cd your-project
./ralph.sh --tool claude 10  # Run up to 10 iterations
```

**Tool Options:**
- `--tool claude` - Use Claude Code CLI (recommended)
- `--tool amp` - Use Anthropic's internal amp tool

**Max Iterations:**
- Second argument sets maximum iterations (default: 10)
- Agent stops early if all stories complete

## How It Works

### Agent Workflow (Per Iteration)

Each iteration, the agent:

1. **Reads context**
   - `prd.json` for requirements
   - `progress.txt` for previous learnings
   - Codebase Patterns section for consolidated knowledge

2. **Selects work**
   - Finds highest priority story where `passes: false`
   - Focuses on ONE story only

3. **Implements**
   - Makes minimal, focused changes
   - Follows existing code patterns
   - Avoids over-engineering

4. **Quality checks**
   - Runs typecheck, lint, tests (project-specific)
   - Only proceeds if all checks pass

5. **Records progress**
   - Commits with: `feat: [Story ID] - [Story Title]`
   - Updates `passes: true` in prd.json
   - Appends to progress.txt with learnings

6. **Continues or completes**
   - If stories remain, next iteration runs
   - If all complete, outputs `<promise>COMPLETE</promise>`

### Progress Tracking

The `progress.txt` file serves dual purposes:

**1. Execution Log** - Appended after each story:
```
## 2024-01-15 14:30 - US001
- What was implemented
- Files changed
- **Learnings for future iterations:**
  - Patterns discovered
  - Gotchas encountered
  - Useful context
---
```

**2. Pattern Library** - Top of file consolidates reusable knowledge:
```
## Codebase Patterns
- Use `sql<number>` template for aggregations
- Always use `IF NOT EXISTS` for migrations
- Export types from actions.ts for UI components
```

This creates a feedback loop where each iteration gets smarter.

### CLAUDE.md Files

The agent can update CLAUDE.md files in directories it modifies to preserve learnings:

**When to update:**
- You discover API patterns specific to a module
- You find non-obvious dependencies
- You learn about required configuration
- You identify testing requirements

**What NOT to include:**
- Story-specific implementation details
- Temporary debugging notes
- Information already in progress.txt

## Key Features

### Autonomous Operation

Ralph runs without human intervention:
- `ralph.sh` loops until completion or max iterations
- Agent makes decisions independently
- Only stops if all stories pass or max iterations reached

### Quality Gates

Every commit must pass checks:
- Prevents broken code from being committed
- Maintains CI/CD pipeline health
- Enforces project standards

### Branch Management

Each PRD specifies a `branchName`:
- Agent creates/switches to branch automatically
- Previous runs archived when branch changes
- Keeps main/master clean

### Incremental Progress

One story at a time approach:
- Reduces complexity per iteration
- Makes debugging easier
- Provides clear progress milestones

### Knowledge Accumulation

Learnings compound over iterations:
- Codebase Patterns section grows
- CLAUDE.md files capture module-specific knowledge
- Future iterations avoid past mistakes

## Best Practices

### Writing Good PRDs

**Clear user stories:**
```json
{
  "id": "US001",
  "title": "Add user login",
  "description": "Create login form that authenticates against /api/auth endpoint. Show error message on failure. Redirect to /dashboard on success.",
  "priority": 1,
  "passes": false
}
```

**Priority ordering:**
- Lower numbers = higher priority
- Agent always picks lowest priority number where passes: false
- Order stories by dependency (implement foundation first)

**Scope appropriately:**
- Each story should be completable in one context window (one iteration)
- Too large = agent struggles or skips checks
- Too small = overhead of iteration exceeds value
- **Good examples:** "Add database column for user role", "Create login form component", "Implement logout endpoint"
- **Too large:** "Build entire authentication system", "Create complete dashboard"
- Rule of thumb: If it touches more than 3-5 files, consider splitting

### Project Setup

**Ensure fast tests:**
- Ralph runs tests every iteration
- Slow tests = slow progress
- Consider test subsets for rapid iteration

**Configure quality checks:**
- Ralph respects your existing tooling
- Make sure `npm test` or equivalent works
- Configure linters/typecheckers as needed

**Initialize progress.txt:**
- Can pre-populate Codebase Patterns section
- Give agent head start on project conventions
- Document any non-obvious requirements upfront

### Monitoring Ralph

**Check progress between runs:**
```bash
tail -f progress.txt  # Watch in real-time
git log --oneline     # See what's been committed
```

**Intervene if needed:**
- Can manually fix issues between iterations
- Agent will read changes and continue
- Update prd.json if requirements change

## Advanced Usage

### Multi-Feature Development

Run multiple PRDs sequentially:
```bash
# Feature 1
./ralph.sh --tool claude 10

# Feature 2 (auto-archives Feature 1)
# Update prd.json with new branchName
./ralph.sh --tool claude 10
```

Archives are stored in `archive/YYYY-MM-DD-branch-name/`

### Custom Quality Checks

Edit CLAUDE.md step 6 to customize:
```markdown
6. Run quality checks (e.g., typecheck, lint, test - use whatever your project requires)
```

Agent will adapt to your project's tooling.

### Browser Testing

If you have browser automation tools (e.g., via MCP):
- Agent will test UI changes automatically
- Takes screenshots for progress log
- Validates visual changes

## Limitations

**What Ralph does well:**
- Implementing well-defined features
- Following existing patterns
- Incremental, test-driven development
- Working within established codebases

**What Ralph struggles with:**
- Extremely vague requirements
- Architectural decisions without guidance
- Debugging complex, intermittent issues
- Tasks requiring external human input

**Mitigations:**
- Write detailed user stories
- Pre-populate Codebase Patterns
- Break large features into small stories
- Review and adjust between runs

## Troubleshooting

**Agent keeps failing on same story:**
- Check progress.txt for error patterns
- Story might be too large - split it up
- Tests might be flaky - fix them first
- Requirements might be unclear - add detail

**Agent skips quality checks:**
- Verify checks work manually first
- Check CLAUDE.md has correct commands
- Ensure all dependencies installed

**Progress.txt gets too large:**
- Archive old content manually
- Keep Codebase Patterns section
- Start fresh with key learnings only

**Agent makes unexpected changes:**
- Review user story descriptions
- Add constraints to PRD
- Update Codebase Patterns with conventions
- Add CLAUDE.md files to guide behavior

## Example Workflow

### Complete Feature Implementation

```bash
# 1. Install ralph skills (one time)
/plugin marketplace add snarktank/ralph

# 2. Copy template to your project
cp ralph-template/* your-project/
chmod +x your-project/ralph.sh

# 3. Generate PRD interactively
cd your-project
claude --print
> /prd
# Describe: "Add user authentication with login/logout"
# Answer clarifying questions about auth method, storage, etc.
# PRD saved to tasks/prd-user-authentication.md

# 4. Convert to JSON
> /ralph
# Converts markdown PRD to prd.json with user stories

# 5. Run autonomous agent
./ralph.sh --tool claude 10

# Agent iterates:
# - Reads prd.json and progress.txt
# - Implements US001: Create login form
# - Runs tests, commits if passing
# - Updates prd.json: US001 passes = true
# - Implements US002: Add logout endpoint
# - Continues until all stories complete or max iterations

# 6. Review results
git log --oneline  # See all commits
cat progress.txt   # Read learnings
```

### Monitoring Progress

```bash
# Watch agent work in real-time
tail -f progress.txt

# Check which stories are complete
cat prd.json | jq '.userStories[] | select(.passes == false)'

# See agent's learnings
grep -A 5 "Codebase Patterns" progress.txt
```

## Contributing

This template is designed to be forked and customized:

1. Fork ralph-template to your needs
2. Customize CLAUDE.md for your workflow
3. Adjust ralph.sh for your tooling
4. Share improvements back

The ralph skills (`/prd` and `/ralph`) are maintained at: https://github.com/snarktank/ralph

Contributions to the skills themselves should be made to that repository.

## License

MIT - Feel free to use in your projects.

## Philosophy

Ralph embodies a simple principle: **autonomous agents work best when given clear goals, tight feedback loops, and the ability to learn from experience.**

By combining structured requirements (PRD), incremental progress (one story at a time), quality gates (tests must pass), and knowledge accumulation (progress.txt + CLAUDE.md), Ralph creates a sustainable autonomous development workflow.

It's not about replacing developers - it's about augmenting them with a tireless pair programmer who never forgets what it learned.

---

**Named after Ralph Wiggum because:** Like Ralph, this agent is simple, persistent, and occasionally brilliant in unexpected ways. "I'm helping!" - Ralph Wiggum
