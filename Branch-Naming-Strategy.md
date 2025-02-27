# Branch Naming Strategy for Ephemeral Environments

## Overview
This document outlines the branch naming conventions and CI/CD workflow for managing ephemeral environments in the `ScryingAI` repository. The goal is to ensure a structured approach to branch management while enabling automated, temporary environments for pull requests.

## Branch Naming Conventions

| Branch Type       | Pattern                      | Purpose                                        |
|------------------|-----------------------------|------------------------------------------------|
| **Main Branch**  | `main`                       | Stable branch, all PRs merge here.             |
| **Feature Branches** | `feature/{short-description}` | New features, each PR creates an ephemeral environment. |
| **Bug Fix Branches** | `fix/{short-description}`    | Non-urgent bug fixes.                          |
| **Hotfix Branches** | `hotfix/{short-description}`  | Critical production fixes.                     |
| **Release Tags** | `vX.Y.Z`                     | Tagged versions for deployments.               |

## Workflow

### 1. Create a Feature Branch
```
git checkout -b feature/add-user-auth
```
A feature branch is created for new work. 

### 2. Push and Open a PR
- CI/CD detects `feature/*` branches and deploys a temporary PR environment.
- The environment is dynamically assigned a subdomain:  
  Example: `feature/add-login-page` → `pr-123.scrying.ai`.

### 3. Test in the PR Environment
- Team members validate functionality in the ephemeral environment.

### 4. Merge PR into `main`
```
git merge feature/add-user-auth
```
- PR merges into `main`, triggering deployment to the validation or staging environment.

### 5. Close PR and Cleanup
- CI/CD detects PR closure and automatically destroys the ephemeral environment.

## CI/CD Pipeline Rules

1. **Ephemeral Environments for Feature Branches**
   - Any branch matching `feature/*` deploys to a temporary PR environment.
   - Example: `feature/add-login-page` → `pr-123.scrying.ai`.

2. **Persistent Environments for `main`**
   - Merges into `main` deploy to staging and then to production after approval.

3. **Auto-Cleanup on PR Close**
   - When a PR is merged or closed, the corresponding ephemeral environment is deleted.

## Summary
- Use `feature/*` for auto-deploying PR environments.
- Ensure branch names map predictably to environments (`pr-123.scrying.ai`).
- Configure CI/CD to deploy and clean up environments dynamically.
