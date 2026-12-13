# Awesome Local Government Accountability

**A public field guide and toolkit for finding out where local tax dollars go.** Use it to get the records, follow payments, and show your work. It’s for residents, reporters, and anyone who has looked at a city budget and wondered, “Who actually got the money?”

## What citizens and AI found in Austin

ATX Data, a local citizen researcher, asked Austin for its city credit-card records and got **258,850 individual transactions**. Instead of seeing a single spending total, he could see each charge. He spotted one company receiving repeated payments just under $3,000. He and Lance McNeill of Arclight Action used several AI tools, including Grok and ChatGPT, to look for patterns and double-check the results. Then they checked the company’s ownership against state business records. **One city card. 83 charges. $215,800 to a company the cardholder owned.** A spreadsheet could show who was paid; the business filing showed who owned the company. [Austin Current independently reported](https://austincurrent.org/2026/12/09/austin-audit-investigation-credit-card-payments/) that the administrator resigned and investigations opened. Those are documented payments and a reported investigation, not a fraud verdict.

**The part worth copying:** Get the row-level data, have AI help find a pattern, and check the lead against a second source that establishes something the spreadsheet cannot. In Austin, that second source was the business registry. [Read how the investigators did it](https://www.arclightaction.com/insights/you-got-caught-by-grok-bot).

## The $9,284.80 quote

*By Elliot Pierce*

In September 2025, I asked Walker County for existing financial reports: general ledger detail, revenues and expenditures, a trial balance, a chart of accounts, and the check register. The same request also included personnel reports. The county's estimate for the package was **$9,284.80**. That was a quote for the full package, not the price of the payment register alone. Some personnel material may require redaction. That still leaves a rather ordinary question: Why is a county check register so damn hard to see? [I wrote about the request and the quote here](https://www.elliotpierce.net/p/what-could-walker-county-do-in-1949).

In a separate records fight, I had to sue after the government told me a record didn’t exist. I believe that answer was a lie. That’s my account of what happened, not a finding I’m attributing to a judge. The practical lesson is the one I'd pass along: save the exact denial and whatever shows the record existed. “No responsive records,” “we don't have it,” and “we're withholding it” are three different answers. Don’t let anyone quietly trade one for another.

I made a parody called **Lifestyles of the Dishonest and Shameless** about the fee quote. Picture a breathless luxury-TV host unveiling the forbidden treasures of Walker County: revenues, expenditures . . . and a check register. For $9,284.80, I thought the least they could do was throw in a yacht.

[![Watch Lifestyles of the Dishonest and Shameless on YouTube](https://i.ytimg.com/vi/Leh-r0HRCQM/hqdefault.jpg)](https://youtu.be/Leh-r0HRCQM)

[Watch the parody on YouTube](https://youtu.be/Leh-r0HRCQM).

A **check register** is a list of payments a government issued. It generally gets you closer to the question a budget can’t answer: who got paid, when, and how much? It still may not tell you what was delivered, which is why you might ask for an invoice or contract next.

In the Georgia local governments I cover, a budget or audit is much easier to find than a downloadable list of who got paid. I've seen elected boards get totals without routinely getting a check register or a vendor-by-vendor breakdown. That’s my experience, not a statewide count. [Augusta](https://www.augustaga.gov/1289/Check-Register) and [Monroe County](https://www.monroecoga.org/document/08-12-2025-check-register/) show what publishing the register looks like.

These days, I start with one question, one existing report, and one date range. I use GrokBot to tighten the request, compare the answer with what I actually asked, and catch the missing attachment. I keep the send button. If Elon ever puts it in an Optimus body, first assignment: find the export button. Second assignment: bring a stapler.

**Take it with you:** [My seven-step Georgia playbook](docs/elliot-pierce-workflow.md) · [Copy the GrokBot prompt](templates/grokbot-records-triage.md)

[How to use this toolkit](#how-to-use-this-toolkit) · [Try a first investigation](#try-a-first-investigation) · [Browse by task](#browse-by-task)

## How to use this toolkit

An **Awesome list** is a curated directory. This one also gives you a process to follow and documents you can copy. You don’t need to install software, know how to code, or use AI to get started. Open the links here and pick the tool that fits the question you have.

| What you’ll find | What it’s for |
| --- | --- |
| [Public-records request template](templates/records-request.md) | A draft you can edit and send to the office that keeps the records. A public-records request asks for records the agency already has, such as a spreadsheet of payments or a signed contract. |
| [GrokBot prompt](templates/grokbot-records-triage.md) | Text you can copy into an AI chat to help narrow a request or figure out what an agency’s reply did and didn’t answer. You review the draft and send it yourself. |
| [Evidence ledger](templates/evidence-ledger.csv) | A blank spreadsheet you can open in Excel or Sheets. Keep one entry for each piece of evidence, with the source, exact page or row, amount, and what it proves or leaves unresolved. |
| [Agent skills](docs/agent-skills.md) | Reusable instructions in files called `SKILL.md`. They tell a compatible AI tool how to do jobs such as extracting a budget table or checking totals. Read the instructions first; you can also use them as manual checklists. |
| [Case studies](docs/case-studies.md) and [training](docs/guides-and-training.md) | Real projects to learn from, alongside audits and prototypes labeled separately. See which records people used, what the tools actually did, and where the evidence stopped. |
| [GitHub repository directory](docs/repositories.md) | A catalog of 150 projects, from open checkbooks you can study to software for monitoring agendas and cleaning data. Each entry says what it is useful for. Don’t install all 150; most readers only need one example or tool at a time. |

## Try a first investigation

Say a county board approves **up to $100,000** to repave a road. How much did the vendor actually get? Here’s the difference between the documents you might find. The numbers are illustrative.

| Record | What you can say |
| --- | --- |
| Board vote authorizing up to $100,000 | The board approved a spending limit. It doesn’t say a dollar went out. |
| Invoice for $62,000 | The vendor billed $62,000. |
| Check or electronic payment entry for $58,000 | The county issued $58,000. The difference could be retained until completion, an adjustment, or a separate payment. Check the other records before drawing a conclusion. |
| Inspection or acceptance record | The county documented what it accepted. If your question is whether a payment cleared, you need separate evidence of that too. |

1. **Pick one payer, one vendor, and one month.** The county, its development authority, and a water utility can all touch the same project and keep different books. Start with the office that issued the payment.
2. **Look online, then ask for the missing record.** Start with the register, board packets, or a public spending portal. Ask for the report in its existing electronic format, preferably CSV or Excel if available. An “export” is simply a file pulled from the agency’s system.
3. **Keep the original files and match them.** Use a check, invoice, purchase order, or contract number where possible. One check can show up on several spreadsheet rows. Check for canceled payments, credits, and reversals before adding anything up.
4. **Use AI to find leads and do the first pass.** It can pull tables from PDFs, compare records, flag odd patterns, or suggest the next document. Ask it for a page or row for each claim. Verify the numbers against the original and leave anything it can’t read unresolved. [Test the workflow on a known answer first](docs/answer-key.md).
5. **Publish what readers can verify.** Link the records, say what you still don’t know, give named people a chance to respond to serious allegations, and make corrections where readers will see them. The [full field guide](docs/field-guide.md) covers each step in more detail.

> **First request to adapt:** Please provide the existing vendor payment register for [agency] for [month and year], in its existing electronic format if available. If you expect a charge, please send me the estimate and explain what work it includes before proceeding.
>
> **Georgia note:** The [first-quarter-hour rule](https://law.georgia.gov/opinions/2012-5) bars charging for the first 15 minutes of staff time. A narrower request can reduce the work; it doesn’t guarantee a free response or a fresh allowance for each related submission. Requests to local governments are governed by state law, not federal FOIA. Check the rules where you live.

## Browse by task

- **Watch meetings and catch changes.** [Merced Agenda Watch](https://github.com/wdwatkins/merced-agenda-watch/blob/master/spec.md) shows a workflow for finding relevant items in board packets before a vote. [CommissionWatch](https://github.com/nickallevato/commissionwatch) is useful for watching for changes to posted documents. A packet explains what was proposed; a vote or signed agreement shows what actually happened.
- **Turn scans into rows.** Start with [CUPIDS Lab Data Liberation](https://github.com/CUPIDS-Lab/data-liberation-skill/blob/main/SKILL.md) for a process to extract and document data. The [MFAS extraction notes](https://github.com/oc-accountability/MFAS/blob/main/docs/EXTRACTION_NOTES.md) show why you should compare the extracted rows with printed totals before trusting them.
- **Check card and vendor payments.** [Tempe’s purchasing-card and accounts-payable audit](https://www.tempe.gov/home/showpublisheddocument/113010/638822985641000000#page=14) shows why it helps to compare the two payment systems. The [Local Spending Evidence Trail skill](skills/local-spending-evidence/SKILL.md) is a copyable process for doing your own check without letting a suspicious pattern become an unsupported claim.
- **Build or borrow a searchable public checkbook.** [NYC Databook](https://github.com/sarapis/databook) is an example of turning procurement records into something readers can search. Its [AI test questions](https://databook.nyc/sites/ops/ai/test-questions) help show what an answer should and shouldn’t claim.
- **See how other investigators did it.** The [California police-contract project](https://policeaispending.org/) shows how citizens gathered and extracted contracts across agencies. [Sahan Journal’s charter-school investigation](https://sahanjournal.com/inside-sahan-journal/minnesota-charter-schools-ai-tools-investigative-reporting/) shows how reporters combined public filings, scripts, and AI-assisted review.

**Full collection:** [All 150 repos by category](docs/repositories.md) ([spreadsheet](data/repositories.csv)) · [22 AI skills](docs/agent-skills.md) · [Case studies](docs/case-studies.md) · [Guides, training, and videos](docs/guides-and-training.md) · [Resource links spreadsheet](data/resource-links.csv)

## Scope and corrections

The collection focuses on U.S. local government. It distinguishes documented investigations from prototypes, experiments, and unresolved leads. [Federal and international material used for comparison](docs/comparative-notes.md) is supplementary. Listing a tool is not an endorsement; upstream projects keep their own licenses.

[Suggest a resource or report a correction](CONTRIBUTING.md) · [License for original material](LICENSE.md)
