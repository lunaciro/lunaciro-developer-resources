# lunaciro-developer-resources

Lunaciro's shared home for how we build: our values, development philosophy, developer setup, security checklists, design and branding assets, and shared AI resources. It's open source and grows one piece at a time.

## Contents

| Section | Status |
|---|---|
| [Values](docs/values.md) | Draft |
| Development philosophy | Coming soon |
| [Developer setup](docs/developer-setup.md) (gitleaks, pre-commit, CI) | Draft |
| [New repo setup guide](docs/new-repo-setup.md) (repo settings, rulesets, signed commits, Snyk) | Draft |
| TypeScript template: [`lunaciro-typescript-template`](https://github.com/lunaciro/lunaciro-typescript-template) (lefthook, gitleaks, CI) | Published |
| AI usage | Coming soon |
| Security checklists | Coming soon |
| Shared skills | Coming soon |
| Design and branding (guides, logos) | Coming soon |

## Planned structure

Folders are created as they gain content.

```
docs/        values, philosophy, developer-setup, ai-usage
security/    checklists
setup/       gitleaks config, pre-commit config, CI workflow (copy into projects)
skills/      shared Claude skills, one folder per skill
design/      branding guides and assets (logos, etc.)
```

Working config (hooks, CI, lint) lives in the template repos; this repo holds the guides that explain them.

License: code, configuration and snippets are [MIT](LICENSE). Prose (guides, values and other documentation) is [CC BY 4.0](LICENSE-docs).
