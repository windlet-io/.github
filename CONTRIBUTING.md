# Contributing to Windlet

Thank you for helping. Windlet is open source under the Apache License 2.0; by contributing you agree your work is
licensed under it.

- **Questions and ideas:** open an issue on [Windlet.Ui](https://github.com/windlet-io/Windlet.Ui/issues), the board
  for the whole platform, saying why the change is needed and what "done" looks like.
- **Changes:** fork the repository, make one change per pull request against `main`, with a test that fails without
  it, and a commit subject that says in one plain sentence what changed and why. Run the repository's gate
  (`scripts/gate.sh`, or what its README names) before you open it; CI runs it again.
- **Review:** a maintainer reviews every pull request. Workflows from a fork run once a maintainer approves them.
  Pull requests are squashed into `main`.
- **Each repository's own rules** are in its README and `.github/instructions/`, and how a change reaches windlet.io
  is `Windlet.Api/SDLC.md`.
- **Security problems** go through private reporting, never an issue: see [SECURITY.md](SECURITY.md).

Be kind and assume good intent, as the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/)
asks of everyone in this community.
