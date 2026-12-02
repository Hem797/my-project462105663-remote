# Git and GitHub Workflow

## 1. Setup
- Configure name and email with `git config`
- Create a repository with `git init`

## 2. Basic Workflow
1. Edit files in the **working directory**
2. Stage changes with `git add`
3. Save a snapshot with `git commit -m "message"`

## 3. Branching
- Create a branch: `git branch feature-branch`
- Switch: `git switch feature-branch`
- Merge: `git merge feature-branch`
- Resolve conflicts by removing the markers, then `git add` and `git commit`

## 4. GitHub
| Command | Purpose |
|---------|---------|
| `git remote add origin <url>` | Link to GitHub |
| `git push -u origin master` | Upload commits |
| `git pull origin master` | Download and merge |

> GitHub Flow: Branch, Commit, Pull Request, Review, Merge, Delete branch

![My GitHub avatar](https://github.com/Hem797.png)

[GitHub Docs](https://docs.github.com)
