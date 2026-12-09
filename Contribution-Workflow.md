# Contribution workflow

The path of a change, from your idea to the published site.

## 1. Get your own copy

1. Open <https://github.com/Univers42/playground> and click **Fork**.
2. Clone your fork: `git clone https://github.com/<you>/playground.git`
3. Enter it: `cd playground`

## 2. Work on a branch

Never work on `main`. A branch keeps your change separate and easy to discard.

```sh
git switch -c fix/lodi-date
```

Name the branch after what it does: `fix/…`, `docs/…`, `add/…`.

## 3. Make one change

Edit `README.md`. Keep the change small and about one thing. A reviewer can read ten lines carefully; nobody reads five hundred.

## 4. Check before you push

```sh
pipx run scripts/readme_gate.py
```

If it prints findings, fix them now. It is faster than waiting for the server to tell you. See [README quality gate](README-Quality-Gate).

## 5. Commit with a message that says what changed

```sh
git add README.md
git commit -m "Fix date of the Battle of Lodi"
```

Write the subject as an order, under 72 characters. `update` is not a message.

## 6. Push and open the pull request

```sh
git push -u origin fix/lodi-date
```

GitHub prints a link. Open it, explain **what** you changed and **why**, and add your source for any fact.

## 7. Read the result

The check named `gate` runs within a minute or two.

- **Green:** wait for a review.
- **Red:** open the **Files changed** tab. Each finding is pinned to its line. Fix, commit, push to the same branch; the check runs again by itself.

## 8. After the merge

The site is rebuilt automatically. Delete your branch; its job is done.

```sh
git switch main
git pull upstream main   # after: git remote add upstream https://github.com/Univers42/playground.git
git branch -d fix/lodi-date
```
