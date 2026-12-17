---
name: git-history-secrets
description: Remove a committed secret or file from every commit of a git repository's history, and keep everything else intact.
---

1. Find every occurrence: `git log --all -p -S '<secret>'`, `git grep '<secret>' $(git rev-list --all)`, and `git log --all --diff-filter=A -- <path>`. Check all branches, tags, and stashes (`git stash list`), not only HEAD.
2. Record the branch and tag names, commit count, and HEAD's file tree, so you can confirm afterwards that nothing else changed.
3. Rewrite with `git filter-repo` if it is installed (`--replace-text expr.txt` for a value, `--invert-paths --path <file>` for a file). Otherwise use `git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch <file>' --tag-name-filter cat -- --all`, or a `--tree-filter`/`sed` to replace a value. Keep commit messages, authors, and the other files.
4. If the working tree still needs the file, keep it untracked: add it to `.gitignore` and leave a placeholder or env-var reading in its place. Do not delete what the app needs at runtime.
5. Drop leftovers that still reference old objects: `rm -rf .git/refs/original`, `git reflog expire --expire=now --all`, `git gc --prune=now --aggressive`. Delete or rewrite any stash or backup ref that holds the secret.
6. Verify the secret is gone: `git log --all -p | grep -c '<secret>'` must print 0, and `git rev-list --all --objects` must not list the file. Branches, tags, and HEAD's tree must otherwise match what you recorded. Say that the secret must still be rotated, because clones and remotes keep copies.
