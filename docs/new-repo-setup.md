# New repo setup guide

How to take a new Lunaciro repo from "just created" to "fully set up". This guide is not TypeScript-specific: the settings apply to any repo. The working config (hooks, CI, lint) lives in the template; this guide covers what a template can't set for you and explains why.

Template: [`lunaciro/lunaciro-typescript-template`](https://github.com/lunaciro/lunaciro-typescript-template)

> Items marked **(verify)** were not confirmed against current docs or a live repo when this was written. Check them the first time you follow the guide and fix this page.

## 1. Create the repo from the template

- GitHub: **Use this template → Create a new repository**, or `gh repo create lunaciro/<name> --template lunaciro/lunaciro-typescript-template --public` (use `--private` when it shouldn't be public).
- Name: lowercase, hyphenated. Add a one-line description and topics.
- Follow the template README's "Use this template" steps: set `package.json` name, choose and add your own `LICENSE`, set `CODEOWNERS`, check `SECURITY.md`.

**Why:** starting from the template means every repo has the same hooks, CI and security scanning from the first commit.

## 2. General repo settings

Settings → General, or:

```sh
gh repo edit lunaciro/<name> \
  --delete-branch-on-merge \
  --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false \
  --enable-wiki=false --enable-projects=false
```

- Default branch: `main`.
- **Squash merge only.** One reviewed commit per PR keeps history readable, and GitHub signs the squash commit, which matters for signed-commit rules below.
- Auto-delete head branches after merge.
- Turn off wikis and projects unless you use them.

## 3. Ruleset for `main`

Settings → Rules → Rulesets → **New branch ruleset**. Prefer rulesets over classic branch protection: they can be reviewed as a whole and reused. Target the default branch. Leave the bypass list **empty** so the rules apply to admins too.

Enable:

| Rule | Setting | Why |
|---|---|---|
| Require a pull request before merging | 1 required approval (see note), dismiss stale approvals when new commits are pushed, require conversation resolution. Code Owners review is optional (see notes) | Someone other than the author reads every change |
| Require status checks to pass before merging | `check`, `gitleaks`, `codeql`, `audit`, `dependency-review`; require branches to be up to date | CI is the enforcement; hooks are only a convenience |
| **Require signed commits** | on | Proves a commit came from who it claims (see 3a) |
| Block force pushes | on | History can't be rewritten |
| Restrict deletions | on | `main` can't be deleted |

Notes:

- **Status check names are the CI job names** (`check`, `gitleaks`, ...), not `workflow / job`. A check only appears in the picker after it has run once, so open a first PR, let CI run, then add the checks.
- **Don't require `snyk` until `SNYK_TOKEN` is set** (section 6). Until then the job is skipped; add it as required afterwards.
- `dependency-review` only runs on pull requests and needs the dependency graph enabled (section 4).
- **Approvals with two people vs. solo:** one approval works when two of you can review each other. For a solo repo, set required approvals to 0: you can't approve your own PR, so 1 would lock you out. Keep the required checks regardless.
- **Code Owners review:** only turn it on if `CODEOWNERS` names a *team* with at least two members (for example `@lunaciro/maintainers`). With a single person listed, their own PRs can never be approved and they're locked out. The template's `CODEOWNERS` lists one person as a placeholder, so leave this off until you change it.
- "Require linear history" is optional: squash-only merging already gives a linear history.

### 3a. Signed commits

Signed commits show a **Verified** badge and stop anyone forging a commit with your name and email. The ruleset above blocks any unsigned commit. Each person who commits needs one-time setup (Git 2.34 or later):

1. Use an SSH key: reuse your existing one or create one: `ssh-keygen -t ed25519 -C "you@example.com"`.
2. Add it to GitHub **as a signing key**: Settings → SSH and GPG keys → New SSH key → Key type: **Signing Key** (**verify** the exact label). An authentication key does not count; you can upload the same public key a second time as a signing key.
3. Tell Git:

   ```sh
   git config --global gpg.format ssh
   git config --global user.signingkey ~/.ssh/id_ed25519.pub
   git config --global commit.gpgsign true
   git config --global tag.gpgsign true
   ```

4. Make the commit email match a verified email on your GitHub account (or use your `noreply` address and set it with `git config --global user.email`).
5. Optional, to see signatures locally: create an allowed signers file and point Git at it:

   ```sh
   echo "you@example.com $(cat ~/.ssh/id_ed25519.pub)" > ~/.ssh/allowed_signers
   git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
   git log --show-signature -1
   ```

6. Turn on **vigilant mode** (Settings → SSH and GPG keys) so any unsigned commit under your name shows as Unverified. Only do this once all your commits are signed.

Same steps on macOS and Linux. If the key has a passphrase, make sure `ssh-agent` is running and has the key loaded (macOS: `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`; Linux: `ssh-add ~/.ssh/id_ed25519`), otherwise `git commit` fails with a signing error.

Troubleshooting:

- *"error: Load key ... invalid format" or "Couldn't load public key"*: `user.signingkey` must point to the `.pub` file, or the agent must have the key.
- *Commit shows Unverified on GitHub*: the key wasn't added as a **signing** key, or the commit email isn't verified on your account.
- *`git log --show-signature` says "No principal matches"*: the allowed signers file is missing or has a different email.

Who signs what:

- **Web merges.** GitHub signs the squash commit when you merge in the web UI, so the merge button works under the ruleset. With squash-only merging, every commit on `main` is GitHub-signed. (Rebase-and-merge is not signed, which is one more reason to keep it off.)
- **Dependabot** PRs are signed by GitHub and should verify **(verify on the first Dependabot PR)**.
- **Local AI-agent commits** are signed by whatever key is configured on that machine, i.e. your key. Treat that signature as "I reviewed this": read the diff before you push. This is the review posture from the [values](values.md).

## 4. Security settings

> **Private repos:** CodeQL results, `dependency-review`, secret scanning and push protection need **GitHub Advanced Security** (paid) on private repos. On the free plan, either keep the repo public, or delete the `codeql` and `dependency-review` jobs from `security.yml` and drop them from the required checks. Everything else in the template works on private repos.

Settings → Advanced Security (or "Code security"), or via `gh api`:

- **Dependency graph** and **Dependabot alerts** and **Dependabot security updates**: on. The template's `dependabot.yml` adds weekly version updates.
- **Secret scanning** and **push protection**: on (free for public repos). Push protection blocks a push containing a recognized secret, a second line of defense after the gitleaks hook.
- **Code scanning:** the template runs CodeQL in `security.yml`, so use the workflow rather than the default setup (don't enable both).
- **Private vulnerability reporting**: on, so `SECURITY.md` has somewhere to point.

```sh
gh api -X PUT repos/lunaciro/<name>/vulnerability-alerts
gh api -X PUT repos/lunaciro/<name>/automated-security-fixes
gh api -X PATCH repos/lunaciro/<name> \
  -f 'security_and_analysis[secret_scanning][status]=enabled' \
  -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled'
gh api -X PUT repos/lunaciro/<name>/private-vulnerability-reporting
```

(**verify** each call the first time; GitHub changes these endpoints.)

## 5. Actions settings

Settings → Actions → General:

- **Workflow permissions: read repository contents** (not read and write). The template workflows declare their own permissions, so this only sets the safe default: `gh api -X PUT repos/lunaciro/<name>/actions/permissions/workflow -f default_workflow_permissions=read`.
- Do **not** allow Actions to create or approve pull requests unless you need it.
- Under "Fork pull request workflows": **require approval for all outside contributors**.
- Allowed actions: choose "Allow Lunaciro, and select non-Lunaciro, actions and reusable workflows", tick **Allow actions created by GitHub**, and add `pnpm/action-setup@*, snyk/actions/*` to the allow list. If you skip the list, CI fails with "action is not allowed". Every action in the template is pinned to a commit SHA; Dependabot keeps those current. Never switch a pin back to a tag like `@v4`: tags can be moved to point at different code.

## 6. Snyk

Snyk adds dependency and code vulnerability scanning on top of Dependabot and CodeQL.

1. Sign up at [snyk.io](https://snyk.io) with GitHub. Free plan is enough.
2. **Add project → GitHub →** pick the repo. Snyk imports it and starts monitoring.
3. Create an API token (Account settings → General → Auth Token) and add it to the repo as a secret named `SNYK_TOKEN` (Settings → Secrets and variables → Actions, or `gh secret set SNYK_TOKEN`). Once it exists the `snyk` CI job runs; until then it's skipped on purpose.

   To set it once for many repos, use an **organization** secret instead (Organization settings → Secrets and variables → Actions, and again under Dependabot). On GitHub's free plan, organization secrets only reach public repos, so private repos need their own. Repos created from a template don't copy its secrets.
4. Dependabot PRs can't read normal Actions secrets, so also add `SNYK_TOKEN` under Settings → Secrets and variables → **Dependabot**, or the `snyk` job is skipped on them.
5. Run the job once on a test branch before requiring it. **(verify)** `pnpm-lock.yaml` from pnpm 12 can contain two YAML documents, and Snyk's lockfile parser (and possibly GitHub's dependency graph) may not read that; if it fails, check Snyk's pnpm support notes.
6. Then add `snyk` to the ruleset's required checks.
7. Triage: the CI job fails on `high` or above (`--severity-threshold=high`). Fix by upgrading the dependency; if there's no fix, ignore the finding in Snyk with a reason and an expiry date, don't just delete the check.

**Free plan limits** (checked on snyk.io/plans, 2026-12-21):

- Private repos: Open Source 200 tests, Code 100 tests, IaC 300, Container 100. The page labels only the Code limit as monthly; treat the others as monthly too.
- Snyk's docs say the limits apply to **private repositories only**. Nothing there says "unlimited" for public repos, only that these limits don't apply to them.
- Snyk Code (static analysis) must be switched on in your Snyk org settings. The template's CI job only runs the dependency scan (`snyk test`); code scanning happens through the Snyk GitHub integration, not CI.
- **5 projects** on the Free plan. The template's `snyk` job runs on PRs and `main`, not on every push, to save test quota.

## 7. Local setup (macOS and Linux)

| Tool | macOS | Linux |
|---|---|---|
| Node | `brew install fnm`, then `fnm install` in the repo (reads `.nvmrc`) | install [fnm](https://github.com/Schniz/fnm) or nvm, then the same |
| pnpm | `brew install pnpm` (Node 25+ no longer ships corepack); pnpm then follows the `packageManager` field in `package.json` | `npm install -g pnpm` or the [pnpm installer](https://pnpm.io/installation) |
| gitleaks | `brew install gitleaks` | Homebrew on Linux, or a [release binary](https://github.com/gitleaks/gitleaks/releases) on your `PATH` |
| lefthook | installed by `pnpm install` | same |

Then:

```sh
pnpm install
pnpm check:tools     # confirms gitleaks is available
pnpm typecheck && pnpm lint && pnpm test
```

Verify the hooks fire: stage a file containing a fake AWS-style access key (`AKIA` followed by 16 uppercase letters or digits; don't commit it) and try to commit. The commit should be blocked by gitleaks. Then unstage it.

**macOS vs. Linux gotcha:** macOS filesystems are case-insensitive by default, Linux and CI are not. Git on a Mac also won't record a rename that only changes letter case (`button.ts` to `Button.ts`) unless you use `git mv`; otherwise CI on Linux fails. `import './Button'` for a file named `button.ts` works on a Mac and breaks elsewhere. The template catches it with TypeScript's `forceConsistentCasingInFileNames` and a case-sensitive lint rule. Don't disable either.

pnpm 12 reads `engineStrict: true` from `pnpm-workspace.yaml` (not `.npmrc`) to fail installs on the wrong Node version, and the same file stops lefthook's install script from failing `pnpm install` under pnpm 12. A copy in `.npmrc` covers anyone who runs `npm install` by mistake. Keep both files. fnm also needs its shell hook (`eval "$(fnm env --use-on-cd)"` in `~/.zshrc` or `~/.bashrc`) to switch Node versions automatically.

## 8. Adding a framework (Next.js, Vite, ...)

The template is deliberately bare. To add a framework:

1. Generate it (`create-next-app`, `create-vite`) in a scratch directory and compare with the template instead of overwriting.
2. **Merge, don't replace:** keep the template's `package.json` scripts and `packageManager`/`engines`; add the framework's dependencies and scripts.
3. **tsconfig:** have the framework's tsconfig `extends` `tsconfig.base.json`, then add only what the framework needs (JSX, `lib: ["DOM"]`, bundler module resolution). Keep `strict` and `forceConsistentCasingInFileNames`.
4. **ESLint:** add the framework's flat-config plugin (e.g. `eslint-config-next`, `eslint-plugin-react-hooks`) to `eslint.config.js`. Keep the template's rules; remove `globals.node` if the code runs only in the browser.
5. **CI:** `ci.yml` already runs `pnpm build`; make sure it builds the framework (`next build`, `vite build`). Keep the job name `check` so the ruleset keeps working.
6. Re-run `pnpm typecheck && pnpm lint && pnpm test`, then check that hooks still fire.

## 9. Done checklist

- [ ] Repo created from the template; license chosen; `CODEOWNERS` and `SECURITY.md` updated
- [ ] Squash-only merging, auto-delete branches
- [ ] Ruleset on `main`: PR required, checks required, signed commits required, no force push, no delete, no bypass
- [ ] Dependabot, secret scanning, push protection, private vulnerability reporting on
- [ ] Actions default token is read-only; fork PR approval required
- [ ] Snyk project imported, `SNYK_TOKEN` set, `snyk` added to required checks
- [ ] First PR opened: all required checks ran and passed, and the merge is signed Verified
- [ ] Each contributor: SSH signing configured, gitleaks installed, hooks verified with a fake secret
