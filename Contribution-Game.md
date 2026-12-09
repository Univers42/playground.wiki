# Contribution game

During the seminar, every action that teaches you GitHub scores points. The ranking lives in the pinned [🏆 Scoreboard](https://github.com/Univers42/playground/issues/33) issue, which also lists how many points each action is worth.

## How to play

1. **Take an issue.** Pick any open [issue](https://github.com/Univers42/playground/issues), or open your own, and comment that you take it. Anything can change: the text, the styles, the HTML, the Markdown.
2. **Open a pull request and make it pass.** Follow the [Contribution workflow](Contribution-Workflow): a `feature/` branch from `develop`, conventional commits, `Closes #<number>` in the description. The `gate`, `conventions` and `build` checks must all be green.
3. **Try to trick the checks.** Spelling mistakes, swear words, another language, hidden characters, a branch called `patch-1`, a commit called `update`. Getting caught scores; turning the same pull request green afterwards scores more. See [Exercise 4](Exercises#exercise-4-try-to-trick-the-checks) for ideas.
4. **Help the others.** Review someone else's pull request, edit this wiki, start or answer a [discussion](https://github.com/Univers42/playground/discussions).
5. **Find a real hole.** If something unprofessional gets past the checks, or a rule can be bypassed, explain it in an issue. When an organizer confirms it, they add the label `hole-found`, which is the biggest prize of the game.

## Fair play

- Every action counts up to a cap. A tenth comment in the same thread, or a sixth issue, adds nothing.
- A comment counts once per thread, a review once per pull request, and reviewing your own pull request does not count.
- Bots and organizers do not play.
- Swear words are for testing the checks, never aimed at a person. The [code of conduct](https://github.com/Univers42/playground/blob/develop/.github/CODE_OF_CONDUCT.md) applies to the game too.
- The scoreboard shows GitHub user names, which are public anyway. If you would rather not appear, play from an account you are happy to show.

## How it works

The [`game.yml`](https://github.com/Univers42/playground/blob/develop/.github/workflows/game.yml) workflow runs after each issue, comment, discussion, wiki edit, fork, star, and after the checks of every pull request. It waits a minute so that a burst of actions is counted in one run, then [`scripts/game.py`](https://github.com/Univers42/playground/blob/develop/scripts/game.py) reads the whole history from GitHub and rewrites the scoreboard. Nothing is stored between runs, so there is nothing to forge: the score is always what GitHub itself records.

Expect the board to change one or two minutes after your action. Your first pull request from a fork waits until an organizer approves its checks, and it scores once they have run.

Reading the code is allowed and encouraged. If you find a way to score points you did not earn, that is a hole too.
