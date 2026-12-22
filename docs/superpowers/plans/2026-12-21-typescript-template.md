# lunaciro-typescript-template and New-Repo Guide Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a local `lunaciro-typescript-template` repo (bare TypeScript, hooks, CI, security config) and a `docs/new-repo-setup.md` guide in this repo that matches it.

**Architecture:** The template repo owns all working config; this repo owns the guide and links to template files instead of copying them. Hooks are thin (lefthook calls `pnpm` scripts); CI is the enforcement layer. Config files are written so shared packages could be extracted later.

**Tech Stack:** pnpm, Node (pinned), TypeScript (strict, ESM), ESLint flat config + typescript-eslint, Prettier, Vitest, lefthook, gitleaks, GitHub Actions (SHA-pinned), CodeQL, Dependabot, Snyk.

**Spec:** `docs/superpowers/specs/2026-12-21-typescript-template-design.md`

## Global Constraints

- Template location: `/Users/christinabranson/src/lunaciro-typescript-template` (sibling of this repo; builder's call). Remote name when created: `lunaciro/lunaciro-typescript-template`, public. Do NOT create the GitHub repo or push.
- No framework, bundler, UI code, monorepo/workspace, or shared config packages.
- pnpm pinned via `packageManager`; Node pinned in `.nvmrc` and `engines`; `.npmrc` has `engine-strict=true`; ESM; strict tsconfig with `forceConsistentCasingInFileNames`.
- Hooks: lefthook, POSIX `sh` only; each hook calls a `pnpm` script. pre-commit: gitleaks on staged + lint/format on staged files. pre-push: typecheck + tests.
- CI: every `uses:` pinned by full commit SHA (with `# vX.Y.Z` comment); every workflow sets least-privilege `permissions:`; runs on Ubuntu; Snyk step gated on `SNYK_TOKEN` so CI passes without it; Snyk runs on PRs and `main` only.
- Template LICENSE is MIT-0; template does not stamp a license onto generated projects.
- LF line endings enforced (`.gitattributes`, `.editorconfig`).
- Guide: checklist style, each item with its why; rulesets preferred over classic branch protection if still current; signed commits **required** on `main`; SSH signing setup for macOS and Linux; Snyk free-tier limits stated only after checking snyk.io/pricing.
- Commits: local commits in the new template repo only after Christina authorizes them at execution start. This repo's changes stay uncommitted unless she says otherwise. Nothing is pushed.

## Review Focus

1. Fresh clone on a machine without gitleaks or lefthook: `pnpm install` and the hooks must fail with a clear install message, not a cryptic error (Task 3).
2. Import with wrong filename casing (`./Button` for `button.ts`): must fail typecheck and lint even on case-insensitive macOS (Task 2).
3. CI with no `SNYK_TOKEN` secret and on a fork PR: must pass, with the Snyk step skipped (Task 4).
4. Commit with nothing staged, or only non-TS files staged: pre-commit must not error (Task 3).
5. Wrong Node or pnpm version: install must fail loudly via `engine-strict`/`packageManager`, and CI must use the same pinned versions (Tasks 1, 4).

---

### Task 1: Template scaffold (pnpm, TypeScript, Vitest)

**Files:**
- Create (in `/Users/christinabranson/src/lunaciro-typescript-template/`): `package.json`, `pnpm-lock.yaml` (generated), `.nvmrc`, `.npmrc`, `tsconfig.base.json`, `tsconfig.json`, `vitest.config.ts`, `src/index.ts`, `src/index.test.ts`, `.gitignore`, `.editorconfig`, `.gitattributes`

**Interfaces:**
- Produces: `package.json` scripts `typecheck`, `test`, `test:coverage`, `build` (tsc), and `lint`, `lint:staged`, `format`, `format:check` (stubs wired in Task 2). `src/index.ts` exports `greet(name: string): string`.

- [ ] **Step 1:** `git init` the directory (default branch `main`); create `.nvmrc` with the current Node LTS and matching `engines.node` range; set `packageManager` to the current pnpm via `corepack`; `.npmrc` contains `engine-strict=true`.
- [ ] **Step 2: Write failing test** `src/index.test.ts`: `greet("Luna")` returns `"Hello, Luna!"`; `greet("")` returns `"Hello, world!"`.
- [ ] **Step 3: Run** `pnpm test` → Expected: FAIL (module not found).
- [ ] **Step 4: Implement** `greet(name: string): string` in `src/index.ts`. `tsconfig.base.json` holds strict options (`strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `forceConsistentCasingInFileNames`, `verbatimModuleSyntax`, ESM/NodeNext); `tsconfig.json` extends it and sets `include`.
- [ ] **Step 5: Run** `pnpm install && pnpm typecheck && pnpm test` → Expected: all PASS.
- [ ] **Step 6: Verify engine-strict (Review Focus 5):** run `pnpm install` under a deliberately wrong Node (e.g. `npx -y node@<old> $(which pnpm) install`, or temporarily edit `engines`) → Expected: install fails with an engines error. Revert the edit.
- [ ] **Step 7: Commit** `chore: scaffold TypeScript project`.

### Task 2: ESLint, Prettier, casing safety

**Files:**
- Create: `eslint.config.js`, `.prettierrc.json`, `.prettierignore`, `src/__fixtures__/` (temp, removed after test)
- Modify: `package.json`

**Interfaces:**
- Consumes: Task 1 scripts and `src/index.ts`.
- Produces: scripts `lint` (`eslint .`), `lint:staged` (`eslint --no-warn-ignored` on files passed as args), `format`, `format:check`.

- [ ] **Step 1: Write failing check:** create `src/casing.test.ts` importing `./Index.js` (wrong case for `index.ts`). Run `pnpm typecheck` and `pnpm lint` → Expected: both FAIL (TS casing error; `import-x/no-unresolved` or equivalent with case sensitivity on). If lint passes on macOS, add the rule/plugin until it fails.
- [ ] **Step 2: Implement** flat config: typescript-eslint `recommendedTypeChecked` + `stylisticTypeChecked`, a case-sensitive unresolved-import rule, `eslint-config-prettier` last, ignores for `dist/`, `coverage/`. Prettier config minimal (`singleQuote`, `trailingComma: all`).
- [ ] **Step 3: Run** `pnpm lint && pnpm format:check` on the clean tree (casing fixture removed) → Expected: PASS. With the fixture present → FAIL. Delete the fixture.
- [ ] **Step 4: Commit** `chore: add eslint and prettier`.

### Task 3: Hooks and secret scanning

**Files:**
- Create: `lefthook.yml`, `.gitleaks.toml`, `scripts/check-tools.sh`
- Modify: `package.json` (`prepare` script installs lefthook; `check:tools` script)

**Interfaces:**
- Consumes: Task 2 `lint:staged`, `format`, `typecheck`, `test`.
- Produces: pre-commit and pre-push hooks; `.gitleaks.toml` extending the default ruleset with an allowlist stub (referenced by CI in Task 4).

- [ ] **Step 1: Write failing test:** in a scratch copy, stage a file containing a fake AWS-style key (`AKIA` + 16 chars). Run `git commit` → Expected before implementation: commit succeeds (no hook).
- [ ] **Step 2: Implement** `lefthook.yml`: pre-commit `gitleaks` (`protect --staged`, uses repo config) plus lint/format with `glob` filters and `{staged_files}`; pre-push runs `pnpm typecheck` and `pnpm test`. `scripts/check-tools.sh` (POSIX sh) exits non-zero with install instructions for macOS (brew) and Linux when `gitleaks` is missing; hooks call it first (Review Focus 1).
- [ ] **Step 3: Verify:** the fake-key commit is now blocked; removing the key lets the commit pass; a commit with nothing staged or only `.md` staged does not error (Review Focus 4); with `gitleaks` temporarily off `PATH`, the commit fails with the install message (Review Focus 1).
- [ ] **Step 4: Commit** `chore: add lefthook and gitleaks`.

### Task 4: CI workflows and Dependabot

**Files:**
- Create: `.github/workflows/ci.yml`, `.github/workflows/security.yml`, `.github/dependabot.yml`

**Interfaces:**
- Produces: job ids used verbatim by the guide's required-status-checks step: `ci / check` (typecheck, lint, format:check, test), `security / gitleaks`, `security / codeql`, `security / dependency-review` (PRs only), `security / audit`, `security / snyk`.

- [ ] **Step 1:** Resolve current SHAs for each action (checkout, setup-node, pnpm/action-setup, gitleaks-action or a direct gitleaks binary step, codeql-action, dependency-review-action, snyk/actions) with `gh api repos/<owner>/<repo>/commits/<tag> --jq .sha`; write them with a `# vX.Y.Z` comment.
- [ ] **Step 2: Implement** workflows: `permissions: contents: read` default, extra scopes only per job (`security-events: write` for CodeQL); Node and pnpm versions read from `.nvmrc` / `packageManager`; `pnpm install --frozen-lockfile`; `ci` runs on `pull_request` and `push` to `main`; `snyk` job has `if:` guarding on the secret being present and runs on PR and `main` only.
- [ ] **Step 3: Write Dependabot config:** `npm` and `github-actions`, weekly, grouped.
- [ ] **Step 4: Verify:** run `actionlint` → Expected: no errors. Run a grep that fails if any `uses:` line lacks a 40-hex SHA → Expected: no matches. Read the workflows to confirm the Snyk job is skipped when `SNYK_TOKEN` is empty and on fork PRs (Review Focus 3). Run `act` or the equivalent commands locally for the `check` job if practical.
- [ ] **Step 5: Commit** `ci: add CI, security workflows, dependabot`.

### Task 5: Repo hygiene, docs, license

**Files:**
- Create: `LICENSE` (MIT-0), `README.md`, `SECURITY.md`, `.github/CODEOWNERS`, `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/ISSUE_TEMPLATE/feature_request.md`, `CLAUDE.md`, `AGENTS.md` (pointer to `CLAUDE.md` or a duplicate-free equivalent)

**Interfaces:**
- Consumes: job ids from Task 4.
- Produces: README "Use this template" steps ending with a link to `docs/new-repo-setup.md` in `lunaciro/lunaciro-developer-resources`, including a "choose a license" step.

- [ ] **Step 1:** Write the files. `CODEOWNERS` assigns `@lunaciro`-owned paths to Christina's GitHub handle (ask or use a clearly marked placeholder). `SECURITY.md` points to private vulnerability reporting. `CLAUDE.md` is minimal: commands, review posture (a human signs off), no secrets in prompts.
- [ ] **Step 2: Verify:** a markdown link check over all new `.md` files; `grep -ri "TODO\|TBD"` reports only intentional placeholders, each listed in the README.
- [ ] **Step 3: Commit** `docs: add readme, security policy, templates, license`.

### Task 6: New-repo setup guide

**Files:**
- Create: `docs/new-repo-setup.md` (this repo)

**Interfaces:**
- Consumes: template file and job names from Tasks 1-5.

- [ ] **Step 1:** Re-check current docs for: GitHub rulesets (required status checks, require signed commits, block force push), Actions settings, secret scanning push protection, private vulnerability reporting, SSH commit signing, and [Snyk pricing](https://snyk.io/pricing/) and import flow. Where GitHub UI path or limits differ from the spec, follow current docs and note it.
- [ ] **Step 2:** Write the guide with the nine sections in the spec (create from template; general settings; ruleset for `main` with signed commits required; security settings; Actions settings; Snyk; local setup for macOS and Linux; adding a framework; done-checklist) plus the commit-signing subsection (3a). Required status check names must match Task 4 job ids exactly. Include `gh` commands where one exists.
- [ ] **Step 3: Verify:** every file path and job id the guide mentions exists in the template (script: grep each referenced name against the template repo); links resolve.
- [ ] **Step 4: Commit** only if Christina has authorized commits in this repo.

### Task 7: README update and end-to-end check

**Files:**
- Modify: `README.md` (this repo): replace "Developer setup" row with links to `docs/new-repo-setup.md` and the template repo name; update the planned structure (remove `setup/`); leave the license TODO and note the proposed MIT / CC BY 4.0 split as pending.

- [ ] **Step 1:** Update the README.
- [ ] **Step 2: End-to-end:** clone the template repo to a temp directory (`git clone` of the local path), run `pnpm install`, then `pnpm typecheck && pnpm lint && pnpm format:check && pnpm test`; make a commit containing a fake secret and confirm it's blocked → Expected: all green, secret commit blocked.
- [ ] **Step 3:** Report to Christina: what was built, what was verified, and what could not be verified until the GitHub repo exists (rulesets, CodeQL, Snyk, Dependabot). Ask whether to create the repo and push.

---

## Spec coverage check
Template contents: Tasks 1-5. Mac/Linux notes: Tasks 1-3, 6. Guide sections 1-9 and 3a: Task 6. License: Task 5. README update: Task 7. Non-goals respected: no framework, no workspace, no provisioning scripts.
