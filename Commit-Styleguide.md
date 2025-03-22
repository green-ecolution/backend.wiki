This project follows a clear set of commit and branching conventions to ensure a clean and understandable Git history. The following sections explain how to structure your commits according to the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification and outline how we apply the [Gitflow workflow](https://www.gitkraken.com/learn/git/git-flow) in our development process.

> Anmerkung: How to write a commit und Bereich Conventional Commits sollten als ein Bereich zusammengefasst werden, da sie beides das gleiche Vorgehen beschreiben. Dies auch so kurz wie möglich halten, da Conventional Commits als Anmerkungen reichen.

## How to write a commit
Each commit message should be:

- Short and meaningful (aim for under 72 characters in the subject line)
- Written in english
- Structured according to the Conventional Commits format (see below)

## General Format:
```
<type>: <short summary>
```
## Examples:
```
feat: add create method for tree clusters  
fix: correct DB seed for tree test data  
```

---

# Conventional Commits
We use a version of the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) standard (without scopes).
This structure helps us:

- Generate changelogs
- Understand the type of changes at a glance

## Allowed types
| Type | Description|
|------|------------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `refactor` | A code change that neither fixes a bug nor adds a feature |
| `chore` | Maintenance (build config, tooling, etc.) |

---

# Gitflow
We use the [Gitflow workflow](https://www.gitkraken.com/learn/git/git-flow) to manage branches and releases.

## Main branches

- `main`: Production-ready code only. Every commit here is deployable.
- `develop`: The integration branch for features. Most work is merged here first.

## Supporting branches

- `feature/*`: New functionality (based off develop)
- `fix/*`: Fixes (based off develop)

> Anmerkung: Es gibt deutlich mehr Optionen als nur `feature` und `fix` Branches, z.B. `hotfix`, `bugfix`, `refactor` …

## Workflow summary
1. Create a feature or fix branch from `develop`
2. Make commits using the conventional format.
3. Open a Pull Request into `develop`.
    - At least one team member must approve your PR.
    - Fix Linter problems
4. As soon as someone approves your PR, merge into `develop`.
5. When features are ready to ship, they're merged into `main`.

> Anmerkung: Ich glaube, wie ein PR erstellt wird, sollten alle Entwickler:innen wissen und muss nicht dokumentiert werden. Vielleicht nur sagen, dass wir rebasen statt mergen und dass PRs erstellt werden müssen. Aber alles so knapp wie möglich, da dies Standard-Themen im Bereich der Entwicklung sind.