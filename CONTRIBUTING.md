# Contributing

Repositories here follow the Kokeb Labs handbook (<https://kokeb-labs.github.io/handbook/>): the repository kind
(`software`, `robot` or `assets`) is declared in `.kokeb/handbook.yml`, and each repository's `AGENTS.md` lists its
layout and commands.

- Work on a branch and open a pull request; changes reach `main` by squash merge.
- Run the repository's tests and `tools/` checks before you push.
- CAD, meshes and videos go in Git LFS, listed in the manifest with their source and terms. Do not commit files you
  have no right to redistribute.
- Commits use your GitHub noreply address and carry no tool or co-author lines.

## Sign-off (DCO)

Every commit carries a `Signed-off-by` line from its author (`git commit -s`). CI checks it. There is no contributor
licence agreement.

Genuine commits of the bots listed in
[`ci-tools`](https://github.com/kokeb-labs/ci-tools/blob/main/tools/trusted_bots/bots.json) (Dependabot) need no
sign-off on the pull requests those bots open.
