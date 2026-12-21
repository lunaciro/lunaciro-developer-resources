# Repo Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a README with a table of contents and a first `docs/values.md` for Lunaciro.

**Architecture:** Plain Markdown only. No empty placeholder folders. The README documents the planned structure.

**Tech Stack:** Markdown.

**Spec:** `docs/superpowers/specs/2026-12-21-repo-foundation-design.md`

## Global Constraints
- Plain Markdown, no site generator or tooling.
- Values wording stays close to Christina's five points; flag any stretch for her to cut.
- No license chosen; leave a TODO.
- Do not commit until Christina says so.
- Planned folders (created later, not now): `docs/`, `security/`, `setup/`, `skills/`, `design/`.

## Review Focus
- A reader skimming only the README should learn what the repo is and which sections are not written yet.
- Values must not overclaim (e.g. "never collects any data" when Christina said "no tracking on anything aimed at children").
- No placeholder text left in the values doc itself.

---

### Task 1: README and values doc

**Files:**
- Modify: `README.md`
- Create: `docs/values.md`

**Interfaces:**
- Produces: `docs/values.md` is linked from the README table of contents.

- [ ] **Step 1: Write `docs/values.md`** with a short intro and one section per point, titled: "We are builders and makers", "Experience", "AI, with a strong review and security posture", "Open source", "No money grabs, privacy, and children". Content from the spec's five points only. The children's section says no tracking on anything aimed at children, and "very privacy aware" generally. Add a short "How these show up" line per section pointing at future docs by name, without links.
- [ ] **Step 2: Rewrite `README.md`** with: one-paragraph purpose, a table of contents (values linked; philosophy, developer setup, AI usage, security checklists, setup configs, shared skills, design/branding marked "coming soon"), the planned folder tree from the spec, and a `License: TODO (open source, license not yet chosen)` line.
- [ ] **Step 3: Verify.** Run `grep -rniE "TODO|TBD|lorem" docs/values.md` and expect no output. Run `grep -n "docs/values.md" README.md` and expect one link. Confirm the README's only TODO is the license line.
- [ ] **Step 4: Show Christina both files for review.** Do not commit.
