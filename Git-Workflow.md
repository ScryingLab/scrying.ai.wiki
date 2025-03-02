# Git Workflow

## Overview
This document outlines our branching strategy, commit conventions, and pull request process, ensuring a clean and structured repository.

## 1. Key Practices
1. Branches must include the issue number and follow one of these patterns:
   - feature/{issue-number}-{short-description}
   - fix/{issue-number}-{short-description}
   - hotfix/{issue-number}-{short-description}

   Examples:
       feature/42-login-page
       fix/56-cache-bug
       hotfix/78-security-patch

2. Write commit messages using a conventional style. For example:
       feat: add search indexing (#78)
       fix: resolve cache expiry logic (#56)

3. Rebase branches onto main regularly and before opening pull requests.

4. Squash merges are required to maintain a clean history.

5. All CI checks must pass before review and merge.

## 2. Branching Strategy
| Type        | Pattern                                     | Purpose                       |
|-------------|---------------------------------------------|-------------------------------|
| Main        | main                                        | Stable branch                 |
| Feature     | feature/{issue-number}-{short-description}  | New features                  |
| Bug Fix     | fix/{issue-number}-{short-description}      | Non-urgent bug fixes          |
| Hotfix      | hotfix/{issue-number}-{short-description}   | Critical production fixes     |
| Release Tag | vX.Y.Z                                      | Tagged deployments            |

Keep branch names short and descriptive, using dashes instead of spaces or underscores.

## 3. Commit Conventions
Use meaningful messages and reference issues when applicable.  
We follow Conventional Commits (https://www.conventionalcommits.org/en/v1.0.0/) with types like feat, fix, docs, refactor, test, etc.  

Examples:
    feat: add login page (#42)
    fix: cache expiry bug (#56)

## 4. Pull Request Process
- Rebase onto main before creating a PR.
- Use a descriptive PR title, for example:
      [Feature] Add login page (#42)
      [Fix] Resolve cache expiry bug (#56)
- In the PR description:
  - Use "Fixes #42" to auto-close an issue.
  - Use "Related to #42" if it doesn't fully resolve the issue.
  - Mark work-in-progress PRs as Draft.

## 5. Merge Strategy
- Only use squash merges.
- Ensure the branch is rebased and all CI checks pass before merging.