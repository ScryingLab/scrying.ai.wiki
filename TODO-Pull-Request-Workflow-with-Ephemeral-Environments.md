# Pull Request Workflow with Ephemeral Environments

## Overview
This document describes how pull requests (PRs) are handled in the `scrying,ai` repository, including the automated creation and cleanup of ephemeral environments.

## PR Workflow

### 1. Create a Feature Branch
```
git checkout -b feature/add-user-auth
git push origin feature/add-user-auth
```
- Developers create a feature branch based on `main`.
- A PR should be opened against `main` as soon as work begins.

### 2. Open a Pull Request
- Open a PR from the feature branch into `main`.
- CI/CD automatically deploys an ephemeral environment for testing.
- The environment is assigned a dynamic subdomain:
  ```
  feature/add-login-page → pr-123.scrying.ai
  ```

### 3. Review and Test the Ephemeral Environment
- Team members validate functionality in the ephemeral environment.
- Automated tests and security checks must pass before merging.

### 4. Merge PR into `main`
```
git merge feature/add-user-auth
git push origin main
```
- Merging into `main` triggers a deployment to the validation or staging environment.

### 5. Close PR and Cleanup
- When a PR is merged or closed, the corresponding ephemeral environment is deleted.
- This prevents resource waste and keeps the environment list clean.

## CI/CD Behavior

1. **Ephemeral Environments for Feature Branches**
   - Any branch matching `feature/*` deploys to a temporary PR environment.
   - Example: `feature/add-login-page` → `pr-123.scrying.ai`.

2. **Persistent Environments for `main`**
   - `main` is deployed to staging and then promoted to production.

3. **Auto-Cleanup on PR Close**
   - When a PR is merged or closed, its corresponding environment is automatically destroyed.

## Summary
- PRs create isolated test environments for validation.
- Merging into `main` triggers staging and production deployments.
- Ephemeral environments are cleaned up automatically upon PR closure.