# Troubleshooting

## Git

**`fatal: not a git repository`**
You are not inside the project folder. Run `cd playground`.

**`Permission denied` or `403` when pushing**
You are pushing to the original repository. Push to your fork: `git remote -v` must show your user name for `origin`.

**`Updates were rejected because the remote contains work that you do not have`**
Someone pushed before you. Run `git pull --rebase`, then push again.

**I committed on `develop` or `main` by mistake**
Move the commit to a branch: `git switch -c feature/my-change`. Then open the pull request from that branch.

**`[ERROR] Commit header must match` (or another `[ERROR]`) when I commit**
The hook from `.githooks` refused the message, and nothing was committed. Read the reason it prints, then commit again with a message like `docs(readme): Corrige la fecha de la batalla de Lodi`. See [Contribution workflow](Contribution-Workflow#6-commit-with-a-conventional-message).

**Merge conflict in `README.md`**

1. Open the file and look for `<<<<<<<`, `=======`, `>>>>>>>`.
2. Keep the text you want and delete the three markers.
3. `git add README.md`, then `git commit`.

## Pull requests

**No check appears on my pull request**
On a first contribution from a fork, a maintainer must approve the run. Ask in the pull request.

**The check is red but my text looks fine**
Open **Files changed** and read the annotation. The most common causes are an invisible character copied from a web page, a typographic emoji, or an English sentence.

**The check reports a correct name as a spelling error**
Ask for it to be added to the vocabulary. See [README quality gate](README-Quality-Gate#when-the-gate-is-wrong).

## Conventions

The `conventions` check prints one line per problem, with where it is: the branch, the description, the title or a commit.

**`is not a gitflow branch name`**
GitHub cannot rename the branch of an open pull request. Rename it, push it, open a new pull request and close the old one:

```sh
git branch -m feature/12-lodi-date
git push -u origin feature/12-lodi-date
```

**`branches merge into develop, not into main`**
Your pull request targets the wrong branch. Click **Edit** next to its title and change the base to `develop`. The check runs again.

**`say which issue this solves`**
Edit the description of the pull request and add `Closes #<number>`. The check runs again by itself.

**A problem in the title**
Edit the title so that it reads like a commit message: `docs(readme): Corrige la fecha de la batalla de Lodi`.

**A problem in `commit <sha>`**
Rewrite that commit's message. For the last commit, `git commit --amend`; for an older one, `git rebase -i upstream/develop` and mark it `reword`. Then send your branch again with `git push --force-with-lease`. Rewriting your own branch is fine; never rewrite `develop` or `main`.

## Running make and the gate locally

**`make: command not found`**
Install it: `sudo apt install make` on Debian or Ubuntu, `xcode-select --install` on macOS. On Windows, work inside WSL.

**`✖ <tool> is missing` or `Node.js ... is too old for Vite 7`**
Install what the message names, from the link it gives. If that fails, the same command with `docker-` in front (`make docker`, `make docker-check`) needs only Docker. The first run builds the image and takes a few minutes.

**`⚠ ... could not run, which says nothing about your work`**
A tool or the network failed, not your change. Read the lines above it, or try the Docker command it suggests.

**`Address already in use`**
Another program uses port 8000. Pick another: `make PORT=8001`.

**`could not run: there is no upstream/develop to compare with`**
`make check` compares your branch with the repository you forked. Run `git remote add upstream https://github.com/Univers42/playground.git`, then `git fetch upstream`.

**`⚠ vendor/markdown-engine is not at <commit>`**
`make` never touches an engine clone you already have. To build with the commit CI uses, delete `vendor/markdown-engine` and run `make` again.

**`pipx: command not found`**
Install it: `python3 -m pip install --user pipx`, then `python3 -m pipx ensurepath`, and reopen the terminal.

**`No matching distribution found for lingua-language-detector`**
Your default Python is too new for the pinned version. Use Python 3.12: `pipx run --python python3.12 scripts/readme_gate.py`.

**`java` not found, or LanguageTool does not start**
Install Java 17 or later and check with `java -version`.

**The first run seems frozen**
It is downloading LanguageTool. Let it finish; the next run is fast.

**Exit code 2**
The check itself could not run (a missing tool, no network). It is not a verdict on your work. Read the last line of the output.

## Still stuck?

Ask in [Q&A](https://github.com/Univers42/playground/discussions/categories/q-a) with the command you ran and the full message you got.
