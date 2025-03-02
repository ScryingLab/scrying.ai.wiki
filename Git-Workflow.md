# Git Workflow

## Overview
This document outlines the branching strategy, commit conventions, and pull request process for a clean and structured repository.

## 1. Key Practices
- Branches use `feature/{short-description}`, `fix/{short-description}`, or `hotfix/{short-description}`.
- Include issue numbers in branch names and commit messages when relevant.
- Rebase branches onto `main` regularly and before opening pull requests.
- Squash merges are required to maintain a clean history.
- All CI checks must pass before review and merge.

## 2. Branching Strategy
| Type        | Pattern                       | Purpose                          |
|-------------|-------------------------------|----------------------------------|
| Main        | `main`                        | Stable branch                    |
| Feature     | `feature/{short-description}` | New features                     |
| Bug Fix     | `fix/{short-description}`     | Non-urgent bug fixes             |
| Hotfix      | `hotfix/{short-description}`  | Critical production fixes        |
| Release Tag | `vX.Y.Z`                      | Tagged deployments               |

Examples (including issue numbers):
    feature/42-login-page
    fix/56-cache-bug
    hotfix/78-security-patch

Branch names should be short and descriptive, using dashes instead of spaces or underscores.

## 3. Commit Conventions
Commit messages should clearly describe the change and include issue references when needed:
    Improve search indexing (#78)
    Fix cache expiry logic (#56)

Avoid committing incomplete or work-in-progress code.

## 4. Pull Request Process
Rebase onto `main` before opening a PR.

PR Title Examples:
    [Feature] Add login page (#42)
    [Fix] Resolve cache expiry bug (#56)

PR Description:
- Use "Fixes #42" to auto-close an issue upon merge.
- Use "Related to #42" if the PR doesn't fully resolve the issue.
- Mark work-in-progress PRs as Draft.

## 5. Merge Strategy
- Only use squash merges.
- Ensure the branch is rebased and all CI checks pass before merging.