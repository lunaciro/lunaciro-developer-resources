# Developer Setup

What every Lunaciro developer sets up on their machine and in each project. Most of our work is TypeScript.

## Secret scanning with gitleaks

We scan for secrets in two places, so one missed step doesn't ship a leak:

1. **Locally, before every commit** (pre-commit hook).
2. **In CI, on every pull request and push to `main`.** This is the backstop for anyone who skips the hook.

### Install

**macOS:**

```sh
brew install gitleaks pre-commit
```

**Linux:** Homebrew works here too (`brew install gitleaks pre-commit`, after installing [Homebrew on Linux](https://docs.brew.sh/Homebrew-on-Linux)). Without Homebrew:

- gitleaks: download the binary for your architecture from the [releases page](https://github.com/gitleaks/gitleaks/releases), check it against the published checksums file, and put it on your `PATH`. Some distros package it, but the version may lag, so check with `gitleaks version`.
- pre-commit: `pipx install pre-commit` (or your distro's package).

The configs, hook and CI workflow behave the same on both systems.

### Add to a project

Copy these files from this repo:

| From | To |
|---|---|
| `setup/gitleaks/.gitleaks.toml` | `.gitleaks.toml` |
| `setup/pre-commit/.pre-commit-config.yaml` | `.pre-commit-config.yaml` |
| `setup/ci/gitleaks.yml` | `.github/workflows/gitleaks.yml` |

Then run `pre-commit install` once per clone.

To scan a repo's full history at any time: `gitleaks git --redact`.

### False positives

Add the narrowest allowlist entry you can (a single path or regex) to `.gitleaks.toml`, and say why in the PR. Never disable a rule wholesale to get a commit through.

### If a secret leaks

1. **Rotate or revoke it immediately.** Treat it as compromised from the moment it was committed, even if you delete it right after.
2. Then remove it from history if the repo is public or widely shared.
3. Tell the team.

## Other practices (proposed, not yet written up)

These are candidates for the next slices. Tell us which to keep, cut, or change.

- TypeScript `strict` mode on in every project.
- ESLint and Prettier with shared configs.
- Dependabot (or equivalent) plus `npm audit` in CI.
- Branch protection on `main`: PRs required, at least one human review, checks must pass. AI-assisted changes get the same review as any other.
- `.env` files gitignored, with a committed `.env.example` that holds no real values.
