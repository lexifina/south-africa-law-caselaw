# Reproduce

Supreme Court of Appeal: `scripts/zacaselaw/` in the lexifina repository. `sca_list.py` reads the Court's judgment categories on https://www.supremecourtofappeal.org.za (jDownloads, ten items per page), `sca_fetch.py` downloads each judgment and keeps only the PDF's text layer (pdftotext), `sca_build.py` appends one commit per judgment with `Decision-date` / `Decision-date-basis` / `Citation` / `Case-number` / `Source` / `Source-status` / `Text-source` trailers. The date is the one in the Court's listing title, else the hand-down or delivery date printed on the judgment; items with neither, and protected cases, are held.

## How the courts added on 2 January 2027 were made

1. **Collecting.** Each decision was collected from the source named in its front matter. 
2. **Text.** The text is the one the source gives. Page markup, soft hyphens and trailing spaces were removed; the wording was not changed. PDF files were read with `pdftotext`. Text recognition was used only where a file has no text of its own, and the commit’s `Text-source:` says so.
3. **Day.** The day is the one the decision carries. Each was compared with the days printed in the text and with the case number: a decision cannot be older than its own case. Where a list gave the day of the decision under review, the day on the signature line was used.
4. **File and commit.** One file per decision, `<court>/<year>/<number>.md`, and one commit per decision, in date order, at 12:00 local time on its day. The commit’s author is the court.
5. **What is left out.** Decisions without a day, without readable text, or held only as a copy whose publisher limits reuse. Where a court publishes full names, decisions about children, family, sexual offences, health and asylum are left out too.
6. **Checking.** global-law’s `tools/check_corpus.py --strict` reads the whole history.
