# Git Workflow
1. **Branches** must include the issue number and follow one of these patterns:  
   - feature/{issue-number}-{short-description}  
   - fix/{issue-number}-{short-description}  
   - hotfix/{issue-number}-{short-description}  
   Examples:  
      feature/42-login-page  
      fix/56-cache-bug  
      hotfix/78-security-patch  
[Branching Strategy] (https://github.com/ScryingLab/scrying.ai/wiki/Branch-Strategy#branching-strategy)

2. [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) should use a conventional style. For example:  
   feat: add search indexing (#78)  
   fix: resolve cache expiry logic (#56) 


3. **Pull Requests** should have a descriptive title referencing the issue. For example:  
   [Feature] Add login page (#42)  
   [Fix] Resolve cache expiry bug (#56)  

4. **Rebase** branches onto main regularly and before opening pull requests.  

5. **Squash merges** are required to maintain a clean history, and all **CI checks** must pass before review and merge.  