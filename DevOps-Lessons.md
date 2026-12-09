# DevOps lessons

DevOps is less a set of tools than a habit: make the right thing easy, make the wrong thing visible, and repair in the open.

This page lists what we got wrong in this repository. Every line links to an issue with the reason and a short repair.

## The mistakes

| Lesson | What we did | Issue |
|---|---|---|
| A check that does not block is a suggestion | Left `main` unprotected | [#11](https://github.com/Univers42/playground/issues/11), fixed |
| Do not let the accused write the verdict | A pull request can edit its own workflow | [#12](https://github.com/Univers42/playground/issues/12) |
| Never debug on the shared branch | Five red commits on `main`, then a rewritten history | [#13](https://github.com/Univers42/playground/issues/13) |
| Pin what you run | Actions referenced by movable tags | [#14](https://github.com/Univers42/playground/issues/14) |
| Same input, same output | No lockfile for the site build | [#15](https://github.com/Univers42/playground/issues/15) |
| Verify what you download | Tools fetched at run time without hashes | [#16](https://github.com/Univers42/playground/issues/16) |
| Deploy only what passed | The site ships without waiting for the gate | [#17](https://github.com/Univers42/playground/issues/17) |
| Turn on the free safety nets | Secret scanning and security updates were off | [#18](https://github.com/Univers42/playground/issues/18) |
| "Works on my machine" is not a test | Linting ran on one laptop only | [#19](https://github.com/Univers42/playground/issues/19) |
| History is documentation | Commits named `update` | [#20](https://github.com/Univers42/playground/issues/20), fixed |
| Keep red meaningful | Ten permanent failing pull requests | [#21](https://github.com/Univers42/playground/issues/21) |
| Someone must own each file | No code owners, no template | [#22](https://github.com/Univers42/playground/issues/22) |

## What went right

- **Reuse before writing.** The gate is about 330 lines because the hard work is done by existing tools.
- **The gate tests itself.** Before judging a README it proves it still catches known tricks.
- **Least privilege.** Each job gets only the permission it needs.
- **Policy in one file.** What is allowed is data (`readme-gate.toml`), reviewed like any change.
- **Honest limits.** What the tool cannot catch is written down.

## Principles to take home

1. Automate the boring checks, so people review what matters.
2. Fail early: on the laptop before the server, on the pull request before `main`.
3. Small changes, often. Large changes hide mistakes.
4. If it is not in version control, it does not exist.
5. A red build is the team's first priority.
6. Write the mistake down. The issue you open today saves the next person an afternoon.
