# Awesome Local Government Accountability

> A field kit for citizens and local reporters to obtain the records, follow public money, and publish findings others can reproduce.

**The short version:** Get the original records. Keep budgeted, authorized, contracted, invoiced, and paid amounts separate. Use AI to find needles, not to declare what the needles prove.

**Start with the [first-person Georgia workflow](docs/elliot-pierce-workflow.md):** how Elliot Pierce scopes requests, challenges fees, and uses AI to follow the paper trail. Includes a [copyable GrokBot prompt](templates/grokbot-records-triage.md).

## Start with Austin

[You Got Caught by Grok Bot](https://www.arclightaction.com/insights/you-got-caught-by-grok-bot) is the starting case: residents obtained card transactions, used models to screen and recheck leads, then compared them with records. [Austin Current’s reporting](https://austincurrent.org/2026/12/09/austin-audit-investigation-credit-card-payments/) is independent coverage of the investigation. Neither a model flag nor an investigation is a fraud finding.

1. **Get the evidence.** Start with the [Field guide](docs/field-guide.md), then adapt a [records request](templates/records-request.md) to the right custodian and jurisdiction.
2. **Pick one trail.** Trace one vendor, one contract, and one month across authorizations, invoices, and payments. Keep each source in the [evidence ledger](templates/evidence-ledger.csv).
3. **Run and check the analysis.** Use the [Local Spending Evidence Trail skill](skills/local-spending-evidence/SKILL.md) and the [answer-key tests](docs/answer-key.md) before trying a full year.
4. **Publish what the records show.** Link to the evidence, include coverage gaps, explain how you handled reversals and splits, and maintain a correction log.

## Contents

- [Case studies: U.S. local investigations, audits, and prototypes](docs/case-studies.md)
- [Field guide: records, meetings, procurement, payments, and publication](docs/field-guide.md)
- [Guides, templates, training, and videos](docs/guides-and-training.md)
- [Agent skills: 22 direct SKILL.md links](docs/agent-skills.md)
- [Code: 150 repositories in 13 categories](docs/repositories.md) · [CSV](data/repositories.csv)
- [Public resource links from the research series](data/resource-links.csv)
- [Federal and international comparators](docs/comparative-notes.md)
- [Contributing and corrections](CONTRIBUTING.md)

## The short list

### Obtain and preserve records

- [Georgia Attorney General’s open-records guidance](https://law.georgia.gov/key-issues/open-government/how-make-open-records-request) — Check Georgia procedures before adapting any federal FOIA template.
- [California Police Surveillance Spending](https://policeaispending.org/) — A citizen project with an actual request template, named AI workflow, and stated coverage limits. Contract value is not paid spending.
- [Georgia Archives local schedules](https://www.georgiaarchives.org/records/localgov_print_all/) — Find the agency’s vocabulary for vouchers, card records, checks, EFTs, and more.
- [foiatool](https://github.com/danem/foiatool) — Search public NextRequest releases before requesting the same records again.

### Track votes, contracts, and amendments

- [Merced Agenda Watch](https://github.com/wdwatkins/merced-agenda-watch/blob/master/spec.md) — Read the actual Claude watch instructions for budgets, debt, development-authority meetings, and other named topics.
- [CommissionWatch](https://github.com/nickallevato/commissionwatch) — Detect revised packets and keep the exact document behind a claim.
- [Civic Radar](https://github.com/Civic-Radar/civicradar-project) — Inspect a student prototype for CivicClerk document collection and Claude-assisted summaries.
- [ProPublica’s New Jersey police-contract methodology](https://www.propublica.org/article/how-we-found-pricey-provisions-in-new-jersey-police-contracts) — Find similar clauses across agreements and verify the matches against originals.

### Reconcile and publish

- [CUPIDS Lab Data Liberation](https://github.com/CUPIDS-Lab/data-liberation-skill/blob/main/SKILL.md) — Turn a messy release into documented data without silently discarding failed rows.
- [MFAS extraction notes](https://github.com/oc-accountability/MFAS/blob/main/docs/EXTRACTION_NOTES.md) — Learn why a good-looking OCR table still has to reconcile to its printed totals.
- [Tempe purchasing-card and AP audit](https://www.tempe.gov/home/showpublisheddocument/113010/638822985641000000#page=14) — See why it matters to compare purchasing-card and check-register records.
- [Databook](https://github.com/sarapis/databook) · [Public answer key](https://databook.nyc/sites/ops/ai/test-questions) — Study searchable public spending, separate procurement stages, and examples the tool should decline to answer.
- [Sahan Journal’s charter-school investigation](https://sahanjournal.com/inside-sahan-journal/minnesota-charter-schools-ai-tools-investigative-reporting/) — Pair source collection, deterministic scripts, and AI-assisted review rather than relying on a model alone.

## Inclusion and scope

The main case list focuses on U.S. cities, counties, school districts, and special districts. Foundational software and official state guides are included for what they let you do with local records. The research series also surfaced federal and international examples; those are preserved separately. Each item is a link and description, not an endorsement or an assertion of misconduct. Upstream code and materials keep their original licenses. This project is not affiliated with the sources it lists.
