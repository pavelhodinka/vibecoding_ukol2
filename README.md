# Frontend Quality Agent

Standalone Claude Code configuration for a frontend quality review workflow. It demonstrates the complex pattern:

```text
skill -> parallel subagents -> synthesized report
```

It does not use plugins or marketplace.

## What It Does

The `frontend-quality-review` skill reviews a frontend project or running URL from four angles:

- visual layout quality
- responsive behavior
- accessibility
- implementation quality

The skill asks Claude Code to launch four specialized subagents, collect their findings, and synthesize a single actionable report.

## Structure

```text
frontend-quality-agent/
  .mcp.json
  .claude/
    CLAUDE.md
    settings.json
    skills/
      frontend-quality-review/SKILL.md
    agents/
      visual-layout-reviewer.md
      responsive-reviewer.md
      accessibility-reviewer.md
      implementation-reviewer.md
```

## MCP Server

This project configures Playwright MCP in `.mcp.json`:

```json
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest", "--isolated"]
    }
  }
}
```

Use it to inspect rendered pages, take screenshots, and compare desktop/tablet/mobile layouts. If Playwright MCP is not available, the agents fall back to static code review.

## How to Try It

From this directory, start Claude Code:

```bash
claude
```

Then use one of these prompts:

```text
Review the frontend at http://localhost:3000 and create a frontend quality report.
```

```text
Review this frontend project and create a frontend quality report. Use screenshots if possible.
```

For a local app, start the dev server separately before asking for a rendered-page review.

## Expected Output

The final answer should use this shape:

```markdown
# Frontend Quality Report

## Summary
## Critical Issues
## Visual Layout
## Responsiveness
## Accessibility
## Implementation Notes
## Recommended Fix Order
## Evidence
```

Agents are review-only by default. They should not edit application code unless the user explicitly asks for fixes after the report.
