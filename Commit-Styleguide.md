This project follows a clear set of commit and branching conventions to ensure a clean and understandable Git history. The following sections explain how to structure your commits according to the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification and outline how we apply the [Gitflow workflow](https://www.gitkraken.com/learn/git/git-flow) in our development process.

## How to write a commit
Each commit message should be:

- Short and meaningful (aim for under 72 characters in the subject line)
- Written in english
- Structured according to the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format

> Anmerkung: ich finde das hier doppelt gemoppelt und würde das Format löschen. Man sieht ja bei den Beispielen wie das Format auszusehen hat.

### General Format:
```
<type>: <short summary>
```
### Examples:
```
feat: add create method for tree clusters  
fix: correct DB seed for tree test data  
```
---

## Gitflow
We use the [Gitflow workflow](https://www.gitkraken.com/learn/git/git-flow) to manage branches and releases.

### Main branches

- `main`: Production-ready code only. Every commit here is deployable.
- `develop`: The integration branch for features. Most work is merged here first.

### Supporting branches

- `feature/*`: New functionality
- `fix/*` or `bugfix/*`: Fixes
- `hotfix/*`: Emergency Fixes
- `refactor/*`: Fixes to the code without changing functionality

> Anmerkung: Es gibt auch /release. Vielleicht suchst du am besten eine offizielle Auflistung und verlinkst diese ebenfalls noch hier und sagst, dass das hier Beispiele sind.

### Workflow summary
All changes are submitted via Pull Requests (PRs). If you have merge conflicts please use rebase instead of merge to fix this. As soon as one person approves your PR, merge it into develop.