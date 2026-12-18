# Repository Agent Instructions

## Pull Request Readiness

Codex is pre-approved to mark draft pull requests as ready for review in this
repository when the requested work is complete, required checks and review-app
verification are passing or any non-blocking skip is documented, and there are
no known unresolved blocking review comments or user-requested changes.

Codex does not need to ask again before running `gh pr ready` under those
conditions. If required checks are failing, review-app verification is broken,
or blocking feedback remains unresolved, leave the pull request as draft and
report the blocker instead.

## Shaka configuration

Before acting on this repository's Shaka settings:

- Confirm the repository with `gh repo view --json owner,visibility,defaultBranchRef`. Where
  GitHub refuses GraphQL, use the trusted installed `shaka repo view OWNER/REPO` instead.
- Resolve the default branch to its current commit, `SHA`. Load and validate the
  settings with the trusted installed `shaka seam check --root . --ref SHA` command.
  Without `--ref`, the command grants no policy or merge authority.
- Run the fixed command paths it reports from the candidate checkout. Inspect any
  candidate change to those commands before running them, and never rebuild their
  behavior from prose.
- `shaka seam check --root . --local` checks the checkout's syntax only and grants
  no policy.

`AGENTS.md` keeps the boundaries only a person can set.

## Review and Merge Gate

Before merging, require every current-head `gh pr checks` entry to pass, all
review threads to be resolved, and GitHub to report clean mergeability. The
local RSpec wrapper does not replace the Lefthook pre-push checks or
monorepo-wide lint and formatting checks documented in `.agents/bin/README.md`.
Draft readiness also requires the review-app verification described above.
The seam grants no standing merge authority; follow the direct user or
maintainer instruction. Keep CI, workflow, build, dependency, runtime, broad
refactor, and release changes maintainer-gated.
At batch closeout, auto-merge a ready, low-risk PR only when the task explicitly
selects `auto` and the full merge gate passes. A task's merge preference comes
from its user instruction or trusted workflow; this repository's stored default
remains `ask`.

Prefix follow-up titles with `Follow-up:`.
