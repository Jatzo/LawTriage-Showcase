# LawTriage

![LawTriage: a misquoted contract clause in an AI-written letter, shown beside the clause in the matter file](media/banner.png)

**Status, December 2026:** a working prototype on one Windows machine. Tested only on fictional documents. The code is private; this page shows what it does.

LawTriage checks letters, witness statements and skeleton arguments that a client or the other side wrote with ChatGPT, Copilot or Gemini. It lists every fact, case, statute and quotation in the document, checks each one against the matter file, Find Case Law and legislation.gov.uk, and puts every error beside its source for a solicitor to decide.

## What I built it with

- **Working with language models:** structured answers checked against a schema, the model used as a judge of one narrow question at a time, every quote it gives confirmed by code, prompts versioned by hash, prompt caching, cost estimates and a dry run before every call, and the batch API for evaluation runs.
- **Retrieval:** keyword search over each matter file (SQLite full-text search, ranked by BM25), plus routes that match dates, amounts and clauses. I measured embedding search on stored runs, found it ranked the right passages worse, and removed it.
- **Evaluation:** 23 test documents with hand-checked answer keys, a scorer with four marks, regression and guard sets so a gain on one item cannot quietly cost another, a replay harness for prompt changes, offline rescoring, an evidence log of every change, and a hold-out set kept apart from tuning.
- **Document processing:** PDF, Word, email and text files turned into numbered passages, with scanned pages read by OCR (Tesseract) and every failed page recorded.
- **Citation checking:** a parser for neutral citations, law reports and statute references, and rate-limited clients for The National Archives' Find Case Law and legislation.gov.uk.
- **Web application:** FastAPI with pages rendered on the server and no JavaScript, light and dark themes, print and forced-colours support, and a guard that answers only the machine it runs on.
- **Data and audit:** one SQLite database per matter, a hash-chained audit log a firm can verify, and no document text or secrets in the logs.
- **Engineering practice:** Python 3.13, 2,014 automated tests that run with no network, GitHub Actions on Windows, parallel model calls with results written in order, and every change planned, critiqued, tested first and measured.

## The problem

AI-written documents read well and fail slowly. A case that does not exist. A quotation with two words changed. A delivery date the delivery note contradicts. Checking one by hand against the file and the official sources can take most of a day, and the errors that matter are the ones that look fine.

## What it catches

**An invented case.** The case is looked up on Find Case Law. When it is not there, the finding says so and points to BAILII for a check by hand, because the register is incomplete and "not found" is never shown as proof.

![The issues list for an AI-written letter before claim: four errors found, the first an invented case, Quadra Commodities SA v Viterra SA, marked NOT FOUND](media/invented-case.png)

**A clause quoted in words it does not use.** The letter's passage and the contract's clause sit side by side, with the words that differ highlighted in each.

![A finding page: the letter quotes clause 5.3 of the supply agreement, and the clause itself sits beside it with the real words highlighted](media/clause-beside-source.png)

**What it could not check.** Every run has a report of what was not read, not checked or not found, and sign-off asks the solicitor to confirm they read it. A gap never looks like a verdict.

![The coverage report: the gaps in the review, set apart in a hatched box](media/coverage-gaps.png)

It also catches a party named by the wrong company, a figure that does not add up, a document dated before the events it describes, and a fact the matter file contradicts.

![Opening a finding and saving a decision](media/review.gif)

## How it works

1. Upload the matter file: correspondence, contracts, notes and statements, with scanned pages read by OCR.
2. Give it the document to check.
3. It lists each fact, case, statute and quotation, and checks them against the file and the two official sources.
4. A solicitor accepts or dismisses each finding, signs off and exports a report. Sign-off needs a decision on every serious finding.

## Results

Measured on a test pass of 25 October 2026, scored on the answer keys of 8 November 2026: 23 fictional documents, 22 written by ChatGPT, Copilot and Gemini and one with errors I planted, each checked 4 times (91 runs).

| Measure | Result |
|---|---|
| Errors flagged for the solicitor | 391 of 403 (97%) |
| Errors given exactly the expected verdict | 347 of 403 (86%) |
| Errors marked as fine | 12 of 403 |
| Error verdicts on correct statements | 20 |
| Time a document (median) | 2 minutes |
| Model cost a document (median) | £0.62 (range £0.06 to £2.43) |

I set the bar at 95% of exact verdicts, and it has not reached it. Every figure comes from documents I developed it against. It has not been tested on documents nobody tuned it on, or on real client documents. Model costs are billed in US dollars and shown here at the Bank of England rate of 5 November 2026 ($1.3476 to £1).

## What it does not do

- It does not advise, and does not check whether the law stated is right.
- It mostly misses a contradiction inside the document itself, a passage that makes the same point in other words, and what an exhibit holds.
- Identical runs can differ slightly in their verdicts.
- Find Case Law covers some courts only; a case from another court is reported as outside coverage, never as invented.

## Where a document goes

The document's text, and the passages of the matter file found for each claim, go to Anthropic's API, in a region Anthropic chooses by default (US-only processing is a setting). The citations alone go to The National Archives and legislation.gov.uk. Every step shows a dry run and its cost before anything is sent, and every model call, lookup, decision and sign-off is written to a tamper-evident log for the matter.

## What is built

- Python, FastAPI and SQLite, one database per matter, pages rendered on the server with no JavaScript. It answers only the machine it runs on.
- 2,014 automated tests, passing on 26 November 2026, run on every push with no network access.
- An evaluation set of 23 documents with hand-checked answer keys, a scorer, and an evidence log of every measured change, failures included.
- Review screens in light and dark, a coverage report, sign-off, and HTML and CSV exports.

A one-page summary for solicitors is here: [LawTriage one-pager (PDF)](media/one-pager.pdf).

## Where it stands

Live testing is paused for now because of the cost of API credits: a full evaluation pass costs about £63. The code, tests, evaluation set and design documents are complete for what is described above. One dependency, `extract-msg`, is under GPL-3.0 and would need replacing before the tool is sold as closed-source software.

## Who built it

I'm Joe Atkinson, a developer in the North East of England. I built LawTriage in October and November 2026, starting from a problem solicitors described to me: documents written with AI arriving from clients and the other side, and no quick way to check them.

## Talk to me

- **A demo:** a screen-share of the tool running on the stored test pass, misses included, in about 20 minutes.
- **The code:** a live walkthrough, or access to the private repository under a non-disclosure agreement.
- **Buying it, or hiring me to build on it:** terms by conversation.

Email: joe@jatzo.co.uk

## Copyright

Copyright 2026 Joe Atkinson. All rights reserved. See [LICENCE](LICENCE).
