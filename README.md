# codeowners-automerge-test

Throwaway repo for trying bot auto-merge gated by CODEOWNERS.

- `docs/` is free: a bot PR touching only docs merges on its own.
- Everything else is owned by @nicks-betstamp: a bot PR touching it waits for approval.
- Repo admins are on the ruleset bypass list, so their own PRs can merge with one extra click.

Run the **Bot PR** workflow (Actions tab) and pick a file to have `github-actions[bot]` open a PR.
