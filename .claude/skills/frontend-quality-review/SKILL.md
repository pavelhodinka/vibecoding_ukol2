---
name: frontend-quality-review
description: Use when the user asks to review a frontend, website, UI, page, app screen, responsive behavior, accessibility, visual quality, layout quality, or frontend implementation quality. This skill coordinates visual, responsive, accessibility, and implementation subagents and synthesizes one frontend quality report.
---

# Frontend Quality Review

Review a frontend project or running URL by coordinating specialized subagents.

## Workflow

### 1. Establish the Target

Identify whether the user provided:

- a URL such as `http://localhost:3000`
- a local frontend project path
- both a URL and source path

If a URL is available, use Playwright MCP for rendered evidence. If no URL is available, continue with source-only review and clearly mark rendered checks as not performed.

For URL checks, inspect these viewports unless the user specifies otherwise:

- desktop: `1440x900`
- tablet: `768x1024`
- mobile: `390x844`

### 2. Collect Shared Context

Before launching subagents, gather only lightweight context:

- app framework and package manager
- relevant source directories such as `src/`, `app/`, `pages/`, `components/`
- styling system: CSS modules, Tailwind, styled-components, plain CSS, etc.
- available URL and viewport list
- screenshots or Playwright observations, if available

Avoid dependency folders, build output, secrets, and generated artifacts.

### 3. Launch Subagents in Parallel

Launch these four agents in one delegation step:

- `visual-layout-reviewer`
- `responsive-reviewer`
- `accessibility-reviewer`
- `implementation-reviewer`

Pass each agent:

- target URL, if any
- project path, if any
- detected framework and styling system
- viewport list
- any screenshot paths or Playwright observations

Tell all agents they are review-only and must not edit files.

### 4. Synthesize Findings

Combine the returned findings into one report. Deduplicate overlap and prioritize by user impact.

Use severity labels:

- **Critical**: blocks use, major accessibility failure, broken mobile layout
- **High**: strong usability or trust issue
- **Medium**: meaningful quality issue
- **Low**: polish or maintainability concern

### 5. Output Format

Use this exact structure:

```markdown
# Frontend Quality Report

## Summary
[2-4 sentences]

## Critical Issues
- **Severity** Area — finding, evidence, recommendation

## Visual Layout
- ...

## Responsiveness
- ...

## Accessibility
- ...

## Implementation Notes
- ...

## Recommended Fix Order
1. ...
2. ...
3. ...

## Evidence
- URL:
- Viewports:
- Screenshots:
- Files inspected:
- Rendered review performed: yes/no
```

If no issues are found in a section, write `No major issues found.`.

## Rules

- Do not change code during the review.
- Prefer concrete evidence over generic advice.
- Do not invent screenshots, files, or line numbers.
- If Playwright MCP is unavailable, state the limitation and continue with static review.
- Do not use plugins or marketplace.
