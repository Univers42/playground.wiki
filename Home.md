# Playground wiki

This repository is the practice ground for a two-hour seminar on **GitHub and the DevOps mindset**. The subject of the article is Napoleon Bonaparte; the real subject is how a team keeps a shared document healthy while many people change it.

You will not only read about pull requests, automated checks and deployments. You will open a pull request, watch a machine refuse it, understand why, and fix it.

## What is in the repository

| Part | What it is |
|---|---|
| `README.md` | A Spanish article about Napoleon. This is the "product". |
| [Published site](https://univers42.github.io/playground/) | The article rendered as a web page, redeployed on every change to `main`. |
| README quality gate | An automatic check that every proposed change must pass. |
| Issues, discussions, pull requests | Real examples of how a team talks about its work. |

## Start here

1. [Project overview](Project-Overview): how the pieces fit together.
2. [Contribution workflow](Contribution-Workflow): from fork to merged pull request.
3. [README quality gate](README-Quality-Gate): what the check looks for and how to read a failure.
4. [Exercises](Exercises): the hands-on part of the seminar.

## Go deeper

- [CI/CD pipeline](CI-CD-Pipeline): the two workflows and the security choices behind them.
- [DevOps lessons](DevOps-Lessons): the mistakes we made in this very repository, and how to repair them.
- [Troubleshooting](Troubleshooting): the errors you are most likely to meet.

## Where to talk

- A question: [Discussions, Q&A](https://github.com/Univers42/playground/discussions/categories/q-a).
- A defect or a false alarm of the check: [Issues](https://github.com/Univers42/playground/issues).
- A change to the article: a pull request.
