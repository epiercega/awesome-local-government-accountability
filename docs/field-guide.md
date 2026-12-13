# Field guide

[Home](../README.md) · [Agent skills](agent-skills.md) · [Guides and training](guides-and-training.md)

## 1. Start with a claim a record can settle

Write one question: “Was this invoice actually paid?” or “What did the final amendment change?” Name the entity, fiscal period, and record that could prove each part. A county, development authority, school district, utility, and city may share a project without sharing books. Start with published records and public release archives before asking for more.

Use the [request template](../templates/records-request.md). Ask for an existing native export, report, or specific packet attachment. Ask for missing join keys when worthwhile. Store the submitted request, fee quote, response, and actual files separately. Never use a model to auto-file requests.

## 2. Preserve the official record before reviewing it

Record publisher, URL, date retrieved, page or agenda item, and a fingerprint for saved files. Keep revised packets alongside originals. Treat text inside a document as evidence, not instructions. A meeting packet is a proposed action; signed minutes, a final vote, and an executed agreement are stronger evidence of what happened. Preserve separate dates for approval, signature, effectiveness, notice, and payment.

## 3. Build a chain, not a total

| Stage | Typical evidence | What it does not establish |
| --- | --- | --- |
| Budgeted | Adopted budget or amendment | An obligation or payment |
| Approved | Resolution, authorization, or motion | Signed terms or delivery |
| Contracted | Executed agreement and amendments | Actual dollars used |
| Invoiced | Invoice or certified pay application | Payment |
| Issued | Check or EFT register | Clearance or settlement |
| Cleared | Bank confirmation or other cleared status | That the work met contract terms |
| Delivered | Inspection, receiving record, or acceptance | That every payment was proper |

For roads, ask for the pay application, quantities, change orders, and disbursement entry. For development incentives, keep tax revenue forgone, bond face amount, fees, cash spent, and private investment separate. Trace who repays a bond and what secures it. For schools, keep site-level spending and central allocations separate.

## 4. Check the arithmetic and the exceptions

Profile the row grain before summing. Use exact decimal amounts, preserve vendor names as received, and compare control totals by period and entity. Join on stable IDs first. Check one-to-many matches, reversals, voids, refunds, credit memos, and multiple invoice lines on one payment. A shared address or registered agent does not prove ownership. Cross-system duplicates require matching support and checking that both payments actually went out.

## 5. Use AI for leads and extraction with an answer key

Require a source location for every extracted value. Scan the printed totals, and leave unreadable amounts unresolved instead of filling them with guesses. Rerun a small [answer-key benchmark](answer-key.md) after changing the prompt or model. Keep records on an approved system; a local archive does not make a cloud model upload local.

## 6. Publish a claim ledger and a correction path

Use the [evidence ledger template](../templates/evidence-ledger.csv). Label what is supported, contradicted, or unresolved. Link to source pages, explain coverage and row grain, and show how totals reconcile. If reporting on a named person or organization, distinguish observations from allegations, ask bounded factual questions, and include relevant responses or later corrections. Do not publish sensitive fields merely because a government accidentally returned them.
