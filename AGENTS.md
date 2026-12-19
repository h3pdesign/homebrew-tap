## Branch protection and signed commits

- `main` is protected by a GitHub ruleset: it can't be deleted or force-pushed.
- Signed commits are being rolled out here. They aren't enforced on `main` yet, but sign every commit already so nothing breaks when they are.
- Workflows must not `git push` to `main`. Commit through `.github/scripts/commit_via_api.py`, which uses the GitHub API so GitHub signs the commit.
