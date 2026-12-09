# CI/CD pipeline

Four workflows live in `.github/workflows/`. Three of them run on every pull request and must be green before it can be merged.

## `readme-gate.yml`: continuous integration

**Check:** `gate`. **Runs on:** every pull request, every push to `main` or `develop`, and on demand.

| Step | Why |
|---|---|
| Check out the base branch | The gate and its policy come from the branch the pull request targets, not from the proposal. |
| Take `README.md` from the pull request | Only that one file crosses over, as data. Nothing from the proposal is executed. |
| Set up Node.js, Java, Python 3.12 | The tools the gate calls. |
| Cache LanguageTool | Avoids a large download on every run. |
| Self-test | The gate first proves it still catches 27 known tricks. A broken gate fails loudly instead of passing everything. |
| Check `README.md` | The real verdict. |

### Security choices

- The job token is read-only (`permissions: contents: read`).
- Credentials are not kept after checkout.
- Messages printed by the gate are escaped, so text in a README cannot inject commands into the log.
- A symbolic link named `README.md` is refused.

## `conventions.yml`: branches and commits

**Check:** `conventions`. **Runs on:** every pull request, and again when its title or description is edited.

1. Checks out `scripts/conventions.py` and `commitlint.config.mjs` from the default branch (`develop`), never from the proposal.
2. Fetches the pull request's commits as data.
3. Self-tests: the rules give the expected verdicts, and the local hook in `.githooks/commit-msg` agrees with commitlint.
4. Checks the branch name and target (gitflow), the `Closes #<number>` link, the title, and every commit message with [commitlint](https://commitlint.js.org/).

Each problem is printed on its own line with where it is: the branch, the description, the title or a commit.

## `pages.yml`: continuous deployment

**Check:** `build`. **Runs on:** every push to `main`, and every pull request.

1. Checks out the repository and the rendering engine at a fixed commit.
2. Builds one static HTML page from the article.
3. On `main` only, publishes it to GitHub Pages. A pull request only proves that the site still builds.

The build job can only read. Only the deploy job may write to Pages.

## `game.yml`: the scoreboard

**Runs on:** issues, comments, discussions, wiki edits, forks, stars, and after the `gate` and `conventions` checks. See [Contribution game](Contribution-Game).

It waits a minute so a burst of events is counted in one run, then rebuilds the whole scoreboard from GitHub and writes it into the pinned issue. Its token can read the repository and write issues, nothing else. A pull request from a fork never runs it directly: it counts through the checks it triggered.

## Branch rules

A ruleset protects `main` and `develop`:

- Every change goes through a pull request.
- `gate`, `conventions` and `build` must pass, and they must come from GitHub Actions.
- Force pushes and deleting the branch are blocked.
- `develop` takes squashed pull requests, so each feature is one commit. `main` only takes merge commits, so releases keep their history and `main` can be merged back into `develop`.

Branch names and commit messages cannot be enforced by a ruleset on a free plan, so the `conventions` check does it.

## Known limits

We document our weak points instead of hiding them. Each has an issue with its repair.

| Limit | Issue |
|---|---|
| A pull request can edit the workflow that judges it | [#12](https://github.com/Univers42/playground/issues/12) |
| The site deploys without waiting for the gate | [#17](https://github.com/Univers42/playground/issues/17) |
| Actions are pinned by tag, not by commit | [#14](https://github.com/Univers42/playground/issues/14) |

## Why not `pull_request_target`?

It would run the workflow file from `main`, which is what we want. GitHub blocks that event by default on public repositories, because it is easy to misuse. We use `pull_request` and take the script and the policy from `main` explicitly. Closing the remaining gap is issue #12.
