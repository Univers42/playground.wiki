# README quality gate

An automatic reviewer that never gets tired. It reads the proposed `README.md` and answers with a list of findings, or with nothing.

## What it checks

| Check | What it catches | Example |
|---|---|---|
| `markdown` | Broken structure | A heading that jumps from level 2 to level 4 |
| `structure` | A second title, front matter, an emptied document | Two lines starting with `# ` |
| `spelling` | Misspelled words | `increible`, `xq` |
| `writing` | Grammar and typography | `La problema` |
| `language` | A sentence that is not in Spanish | `He was a great general anyway.` |
| `profanity` | Vulgar or colloquial words, even disguised | `m1erd4`, a word split by `**bold**` |
| `hidden` | Content a reader cannot see | HTML, `<!-- comments -->` |
| `characters` | Emoji, invisible characters, look-alike letters | A Cyrillic `і` inside a Latin word |

## Run it yourself

You need Java 17 or later, Node.js and `pipx`.

```sh
pipx run scripts/readme_gate.py              # check README.md
pipx run scripts/readme_gate.py --self-test  # prove the gate still catches known tricks
```

The first run downloads LanguageTool; later runs are fast.

## Read a finding

```text
README.md:85: [language] «He was a great general anyway.» reads as 'en'; the document language is 'es'
```

File, line, the check that fired, the text concerned, the reason. In a pull request the same message appears next to the line in **Files changed**.

Exit codes: `0` clean, `1` findings, `2` the gate itself could not run.

## When the gate is wrong

A correct proper name or book title can be reported as a spelling error. Do not misspell it to please the machine.

1. Say so in your pull request.
2. A maintainer adds the name to `[vocabulary]` in `readme-gate.toml` on `develop`.
3. Re-run the check.

The policy is always read from the branch your pull request targets. Editing `readme-gate.toml` in your own pull request does not change your own result.

## What it cannot do

It guards the form, not the truth. "Napoleón ganó la batalla de Waterloo" is well written and false. Facts need a source and a human reviewer.

## See it fail

Pull requests [#1 to #10](https://github.com/Univers42/playground/pulls) each contain one planted error. Open one, then its **Checks** tab.
