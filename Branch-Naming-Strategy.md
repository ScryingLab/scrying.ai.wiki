
# Branch Naming Strategy

## Overview
This document defines the branch naming conventions used in the `ScryingAI` repository. The goal is to maintain a structured and predictable workflow that supports ephemeral environments and CI/CD automation.

## Branch Naming Conventions

| Branch Type       | Pattern                      | Purpose                                        |
|------------------|-----------------------------|------------------------------------------------|
| **Main Branch**  | `main`                       | Stable branch, all PRs merge here.             |
| **Feature Branches** | `feature/{short-description}` | New features, each PR creates an ephemeral environment. |
| **Bug Fix Branches** | `fix/{short-description}`    | Non-urgent bug fixes.                          |
| **Hotfix Branches** | `hotfix/{short-description}`  | Critical production fixes.                     |
| **Release Tags** | `vX.Y.Z`                     | Tagged versions for deployments.               |

## Guidelines

1. **Feature branches should be short-lived** and regularly rebased on `main` before merging.
2. **Branch names should be descriptive** and use dashes (`-`) instead of spaces or underscores.
3. **Avoid long-lived branches**—all work should merge into `main` via PRs.

## Example Branches

```
feature/add-login-page
feature/update-search-indexing
fix/cache-expiry-bug
hotfix/security-patch-2024-03
```

## Summary
- Feature work should use the `feature/*` pattern.
- Bug fixes should follow `fix/*`, while critical hotfixes use `hotfix/*`.
- All work is merged into `main` via PRs.