# Repo foundation and values doc: short design

Status: approved by Christina, 2026-12-21.

## Intent
A central, open-source home for Lunaciro's values, development philosophy, developer setup, security checklists, design/branding assets, and shared AI resources. Built slowly, one slice at a time.

## Goals
- Slice 1: `README.md` with a table of contents, and `docs/values.md`.
- A structure that grows without reshuffling.

## Non-goals
- No site generator or tooling. Plain Markdown.
- No gitleaks/pre-commit config, checklists, skills, or brand assets in slice 1.
- No license chosen yet (open decision: MIT, Apache-2.0, AGPL, etc.).

## Anti-goals
- Generic values boilerplate. Wording stays close to what Christina said; any stretch is flagged for her to cut.

## Values source (Christina's words)
1. Builders and makers who love building software and sharing it with the world.
2. 20+ years of combined experience building and maintaining commercial software.
3. We use AI but are not vibe coders: strong security and review posture from day 1.
4. Open source.
5. No money grabs, no tracking on anything aimed at children, very privacy aware, security first.

## Approaches
Considered: (a) README only, (b) README plus values doc and full empty folder skeleton, (c) README plus values doc, folders added as they gain content. Chose (c): no empty placeholder directories, and structure is documented in the README.

## Planned structure (created as content arrives)
```
docs/        values, philosophy, developer-setup, ai-usage
security/    checklists
setup/       gitleaks, pre-commit, CI snippets
skills/      shared Claude skills, one folder per skill
design/      branding guides and assets (logos, etc.)
```

## Builder's calls
- Uncommitted until Christina says to commit.
- README lists future sections as "coming soon" and carries a license TODO.
- Slice 2 is likely gitleaks setup.
