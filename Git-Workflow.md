# Git Workflow

## Overview
This document outlines our branching strategy, commit conventions, and pull request process, ensuring a clean and structured repository.

## 1. Key Practices
1. **Branches** must include the issue number and follow one of these patterns:  
   - feature/{issue-number}-{short-description}  
   - fix/{issue-number}-{short-description}  
   - hotfix/{issue-number}-{short-description}  
   Examples:  
      feature/42-login-page  
      fix/56-cache-bug  
      hotfix/78-security-patch  

2. **Commits** should use a conventional style. For example:  
   feat: add search indexing (#78)  
   fix: resolve cache expiry logic (#56)  

3. **Pull Requests** should have a descriptive title referencing the issue. For example:  
   [Feature] Add login page (#42)  
   [Fix] Resolve cache expiry bug (#56)  

4. **Rebase** branches onto main regularly and before opening pull requests.  

5. **Squash merges** are required to maintain a clean history, and all **CI checks** must pass before review and merge.  

## 2. Branching Strategy
| Type         | Pattern                                     | Purpose                       |
|-------------|---------------------------------------------|-------------------------------|
| Main         | main                                        | Stable branch                 |
| Feature      | feature/{issue-number}-{short-description}  | New features                  |
| Bug Fix      | fix/{issue-number}-{short-description}      | Non-urgent bug fixes          |
| Hotfix       | hotfix/{issue-number}-{short-description}   | Critical production fixes     |
| Release Tag  | vX.Y.Z                                      | Tagged deployments            |

Keep branch names short and descriptive, using dashes instead of spaces or underscores.

## 3. Commit Conventions
We follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Common types include feat, fix, docs, refactor, test, and chore.  

Examples:  
   feat: add login page (#42)  
   fix: cache expiry bug (#56)  

## 4. Pull Request Process
- Rebase onto main before creating a PR.  
- Use a descriptive PR title, for example:  
     [Feature] Add login page (#42)  
     [Fix] Resolve cache expiry bug (#56)  
- If an issue is fully resolved by the PR, include "Fixes #xx" in the description to auto-close it.  
- If it only partially addresses the issue, use "Related to #xx."

## 5. Merge Strategy
- Only use squash merges.  
- Ensure the branch is rebased and all CI checks pass before merging.