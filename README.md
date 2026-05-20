# Fork Sync

Automatically syncs **all** forked repositories under [chrisbuckleadmin-cyber](https://github.com/chrisbuckleadmin-cyber) with their upstream sources.

- Runs daily at 6am UTC
- Automatically discovers new forks (no config needed)
- Can be triggered manually from the Actions tab

## Setup

Requires a `FORK_SYNC_TOKEN` secret with a Personal Access Token that has `repo` and `workflow` scopes.
