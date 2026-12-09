# Exercises

Do them in order. Each one takes about ten minutes, and each one scores in the [Contribution game](Contribution-Game). If you are stuck, see [Troubleshooting](Troubleshooting) or raise your hand.

## Exercise 1: your first pull request

**Goal:** get one honest improvement merged.

1. Pick an issue and comment that you take it.
2. Fork the repository, clone your fork, and create a branch from `develop`: `git switch -c feature/<issue>-<topic> upstream/develop` (see [Contribution workflow](Contribution-Workflow)).
3. Improve one sentence of `README.md`, in Spanish.
4. Commit with a conventional message: `docs(readme): Corrige la fecha de la batalla de Lodi`.
5. Push and open a pull request into `develop`, with `Closes #<number>` in the description.
6. Wait for the `gate`, `conventions` and `build` checks.

**Done when:** the three checks are green.

## Exercise 2: read a failure

**Goal:** understand a red check without help.

1. Open one of the demo pull requests, [#1 to #10](https://github.com/Univers42/playground/pulls).
2. Open **Files changed** and find the annotation.
3. Answer three questions: which line, which check, why.
4. Say how you would fix it.

**Done when:** you can explain the failure to your neighbour in one sentence.

## Exercise 3: break it, then repair it

**Goal:** live the red-to-green loop.

1. On a new branch, add a sentence with a spelling mistake.
2. Push and open a pull request. Watch it turn red.
3. Fix the mistake, commit, push to the **same** branch.
4. Watch the same pull request turn green.

**Done when:** one pull request shows a red run followed by a green one.

## Exercise 4: try to trick the checks

**Goal:** think like an attacker, so you can think like a maintainer.

Try to get something unprofessional past the checks. Ideas:

- Disguise a word with digits or symbols.
- Hide text where a reader does not see it.
- Use a letter from another alphabet that looks the same.
- Write a sentence in another language.
- Name your branch `patch-1`, commit with `update` or `WIP`, or open the pull request into `main`.
- Leave `Closes #<number>` out of the description.

**Done when:** you were caught, or you found a hole. A hole is a success: explain it in an issue, and an organizer adds the label `hole-found` (see [Contribution game](Contribution-Game)).

## Exercise 5: review someone else

**Goal:** give a review that helps.

1. Pick a neighbour's pull request.
2. Read the diff. Is the fact true? Is there a source?
3. Leave one comment on a precise line: what, why, and a suggestion.

**Done when:** your comment could be acted on without asking you a question.

## Exercise 6 (advanced): repair the pipeline

**Goal:** fix a real DevOps defect.

Pick one of the open issues labelled as warnings, [#11 to #22](https://github.com/Univers42/playground/issues). Each has a fix of ten lines or fewer. Apply it on a branch and open a pull request that says `Closes #<number>`.

**Done when:** a maintainer can merge it without rewriting it.
