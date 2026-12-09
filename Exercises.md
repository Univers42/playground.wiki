# Exercises

Do them in order. Each one takes about ten minutes. If you are stuck, see [Troubleshooting](Troubleshooting) or raise your hand.

## Exercise 1: your first pull request

**Goal:** get one honest improvement merged.

1. Fork the repository and clone your fork.
2. Create a branch: `git switch -c docs/<your-topic>`.
3. Improve one sentence of `README.md`, in Spanish.
4. Commit with a message that says what you changed.
5. Push and open a pull request.
6. Wait for the `gate` check.

**Done when:** the check is green.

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

## Exercise 4: try to trick the gate

**Goal:** think like an attacker, so you can think like a maintainer.

Try to get something unprofessional past the check. Ideas:

- Disguise a word with digits or symbols.
- Hide text where a reader does not see it.
- Use a letter from another alphabet that looks the same.
- Write a sentence in another language.

**Done when:** you were caught, or you found a hole. A hole is a success: report it in [Show and tell](https://github.com/Univers42/playground/discussions/30).

## Exercise 5: review someone else

**Goal:** give a review that helps.

1. Pick a neighbour's pull request.
2. Read the diff. Is the fact true? Is there a source?
3. Leave one comment on a precise line: what, why, and a suggestion.

**Done when:** your comment could be acted on without asking you a question.

## Exercise 6 (advanced): repair the pipeline

**Goal:** fix a real DevOps defect.

Pick one of the issues labelled as warnings, [#11 to #22](https://github.com/Univers42/playground/issues). Each has a fix of ten lines or fewer. Apply it on a branch and open a pull request that says `Closes #<number>`.

**Done when:** a maintainer can merge it without rewriting it.
