# Changelog

## [1.0.1] - 2026-12-22

### Changed

- **@lumy-pack/line-lore**: Updated dependency from 0.0.9 to 0.2.0
- **PR selection**: When several merged PRs contain a commit, the earliest-merged PR is returned regardless of the checked-out branch
- **Confidence labels**: The Detail Panel shows `structural` for PRs found through the merge chain and `heuristic` for outer merges and unconfirmed numbers
- **PR cache**: The cache moves to a new namespace, so results cached by earlier versions are not reused

### Fixed

- **PR links without API access**: PRs found without the platform API carry a link built from the remote, so the hover, inline CodeLens, and Copy PR Link work for them; numbers refused by the owner check still have no link
- **Blame details**: Author, email, date, and original path are kept on every line of a commit, not only its first line
- **Renamed files**: Lines changed before a rename are checked for cosmetic changes on the path they had in the blamed commit; quoted non-ASCII paths are unquoted
- **Remote URLs**: User names, passwords, tokens, and ports are dropped; any scp-style user (`deploy@host:owner/repo`), `ssh://host:port/…`, trailing `/` and `.git/`, and mixed-case hosts are accepted; URLs containing `?` or `#` are rejected
- **Platform detection**: Hosts are detected in this order: `github.com` and `gitlab.com`, git config `line-lore.<host>.platform`, a host label starting with `gitlab` (GitLab self-hosted), then GitHub Enterprise; no `gh` call is made for a GitLab host
- **Local PR resolution**: A `(#N)` commit subject is confirmed only when GitHub committed it, and the innermost merge that brought the commit in is taken; a merge the owner check would refuse, such as one from a fork, is confirmed through the platform API when one is available
- **Repository lookup**: Tracing finds the repository from the file's location, so it works when the workspace folder is a parent folder of the repository
- **Signed commits**: `log.showSignature=true` no longer adds signature lines to the commit graph
- **Root commits**: Root commits produce a diff and a patch ID instead of failing silently
- **Git failures**: A git command that times out, is killed, or exceeds the output buffer fails instead of returning partial output as a success

## [1.0.0] - 2026-03-27

Initial public release as **PR Tracer**.

### Features

- **Trace PR**: Trace any code line back to its origin Pull Request via git blame
- **Trace PR (Range)**: Trace selected line ranges with aggregate results
- **Origin Trace Mode**: Follow rename/move history to find the original PR that created the code
- **Hover Tooltip**: Rich hover past end-of-line with PR info, Copy Link, Show Details, Re-trace, and Origin buttons; dual-mode display when both Change and Origin results are cached
- **Inline CodeLens**: `PR #N: title` decoration above traced lines with Show Details and Dismiss actions
- **Graph Explore**: Enter a PR number to explore linked issues via platform API
- **Health Check**: 3-tier operating level diagnostics (L0: Git only, L1: CLI detected, L2: Full API access)
- **Status Bar**: Persistent operating level indicator with click-to-check; transient loading/result/error states
- **Detail Panel**: Webview side panel rendering full trace chain (Commit → Merge → PR → Issue) with VSCode theme support
- **Dynamic Configuration**: Hover provider and inline decorations toggle without extension reload
- **3-Tier Error Handling**: All 24 error codes mapped to actionable user messages
- **Multi-root Workspace**: Correct workspace folder resolution per file
- **Platform Support**: GitHub (`gh`) and GitLab (`glab`) CLI integration
