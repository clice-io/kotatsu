# Merging a PR

Only with the maintainer's explicit authorization for this PR.

```bash
gh pr merge <N> --squash --match-head-commit <the head you verified> --body-file /tmp/merge-body-<N>.md
```

- The commit message is written for `git log`: 3–6 lines of plain English prose, wrapped at 72 columns — what changed and why. No headings, bullet lists, tables, or test results (`(#N)` leads to the PR for the rest). Never include AI `Co-authored-by` trailers. Without `--body-file`, GitHub uses the whole PR body.
- Without `--subject`, the subject is the PR title with ` (#N)`. A `--subject` replaces it whole and has to end in ` (#N)` itself.
