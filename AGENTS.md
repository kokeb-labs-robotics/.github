# AGENTS.md

`kokeb-labs-robotics/.github` holds the organization profile and the community files, issue forms, discussion forms
and pull request template that every repository in `kokeb-labs-robotics` inherits.

Agents working here or in any robotics repository follow the Kokeb Labs
[agent rules](https://github.com/kokeb-labs/.github/blob/main/standards/agents.md). Read them first.

## This repository

- `profile/README.md`: the organization page. Keep the repository table in step with the repositories.
- Community files: adapted from `kokeb-labs-boards/.github`. A change of rule goes to `kokeb-labs/.github` first.
- No settings code, tokens or private material here; the organization's settings live in `kokeb-labs/.github/org/`.
- Commits use the GitHub noreply address and are signed off (`git commit -s`); no tool or co-author lines.

## Rules for robotics work

- Large CAD, mesh and video files are Git LFS objects, listed in the repository's manifest with source and terms.
- Vendor or third-party material is never presented as ours; record its origin, licence and whether it may be
  redistributed. A repository with non-redistributable material stays private.
- Simulation results are not hardware results: say which a claim rests on.
