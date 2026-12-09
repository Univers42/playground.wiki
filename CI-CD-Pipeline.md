# CI/CD pipeline

Two workflows live in `.github/workflows/`.

## `readme-gate.yml`: continuous integration

**Runs on:** every pull request, every push to `main`, and on demand.

| Step | Why |
|---|---|
| Check out the base branch | The gate and its policy come from `main`, not from the proposal. |
| Take `README.md` from the pull request | Only that one file crosses over, as data. Nothing from the proposal is executed. |
| Set up Node.js, Java, Python 3.12 | The tools the gate calls. |
| Cache LanguageTool | Avoids a large download on every run. |
| Self-test | The gate first proves it still catches 27 known tricks. A broken gate fails loudly instead of passing everything. |
| Check `README.md` | The real verdict. |

**Security choices**

- The job token is read-only (`permissions: contents: read`).
- Credentials are not kept after checkout.
- Messages printed by the gate are escaped, so text in a README cannot inject commands into the log.
- A symbolic link named `README.md` is refused.

## `pages.yml`: continuous deployment

**Runs on:** every push to `main`.

1. Checks out the repository and the rendering engine at a fixed commit.
2. Builds one static HTML page from the article.
3. Publishes it to GitHub Pages.

The build job can only read. Only the deploy job may write to Pages.

## Known limits

We document our weak points instead of hiding them. Each has an issue with its repair.

| Limit | Issue |
|---|---|
| A red check does not block a merge yet | [#11](https://github.com/Univers42/playground/issues/11) |
| A pull request can edit the workflow that judges it | [#12](https://github.com/Univers42/playground/issues/12) |
| The site deploys without waiting for the gate | [#17](https://github.com/Univers42/playground/issues/17) |
| Actions are pinned by tag, not by commit | [#14](https://github.com/Univers42/playground/issues/14) |

## Why not `pull_request_target`?

It would run the workflow file from `main`, which is what we want. GitHub blocks that event by default on public repositories, because it is easy to misuse. We use `pull_request` and take the script and the policy from `main` explicitly. Closing the remaining gap is issue #12.
