# South Africa: case law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Court decisions of South Africa in this repository: how many are held, by the year they were given, and how complete and correct the record is" src="data/effort-light.svg" width="880">
</picture>

The court decisions of South Africa as a git history: one file and one commit per decision, in date order, dated by the day it was given and credited to the court that gave it.

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country’s law: this is the case law of South Africa, which global-law reads at `south-africa/national/caselaw/`.

**What is in it now:** 4,911 decisions of 5 courts or court divisions, from 15 November 1985 to 11 December 2026.

| Folder | Court | Decisions |
| --- | --- | ---: |
| [`supreme-court-of-appeal`](supreme-court-of-appeal) | Supreme court of appeal | 3,600 |
| [`constitutional-court`](constitutional-court) | Constitutional court | 935 |
| [`labour-appeal-court`](labour-appeal-court) | Labour Appeal Court of South Africa | 142 |
| [`competition-appeal-court`](competition-appeal-court) | Competition Appeal Court of South Africa | 131 |
| [`electoral-court`](electoral-court) | Electoral Court of South Africa | 103 |

Each file has front matter with the court, the date, the number and the source, then the decision: `supreme-court-of-appeal/2010/zasca-77-samancor-group-pension-fund-v-samancor-chrome.md` is one of them.

The text is in English, and in Afrikaans where the court wrote in it. No translation is made.

## About this collection

Judgments of the Constitutional Court of South Africa and of the Supreme Court of Appeal, one file per judgment, one commit per judgment dated noon (Africa/Johannesburg) on the judgment day the Court records. 4,535 judgments: 935 Constitutional Court (`constitutional-court/<year>/`) and 3,600 Supreme Court of Appeal (`supreme-court-of-appeal/<year>/`).

Sources, both official: the Constitutional Court's collections at https://collections.concourt.org.za (its own text layer) and the Supreme Court of Appeal's judgments on https://www.supremecourtofappeal.org.za (text layer of the Court's PDFs; no OCR of our own). Supreme Court of Appeal judgments were added after the Constitutional Court ones, so their commits come later in the history than their dates; the `Decision-date:` trailer and the author date carry the judgment day. Family, children, sexual-offence, health and asylum cases are excluded. See `REPRODUCE.md`.

Part of the [lexifina/south-africa-law](https://github.com/lexifina/south-africa-law) corpus.

### Added on 2 January 2027

| Source | Court | Decisions |
| --- | --- | ---: |
| Competition Appeal Court (cac.org.za) | Competition Appeal Court of South Africa | 119 |
| Judiciary of South Africa (judiciary.org.za) | Labour Appeal Court of South Africa | 102 |
| Supreme Court of Appeal (supremecourtofappeal.org.za) | Electoral Court of South Africa | 68 |
| Constitutional Court of South Africa (collections.concourt.org.za) | Labour Appeal Court of South Africa | 40 |
| ZASCA-Sum, University of Pretoria (text of the published judgment) | Electoral Court of South Africa | 31 |
| Constitutional Court of South Africa (collections.concourt.org.za) | Competition Appeal Court of South Africa | 12 |
| Constitutional Court of South Africa (collections.concourt.org.za) | Electoral Court of South Africa | 4 |

- 1 decision about children, family, sexual offences, health or asylum is left out, because the court publishes names.
- 7 decisions without a day that could be established are left out.
- 50 decisions were read from scans, whole or in part, and can hold reading errors. Each commit’s `Text-source:` says so.

## Questions as git commands

| Question | Command |
| --- | --- |
| What did the court decide? | `git show main:supreme-court-of-appeal/2010/zasca-77-samancor-group-pension-fund-v-samancor-chrome.md` |
| The decision’s day, and the court credited with it | `git log --format="%h %(trailers:key=Decision-date,valueonly,separator=) %an" -- supreme-court-of-appeal/2010/zasca-77-samancor-group-pension-fund-v-samancor-chrome.md` |
| Every decision of 2010 | `git log --grep="^Decision-date: 2010" --format="%(trailers:key=Decision-date,valueonly,separator=) %s"` |
| Every decision that uses a phrase | `git grep -l "2010" -- supreme-court-of-appeal/2010` |
| Everything held from one court | `git ls-files supreme-court-of-appeal` |

**Host it yourself easily.** All it takes is git and Python, and the tools run on your machine:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add south-africa/national/caselaw
python3 tools/law.py show 2026-12-31 south-africa/national/caselaw/supreme-court-of-appeal/2010/zasca-77-samancor-group-pension-fund-v-samancor-chrome.md
```

Opened in Claude Code, Cursor, VS Code or Codex, the clone also starts a local MCP server with the same tools ([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## Dates

Each commit is dated by the day of the decision, and carries it in its `Decision-date:` trailer.

- No decision here is older than 1970, the first year git can store.

Each decision is credited to the court that gave it. Lexifina’s own commits are marked `Kind: documentation` or `Kind: correction`.

## How it is checked

- Every commit that holds a decision names where its text came from in `Source:`.
- A correction to a text is a commit of its own, so the earlier reading stays in the history.

## What it does not show

- These are court decisions, not laws. A later decision may have overturned or departed from one held here, and that is not marked.

## Sources

The sources named under “About this collection”; each file names its own in its front matter.

## Licence

See [`LICENSE`](LICENSE). The decisions are official texts with no copyright of their own; `LICENSE` quotes the rule and the terms of each source.

Lexifina’s arrangement, commit messages, tables and tools are CC0 1.0.

## More

From [lexifina/global-law](https://github.com/lexifina/global-law):

- [FEATURES.md](https://github.com/lexifina/global-law/blob/main/FEATURES.md): every feature, and what every corpus must support (`git blame`, `law.py`, the MCP tools)
- [FAQ.md](https://github.com/lexifina/global-law/blob/main/FAQ.md): questions and answers · [CONTRIBUTING.md](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md): proposing changes · [MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md): the MCP server · [REPRODUCE.md](https://github.com/lexifina/global-law/blob/main/REPRODUCE.md): how it was built · [CHANGELOG.md](https://github.com/lexifina/global-law/blob/main/CHANGELOG.md)
- [FRESHNESS.md](https://github.com/lexifina/global-law/blob/main/FRESHNESS.md): how current each corpus is · [Monitoring](https://github.com/lexifina/global-law/tree/main/monitoring): whether updates are running · [WATCHING.md](https://github.com/lexifina/global-law/blob/main/WATCHING.md): how each official source is watched for changes
- [performance/](https://github.com/lexifina/global-law/tree/main/performance): how fast the tools are, measured
- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): charts and bridges across the world's law
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): mistakes in legislation as published
