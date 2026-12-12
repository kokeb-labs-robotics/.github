# .github

Organization profile, community health files, issue forms, discussion forms and the pull request template for Kokeb
Labs Robotics. Repositories in the organization inherit them.

| Path | What |
| --- | --- |
| `profile/README.md` | The organization page (shown only while this repository is public) |
| `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `GOVERNANCE.md`, `SECURITY.md`, `SUPPORT.md`, `TRADEMARKS.md` | Community files |
| `.github/ISSUE_TEMPLATE/`, `.github/DISCUSSION_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md` | Forms and templates |
| `.github/CODEOWNERS`, `.github/dependabot.yml` | Default reviewers and dependency updates |
| `.github/workflows/ci.yml` | CI: Markdown, YAML and sign-off checks, ending in the `gate` job |
| `AGENTS.md`, `CLAUDE.md` | Rules for people and agents working here |
| `docs/adr/` | Decisions for this organization; ADR-0001 (scope and audience) is proposed |
| `CHANGELOG.md` | Dated changes to this repository |

Settings are applied from `kokeb-labs/.github` (`org/kokeb_org.py`). This repository is private for now.

## Checks

```sh
npx markdownlint-cli2 "**/*.md" "#node_modules"
yamllint -c .yamllint.yml .github .yamllint.yml
```

## Licence

Placeholder: no `LICENSE` file yet. The owner has not chosen a licence for this organization's repositories, so none
is granted. See [TRADEMARKS.md](TRADEMARKS.md) and [ADR-0001](docs/adr/0001-organisation-scope-and-audience.md).
