# Paperclip Agent GitHub smoke test

- Task: NN-18
- Date: 2026-12-08
- Repository: a18810720286-coder/github_test
- Purpose: exercise the dedicated agent managed GitHub connection through a real local Git workflow.

The workflow reuses the verified clone, creates a branch from main, adds this
Markdown file, commits with Git, pushes the branch, and opens one draft pull
request. Verification compares the local commit, remote branch, and PR head.

This documentation-only test contains no secrets and requires no application build.
The default branch remains unchanged; the draft PR is not merged.
