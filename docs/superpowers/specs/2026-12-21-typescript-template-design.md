# lunaciro-typescript-template and new-repo guide: design

Status: approved by Christina, 2026-12-21. Open items resolved 2026-12-21 (see "Decisions").

## Intent
Every new Lunaciro project should start from a GitHub template repo that already has the important config, hooks, and CI, so security and quality are defaults, not afterthoughts. A guide explains the repo settings the template can't set for you (branch protection, Snyk, etc.). Supports the values: strong review and security posture from day one, security first, open source.

## Deliverables
1. **`lunaciro-typescript-template`**: its own GitHub template repo (sibling of this one, created locally at `~/src/lunaciro/lunaciro-typescript-template` or next to this repo; remote under the Lunaciro GitHub org). Owns all working config.
2. **New-repo guide** in this repo: `docs/new-repo-setup.md`. Owns the reasoning and the manual steps. Not TypeScript-specific, so future templates (Python, Go) reuse it. Replaces the planned `setup/` folder; README table and structure updated accordingly.

## Goals
- Bare TypeScript scaffolding, no framework, usable as the base for Next.js, React, or Vite game projects.
- Secure and sane by default: secrets scanning, dependency and code scanning, strict types, lint.
- A guide a new contributor can follow end to end to get a new repo to "fully set up".

## Non-goals
- No framework, bundler, or UI code in the template.
- No published shared config packages yet (approach C). Configs are written so a later extraction is easy.
- No monorepo/workspace setup.
- No automated repo-settings provisioning (Terraform, `gh` scripts, GitHub settings app) in v1. Guide is manual, with `gh` commands where they help.

## Anti-goals
- A template so heavy that people delete half of it, or one that drifts into framework-specific opinions.
- Config copied into this repo as well as the template (stale duplicates). This repo links to the template files instead.

## Approaches
- **A. One bare template, frameworks layered on by hand (chosen by Christina).** Guide has an "adding a framework" section: what to merge for ESLint, tsconfig, CI.
- B. Variant templates per framework: rejected, CI/security drift between templates.
- C. Shared config packages: deferred until roughly 5+ projects; A does not preclude it.

## Template contents (builder's calls unless noted)
- **Runtime/tooling:** pnpm (pinned via `packageManager`), Node version pinned in `.nvmrc` and `engines`, strict `tsconfig.json` (+ `tsconfig.base.json` for easy extending), ESM.
- **Lint/format:** ESLint flat config with typescript-eslint (recommended + type-checked), Prettier, `.editorconfig`.
- **Tests:** Vitest with a trivial example test and a coverage script.
- **Hooks:** lefthook (Christina's call, after comparing with husky). pre-commit: gitleaks (staged), lint and format on staged files. pre-push: typecheck and tests. `pnpm install` installs hooks. Hooks stay thin: each calls a `pnpm` script, so swapping to husky later is cheap. Documented that hooks are a convenience and CI is the enforcement. Hook scripts are POSIX `sh`.
- **Mac + Linux:** Contributors use both macOS and Linux. `forceConsistentCasingInFileNames` plus a lint check for import casing (macOS is case-insensitive, Linux and CI are not); `.gitattributes` and `.editorconfig` enforce LF endings; CI runs on Ubuntu; guide gives install steps for gitleaks, lefthook, pnpm and Node on both (Homebrew on macOS; package, release binary or Homebrew-on-Linux on Linux).
- **Secrets:** `.gitleaks.toml` (default rules + allowlist stub), gitleaks also in CI.
- **CI (GitHub Actions), pinned by commit SHA:** typecheck, lint, format check, test, gitleaks, CodeQL, dependency review (PRs), `pnpm audit`. Least-privilege `permissions:` on every workflow. Snyk scan step gated on a `SNYK_TOKEN` secret so the template passes before Snyk is configured.
- **Dependency updates:** Dependabot config (npm + github-actions), grouped updates.
- **Repo hygiene:** `SECURITY.md`, `CODEOWNERS`, PR template, issue templates, `.gitignore`, `.npmrc` (e.g. `engine-strict`), README with "use this template" steps and a checklist pointing to the guide.
- **License:** the template repo itself is MIT-0 (no attribution needed when copied). New projects pick their own license; the template's README and the guide have a "choose a license" step, and the template does not stamp its license onto generated projects.
- **AI:** a starter `CLAUDE.md` / `AGENTS.md` stub reflecting the review posture. Content kept minimal; can grow with the AI-usage doc.

## Guide contents (`docs/new-repo-setup.md`)
Checklist-style, each item with the why:
1. Create repo from template (naming, visibility, description, topics).
2. General settings: default branch, squash-merge only, auto-delete branches, disable wikis/projects if unused.
3. Branch protection / rulesets for `main`: require PR, required approvals, required status checks (named per CI job), dismiss stale approvals, require conversation resolution, **require signed commits (required, Christina's call)**, block force pushes and deletions, apply to admins.
3a. Commit signing setup (per person, macOS and Linux): SSH signing (Git 2.34+): generate or reuse a key, add it to GitHub as a *signing* key, set `gpg.format ssh`, `user.signingkey`, `commit.gpgsign true`, optionally `tag.gpgsign true`; enable vigilant mode; verify with `git log --show-signatures`; troubleshooting (agent not running, wrong email, key not added as a signing key). Also covers what to do about AI-agent and bot commits: GitHub web merges and Dependabot are signed by GitHub and verify; local agent commits are signed by whatever key is configured on that machine, so guide says to sign with the human's key and the human reviews, consistent with the review posture.
4. Security settings: Dependabot alerts and security updates, secret scanning plus push protection, code scanning (CodeQL), private vulnerability reporting.
5. Actions settings: restrict allowed actions, default `GITHUB_TOKEN` to read-only, require approval for outside-contributor workflows.
6. Snyk: import the repo, set `SNYK_TOKEN` secret, what to turn on (open-source, code), how to read and triage results, and which findings block.
7. Local setup: install pnpm, Node, gitleaks, lefthook; verify hooks fire.
8. Adding a framework (Next.js, Vite): what to merge and what to re-check afterwards.
9. A final "is it done" verification checklist.

## Constraints
- Settings steps must be checked against current GitHub and Snyk UI/docs when writing; GitHub moves things (rulesets vs classic branch protection). Guide prefers rulesets if current.
- Nothing is committed or pushed, and no GitHub repo is created, without Christina saying so.

## Left to the builder
Exact lint rules (start from recommended, add few), workflow file layout, example test content, wording of the guide.

## Decisions (Christina, 2026-12-21)
- Hooks: lefthook.
- Repo: `lunaciro/lunaciro-typescript-template`, public, does not exist yet (not created until she says so).
- Snyk: free tier. Guide must state current limits after checking snyk.io/pricing (search suggested unlimited tests on public repos and monthly caps on private ones, about 200 Open Source and 100 Code; unverified). Snyk scans run on PRs and `main`, not every push, to conserve private-repo quota.
- Signed commits: required on `main`.

## Open items
1. **This repo's license:** proposed MIT for code/snippets and CC BY 4.0 for prose; not yet confirmed by Christina. The template's MIT-0 is proposed too (builder's call until confirmed).
2. **Dependabot/bot signing and agent commits:** wording in guide to be checked against current GitHub behavior when written.

## Order of work
1. Build the template repo locally and verify it works (install, lint, typecheck, test, hooks) before anything else.
2. Write the guide against the real template, so every referenced job and file name is accurate.
3. Update this repo's README table and structure.
