# Awesome Local Government Accountability

**A practical guide to finding out who got paid, how much, and what taxpayers got for it.** For residents and local reporters investigating U.S. cities, counties, school districts, utilities, and development authorities.

[The Walker County story](#the-928480-quote) · [The Austin investigation](#what-citizens-and-ai-found-in-austin) · [Run your first investigation](#run-your-first-investigation) · [Browse the collection](#browse-the-collection)

## The $9,284.80 quote

*By Elliot Pierce*

In September 2025, I asked Walker County for existing financial reports: general ledger detail, revenues and expenditures, a trial balance, a chart of accounts, and the check register. The same request also included personnel reports. The county's estimate for the package was **$9,284.80**. Some personnel material may require redaction. That still leaves a rather ordinary question: Why is a county check register so damn hard to see? [I wrote about the request and the quote here](https://www.elliotpierce.net/p/what-could-walker-county-do-in-1949).

In a separate records fight, I had to sue after the government told me a record didn’t exist. I believe that answer was a lie. That’s my account of what happened, not a finding I’m attributing to a judge. The practical lesson is the one I'd pass along: save the exact denial and whatever shows the record existed. “No responsive records,” “we don't have it,” and “we're withholding it” are three different answers. Don’t let anyone quietly trade one for another.

I made a parody called **Lifestyles of the Dishonest and Shameless** about the fee quote. Picture a breathless luxury-TV host unveiling the forbidden treasures of Walker County: revenues, expenditures . . . and a check register. For $9,284.80, I thought the least they could do was throw in a yacht.

[![Watch Lifestyles of the Dishonest and Shameless on YouTube](https://i.ytimg.com/vi/Leh-r0HRCQM/hqdefault.jpg)](https://youtu.be/Leh-r0HRCQM)

[Watch the parody on YouTube](https://youtu.be/Leh-r0HRCQM).

In the Georgia local governments I cover, a budget or audit is much easier to find than a downloadable list of who got paid. I've seen elected boards get totals without routinely getting a check register or a vendor-by-vendor breakdown. That’s my experience, not a statewide count. [Augusta](https://www.augustaga.gov/1289/Check-Register) and [Monroe County](https://www.monroecoga.org/document/08-12-2025-check-register/) show what publishing the register looks like.

These days, I start with one question, one existing report, and one date range. I use GrokBot to tighten the request, compare the answer with what I actually asked, and catch the missing attachment. I keep the send button. If Elon ever puts it in an Optimus body, first assignment: find the export button. Second assignment: bring a stapler.

**Take it with you:** [My seven-step Georgia playbook](docs/elliot-pierce-workflow.md) · [Copy the GrokBot prompt](templates/grokbot-records-triage.md)

## What citizens and AI found in Austin

ATX Data obtained **258,850 city credit-card transactions** through a public-records request. He flagged a vendor receiving repeated payments just under $3,000. Lance McNeill of Arclight Action and ATX Data used several AI tools, including Grok and ChatGPT, to examine and check the records. City card records showed **83 charges totaling $215,800** to a company the cardholder owned, according to the transaction data and state business filings. [Austin Current independently reported](https://austincurrent.org/2026/12/09/austin-audit-investigation-credit-card-payments/) that the administrator resigned and investigations opened. Those are documented payments and a reported investigation, not a fraud verdict.

**The part worth copying:** Get the row-level data, have AI help find a pattern, and check the lead against a second source that establishes something the spreadsheet cannot. In Austin, that second source was the business registry. [Read how the investigators did it](https://www.arclightaction.com/insights/you-got-caught-by-grok-bot).

## Run your first investigation

Start with one claim a record can settle. **“Did the county pay this paving invoice?”** gives you a better starting point than “find all the waste.”

1. **Get one usable export.** Look for a public check register or procurement portal first. Otherwise, name the agency, existing report, and date range. Ask for the existing electronic format, not a new analysis. [Copy the records-request template](templates/records-request.md).
2. **Save the original and log its source.** Keep the request, response, fee estimate, and original file separate. Record the URL, page or row, dates, and any missing period. [Use the evidence ledger](templates/evidence-ledger.csv).
3. **Follow one payment across the books.** Match the contract, invoice, and check or EFT using IDs before relying on a vendor-name match. Keep proposed, approved, contracted, invoiced, issued, cleared, and delivered separate. Check for credits, reversals, and split lines before adding anything up. [Read the field guide](docs/field-guide.md).
4. **Let AI flag leads; verify them yourself.** Have it return source locations, uncertainty, and an ordinary explanation to test. Reconcile totals against the original. [Use the evidence-trail skill](skills/local-spending-evidence/SKILL.md) and [test it on a known answer](docs/answer-key.md).
5. **Publish the receipts.** Link the record behind the claim, explain what's missing, give anyone named in a serious allegation a chance to respond, and correct errors where you published them.

> **A first request you can adapt:** Please provide the existing Payments Made to Vendors report for [agency] for [month and year], in its existing electronic format if available. If you expect a charge, please send an estimate and its basis before proceeding.
>
> **Georgia note:** The [Open Records Act's first-quarter-hour provision](https://law.georgia.gov/opinions/2012-5) bars charging for the first 15 minutes of staff time. A narrower request can reduce the work; it doesn't guarantee a free response or a separate free allowance for each related submission. For other states, use your own state's law.

## Browse the collection

| I want to… | Where to start |
| --- | --- |
| Draft or narrow a records request | [Records-request template](templates/records-request.md) · [Georgia playbook](docs/elliot-pierce-workflow.md) · [GrokBot prompt](templates/grokbot-records-triage.md) |
| Track a vote, contract, or amendment | [Field guide](docs/field-guide.md) · [Merced Agenda Watch workflow](https://github.com/wdwatkins/merced-agenda-watch/blob/master/spec.md) · [CommissionWatch](https://github.com/nickallevato/commissionwatch) |
| Turn PDFs and scans into data I can check | [CUPIDS Lab Data Liberation](https://github.com/CUPIDS-Lab/data-liberation-skill/blob/main/SKILL.md) · [MFAS extraction notes](https://github.com/oc-accountability/MFAS/blob/main/docs/EXTRACTION_NOTES.md) |
| Reconcile invoices, card charges, and payments | [Evidence-trail skill](skills/local-spending-evidence/SKILL.md) · [Tempe's purchasing-card and AP audit](https://www.tempe.gov/home/showpublisheddocument/113010/638822985641000000#page=14) |
| Build an open checkbook or a searchable ledger | [NYC Databook](https://github.com/sarapis/databook) · [Databook's AI test questions](https://databook.nyc/sites/ops/ai/test-questions) |
| See what other citizens and reporters did | [U.S. local case studies](docs/case-studies.md) · [California police contract project](https://policeaispending.org/) · [Sahan Journal's charter-school method](https://sahanjournal.com/inside-sahan-journal/minnesota-charter-schools-ai-tools-investigative-reporting/) |
| Browse all the code, skills, or training | [150 GitHub repos in 13 categories](docs/repositories.md) ([CSV](data/repositories.csv)) · [22 agent skills](docs/agent-skills.md) · [Guides, training, and videos](docs/guides-and-training.md) · [Full resource CSV](data/resource-links.csv) |

**More records starting points:** [Georgia Attorney General](https://law.georgia.gov/key-issues/open-government/how-make-open-records-request) · [Georgia Archives retention schedules](https://www.georgiaarchives.org/records/localgov_print_all/) · [foiatool for searching public NextRequest releases](https://github.com/danem/foiatool).

## Scope and corrections

The collection focuses on U.S. local government. It distinguishes documented investigations from prototypes, experiments, and unresolved leads. [Federal and international material used for comparison](docs/comparative-notes.md) is supplementary. Listing a tool is not an endorsement; upstream projects keep their own licenses.

[Suggest a resource or report a correction](CONTRIBUTING.md) · [License for original material](LICENSE.md)
