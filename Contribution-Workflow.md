# Contribution workflow

The path of a change, from your idea to the published site. We follow **gitflow**: `main` holds what is published, `develop` holds what comes next, and both only change through pull requests.

## 1. Pick an issue

Open an [issue](https://github.com/Univers42/playground/issues) or pick an open one, and comment that you take it. Every pull request must name the issue it solves.

## 2. Get your own copy

1. Open <https://github.com/Univers42/playground> and click **Fork**.
2. Clone your fork: `git clone https://github.com/<you>/playground.git`
3. Enter it and link the original repository:

```sh
cd playground
git remote add upstream https://github.com/Univers42/playground.git
git fetch upstream
```

## 3. Work on a branch that starts from `develop`

```sh
git switch -c feature/12-lodi-date upstream/develop
```

The branch name is checked:

| Branch | Starts from | Merges into | Example |
|---|---|---|---|
| `feature/<topic>` | `develop` | `develop` | `feature/12-lodi-date` |
| `bugfix/<topic>` | `develop` | `develop` | `bugfix/broken-link` |
| `release/<x.y.z>` | `develop` | `main` | `release/1.1.0` (organizers) |
| `hotfix/<topic>` | `main` | `main` | `hotfix/1.0.1` (organizers) |

The topic is lowercase, with hyphens, without accents. `patch-1`, `fix_typo` or `Feature/Lodi` are refused.

With [git-flow](https://github.com/petervanderdoes/gitflow-avh): `git branch main upstream/main`, then `git flow init -d` and `git flow feature start 12-lodi-date`.

## 4. Make one change

Edit `README.md`, the styles, the HTML or anything the issue asks for. Keep the change small and about one thing. A reviewer can read ten lines carefully; nobody reads five hundred.

## 5. Check before you push

```sh
make check
```

It builds the site, runs the README gate and checks your branch name and commits, as the pull request will. Every problem comes with the way to fix it. If a tool is missing, `make` names it and where to get it; `make docker-check` runs the same checks with only Docker installed. `make` alone serves the site on <http://localhost:8000> so you can see your change.

If it prints findings, fix them now. It is faster than waiting for the server to tell you. See [README quality gate](README-Quality-Gate).

## 6. Commit with a conventional message

The first `make` turns on the hook that checks each message as you commit. Without `make`, turn it on yourself:

```sh
git config core.hooksPath .githooks
```

Then:

```sh
git add README.md
git commit -m "docs(readme): Corrige la fecha de la batalla de Lodi"
```

The message is `type(scope): Description`:

- `type` is one of `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`, in lowercase.
- The `scope` is required and names the part you changed: `readme`, `wiki`, `css`, `gate`…
- The description has 25 to 170 characters, starts with an uppercase letter and does not end with a period.
- `WIP`, `debug`, `temporary`, `fixup!` and `squash!` are refused anywhere in the message.

`update` is not a message.

## 7. Push and open the pull request into `develop`

```sh
git push -u origin feature/12-lodi-date
```

GitHub prints a link. Open it and check that the base branch is **`develop`**. Give the pull request a title in the same format as a commit, explain **what** you changed and **why**, add your source for any fact, and end the description with `Closes #12`.

## 8. Read the result

Three checks run within a minute or two:

| Check | What it looks at |
|---|---|
| `gate` | The quality of `README.md`. |
| `conventions` | The branch name and target, the issue link, the title and every commit message. |
| `build` | The site still builds. |

- **Green:** wait for a review.
- **Red:** open the **Files changed** tab or the check's summary. Each finding says what to change. Fix, commit, push to the same branch; the checks run again by themselves. See [Troubleshooting](Troubleshooting#conventions).

## 9. After the merge

The site is rebuilt when `develop` is released into `main`. Delete your branch; its job is done.

```sh
git switch develop
git pull upstream develop
git branch -D feature/12-lodi-date
```

`-D` is needed because pull requests are squashed into one commit, so Git does not see your own commits in `develop`.
