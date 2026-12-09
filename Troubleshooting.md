# Troubleshooting

## Git

**`fatal: not a git repository`**
You are not inside the project folder. Run `cd playground`.

**`Permission denied` or `403` when pushing**
You are pushing to the original repository. Push to your fork: `git remote -v` must show your user name for `origin`.

**`Updates were rejected because the remote contains work that you do not have`**
Someone pushed before you. Run `git pull --rebase`, then push again.

**I committed on `main` by mistake**
Move the commit to a branch: `git switch -c fix/my-change`. Then open the pull request from that branch.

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

## Running the gate locally

**`pipx: command not found`**
Install it: `python3 -m pip install --user pipx`, then `python3 -m pipx ensurepath`, and reopen the terminal.

**`No matching distribution found for lingua-language-detector`**
Your default Python is too new for the pinned version. Use Python 3.12: `pipx run --python python3.12 scripts/readme_gate.py`.

**`java` not found, or LanguageTool does not start**
Install Java 17 or later and check with `java -version`.

**The first run seems frozen**
It is downloading LanguageTool. Let it finish; the next run is fast.

**Exit code 2**
The gate itself could not run (a missing tool, no network). It is not a verdict on your text. Read the last line of the output.

## Still stuck?

Ask in [Q&A](https://github.com/Univers42/playground/discussions/categories/q-a) with the command you ran and the full message you got.
