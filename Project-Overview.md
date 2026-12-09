# Project overview

## The idea

One document, many authors, no chaos. The article is small on purpose, so the attention goes to the process around it.

```text
contributor ──► pull request ──► quality gate ──► review ──► main ──► published site
                                     │
                                     └── red: fix and push again
```

## Files

| Path | Role |
|---|---|
| `README.md` | Presents the game, the seminar it was built for and how to start, in Spanish. The gate checks it. |
| `index.omd` | The page about Napoleon that the site is built from. |
| `Makefile` | One command per task: `make` serves the site on localhost, `make check` runs the checks of a pull request, `make help` lists the rest. |
| `Dockerfile` | Every tool the `Makefile` needs, for `make docker` and `make docker-check` on a machine where installing them fails. |
| `scripts/readme_gate.py` | The quality gate: one Python file that calls existing tools. |
| `readme-gate.toml` | The policy of the gate: language, allowed characters, vocabulary, blocked words. |
| `.markdownlint-cli2.jsonc` | The Markdown rules. |
| `scripts/build.mjs`, `src/` | The build that turns the article into a web page. |
| `.github/workflows/readme-gate.yml` | Runs the gate on every pull request and on `main` and `develop`. |
| `.github/workflows/conventions.yml`, `scripts/conventions.py`, `commitlint.config.mjs` | Check branch names, issue links and commit messages on every pull request. |
| `.githooks/commit-msg` | The same commit rules on your laptop, from [Univers42/scripts](https://github.com/Univers42/scripts). |
| `.github/workflows/pages.yml` | Builds the site on every pull request, and deploys it on every push to `main`. |
| `.github/workflows/game.yml`, `scripts/game.py` | The [Contribution game](Contribution-Game) scoreboard. |
| `.github/CONTRIBUTING.md` | The rules for contributors (in Spanish). |

## Tools the gate reuses

The gate does not reinvent anything. It orchestrates programs that already do each job well.

| Concern | Tool |
|---|---|
| Markdown structure | markdownlint |
| Spelling and grammar | LanguageTool |
| Language of each sentence | lingua |
| Vulgar words | glin-profanity |
| Reading the Markdown | markdown-it-py |

## The published site

Every push to `main` rebuilds the page at <https://univers42.github.io/playground/>. The rendering engine is fetched at a fixed commit, so the same source always gives the same page.
