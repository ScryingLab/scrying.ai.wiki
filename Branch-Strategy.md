# Branching Strategy
| Type         | Pattern                                     | Purpose                       |
|-------------|---------------------------------------------|-------------------------------|
| Main         | main                                        | Stable branch                 |
| Feature      | feature/{issue-number}-{short-description}  | New features                  |
| Bug Fix      | fix/{issue-number}-{short-description}      | Non-urgent bug fixes          |
| Hotfix       | hotfix/{issue-number}-{short-description}   | Critical production fixes     |
| Release Tag  | vX.Y.Z                                      | Tagged deployments            |

Keep branch names short and descriptive, using dashes instead of spaces or underscores.