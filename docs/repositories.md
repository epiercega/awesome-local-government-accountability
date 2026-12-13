# Repository directory

[Home](../README.md) · [Download CSV](../data/repositories.csv)

150 distinct GitHub repositories. **Local** means a project or worked example; **Reference** includes comparison data or training adjacent to the local beat; **Tool** is reusable infrastructure. **Historical** and **Archived** entries can be good design references without being suitable to deploy. Links and documentation were screened in the research pass; code was not installed or executed.

## Contents

- [Payments and procurement](#payments-and-procurement) (15)
- [Audit and budget](#audit-and-budget) (12)
- [Meetings and packets](#meetings-and-packets) (27)
- [Records acquisition](#records-acquisition) (14)
- [Schools](#schools) (7)
- [Land, incentives and debt](#land-incentives-and-debt) (6)
- [Reporting case files](#reporting-case-files) (9)
- [Contract data standards](#contract-data-standards) (9)
- [Document extraction](#document-extraction) (17)
- [Entity and document investigations](#entity-and-document-investigations) (9)
- [Matching and audit tests](#matching-and-audit-tests) (12)
- [Reporter workflow](#reporter-workflow) (3)
- [Analysis and publication](#analysis-and-publication) (10)

## Payments and procurement

- [sarapis/databook](https://github.com/sarapis/databook) — Build cross-linked vendor, contract and expenditure pages with DuckDB and Parquet. **Start with:** api/extractors/checkbook_spending.py. _Local._
- [harjotsandhu24/city-of-chicago-contract-analysis](https://github.com/harjotsandhu24/city-of-chicago-contract-analysis) — Separate contracts and modifications; preserve a frozen data snapshot. **Start with:** SQL, validation, and reproducibility notes. _Local._
- [osman-abdelmagid/sf-vendor-audit](https://github.com/osman-abdelmagid/sf-vendor-audit) — Repeat vendor/amount and reversal screens on SF purchase-order summaries; flags not findings. **Start with:** sql/03_audit_queries.sql. _Local._
- [patrickryankenneth/civic-data-pipeline](https://github.com/patrickryankenneth/civic-data-pipeline) — Turn Tempe's public Power BI procurement dashboard into structured rows; preserve master vs history. **Start with:** ingest/extract_contracts.py. _Local._
- [datadesk/checkbook-la-watchdog](https://github.com/datadesk/checkbook-la-watchdog) — Historical LA newsroom snapshots and a model for recording what changed. **Start with:** CSV and JSON archive; change notes. _Local · Archived._
- [StickyHashTr33/tx-surveillance-watch](https://github.com/StickyHashTr33/tx-surveillance-watch) — Track named tech and vendors across Texas local solicitations, agendas and awards. **Start with:** keywords.py and scrapers/. _Local._
- [BetaNYC/nyc-record-mcp](https://github.com/BetaNYC/nyc-record-mcp) — Keep procurement notice, award and payment as separately queryable events. **Start with:** README tool definitions. _Local._
- [NYCComptroller/Checkbook](https://github.com/NYCComptroller/Checkbook) — Inspect the official platform's treatment of spending, contracts, payroll, budgets and revenue. **Start with:** Repository documentation and source. _Local._
- [BetaNYC/nyc-checkbook-mcp](https://github.com/BetaNYC/nyc-checkbook-mcp) — Wrap public payment and contract APIs as separate read-only AI tools. **Start with:** README and tool schemas. _Local._
- [codeforanchorage/anchorage-checkbook-mcp](https://github.com/codeforanchorage/anchorage-checkbook-mcp) — Study a checkbook connector and its handling of quirks in municipal data. **Start with:** README and public API tools. _Local._
- [Raylytics/louisville-open-data-expenditure-bot](https://github.com/Raylytics/louisville-open-data-expenditure-bot) — Review generated SQL over an actual city checkbook and test exclusions for accounting artifacts. **Start with:** README and AI query path. _Local._
- [BenAttanasio/Austin-Accountability-Tracker](https://github.com/BenAttanasio/Austin-Accountability-Tracker) — Study deterministic screens and optional Claude review; independent prototype, not Arclight's code. **Start with:** README and risk rules. _Local._
- [opensavannah/openprocure](https://github.com/opensavannah/openprocure) — Compare procurement thresholds across agencies; verify current Georgia policies with the adopted source. **Start with:** README and threshold source data. _Local._
- [ritunjaym/municipal-bid-tracker](https://github.com/ritunjaym/municipal-bid-tracker) — Study examples for discovering bid notices across California municipal sites. **Start with:** README and scraper examples. _Local._
- [HarryBrisson/ward-wise-menu-data](https://github.com/HarryBrisson/ward-wise-menu-data) — Geocode Chicago aldermanic menu projects and carry source citations per row. **Start with:** Data and source links. _Local._

## Audit and budget

- [oc-accountability/MFAS](https://github.com/oc-accountability/MFAS) — Audit PDF to public financial workbook; OCR figures must reconcile to printed totals. **Start with:** Audit tests, extraction notes, source register. _Local._
- [BetaNYC/New-York-City-Budget](https://github.com/BetaNYC/New-York-City-Budget) — Reconcile discretionary funding PDF tables and join to awards or payments by EIN. **Start with:** DATA-DICTIONARY.md, data/DISCLOSURE-AUDIT.md. _Local._
- [Allen-Lab-for-Democracy-Renovation/Open-Book](https://github.com/Allen-Lab-for-Democracy-Renovation/Open-Book) — Convert finance spreadsheets to a town budget portal; Sutton MA example. **Start with:** Finance staff guide and tutorial. _Local._
- [StrongTownsChicago/chicago-budget-explorer](https://github.com/StrongTownsChicago/chicago-budget-explorer) — Show trade-offs and validate cross-year budget hierarchy before publication. **Start with:** pipeline/ and frontend/. _Local._
- [openoakland/openbudgetoakland](https://github.com/openoakland/openbudgetoakland) — Explain Oakland's budget process with actual local budget visualizations. **Start with:** README and budget visualizations. _Local._
- [CityOfPhiladelphia/open-budget](https://github.com/CityOfPhiladelphia/open-budget) — Study an official city operating budget visualization and data presentation. **Start with:** README and data assets. _Local · Archived._
- [BetaNYC/nyc-budget-viz](https://github.com/BetaNYC/nyc-budget-viz) — Compare original appropriations with modifications rather than equating budget versions. **Start with:** README's timing and fiscal-year notes. _Local · Archived._
- [agbaber/marblehead](https://github.com/agbaber/marblehead) — See a resident-built workflow for municipal finances and budget storytelling. **Start with:** README and project source. _Local._
- [civilytics/uscogdata](https://github.com/civilytics/uscogdata) — Build long-run county or municipal fiscal comparisons; distinguish expenditures from intergovernmental transfers. **Start with:** total-spending vignette. _Comparison._
- [govwiki/SingleAuditRepo](https://github.com/govwiki/SingleAuditRepo) — Historical example of indexing local single-audit PDFs under consistent identifiers. **Start with:** README and fetch scripts. _Comparison · Historical example._
- [datamade/look-at-cook](https://github.com/datamade/look-at-cook) — Historical Cook County visualization model for separating budget overview from deeper line items. **Start with:** README and application source. _Local · Historical example._
- [hackoregon/team-budget](https://github.com/hackoregon/team-budget) — Historical Portland budget backend code; useful for normalizing bureaus and publishing fiscal data to a civic frontend. **Start with:** README and API schema. _Local · Historical example._

## Meetings and packets

- [nickallevato/commissionwatch](https://github.com/nickallevato/commissionwatch) — Hash Bozeman/Gallatin documents and identify republished packets; human review before publication. **Start with:** docs/ADAPTERS.md and tests. _Local._
- [wdwatkins/merced-agenda-watch](https://github.com/wdwatkins/merced-agenda-watch) — Copy a real Claude watch spec for municipal finance, debt, fees and votes. **Start with:** spec.md and dated reports. _Local._
- [Civic-Radar/civicradar-project](https://github.com/Civic-Radar/civicradar-project) — Prototype to ingest CivicClerk attachments and summarize them with Claude. **Start with:** lib/retrieval/runTownRetrieval.ts. _Local._
- [Tostino/civic-watch](https://github.com/Tostino/civic-watch) — Go from source meetings to speaker-attributed excerpts and recording links, as used in Pasco County. **Start with:** README and extraction workflow. _Local._
- [lacrx/yimby.watchdog](https://github.com/lacrx/yimby.watchdog) — Extract fiscal impacts, motions and votes from municipal packets; Oceanside examples. **Start with:** agencies.yaml and civic-pipeline. _Local._
- [zachurban/housing-policy-monitor](https://github.com/zachurban/housing-policy-monitor) — Structure spoken funding proposals and Legistar attachments, with a Lakewood example. **Start with:** meeting_ingestion_pipeline.py. _Local._
- [Actalux/actalux](https://github.com/Actalux/actalux) — Study Clayton, Missouri's exact-quote evidence approach; production use requires a commercial license. **Start with:** README sourcing rules and LICENSE. _Local._
- [BetaNYC/hearings-transcripts](https://github.com/BetaNYC/hearings-transcripts) — Download speaker-attributed hearings and inspect how original files are paired with transcripts. **Start with:** README and data access. _Local._
- [ChrisRoyse/City-Council-Meeting-Analyzer](https://github.com/ChrisRoyse/City-Council-Meeting-Analyzer) — Manhattan, Kansas multi-agent transcript analysis; use it to design a test set, not certify statements. **Start with:** README and agent workflow. _Local._
- [EmpoweredVote/on-the-record](https://github.com/EmpoweredVote/on-the-record) — Try a Colab workflow for council audio transcription, diarization and speaker identification. **Start with:** README and Colab notebook. _Local._
- [semiagenticRob/civic-transparency-tool](https://github.com/semiagenticRob/civic-transparency-tool) — Watch CivicClerk and YouTube together and produce analyzable meeting output. **Start with:** CLAUDE.md and dashboard output. _Local._
- [City-Bureau/city-scrapers](https://github.com/City-Bureau/city-scrapers) — Normalize meeting times, bodies and places across platforms before indexing attachments. **Start with:** README and city scrapers. _Local._
- [biglocalnews/civic-scraper](https://github.com/biglocalnews/civic-scraper) — Build repeatable agenda and minute downloads for newsroom ingestion. **Start with:** docs/install.md and provider adapters. _Local._
- [civicband/clerk-fetchers](https://github.com/civicband/clerk-fetchers) — Compare clerk-site adapters and fixtures for a public meeting corpus. **Start with:** CONTRIBUTING.md. _Local._
- [CouncilDataProject/cdp-scrapers](https://github.com/CouncilDataProject/cdp-scrapers) — Reuse Legistar test cases and workarounds for missing session video fields. **Start with:** README and municipal examples. _Local._
- [CouncilDataProject/cdp-backend](https://github.com/CouncilDataProject/cdp-backend) — Study a local meeting ingestion and search architecture. **Start with:** README and pipeline. _Local._
- [datamade/nyc-councilmatic](https://github.com/datamade/nyc-councilmatic) — Cross-link NY council matters, votes and meeting records using structured data. **Start with:** README and Legistar integration. _Local._
- [opencivicdata/scrapers-us-municipal](https://github.com/opencivicdata/scrapers-us-municipal) — Legacy city legislature scrapers; source identification patterns more useful than a turnkey install. **Start with:** Municipal adapter directories. _Local · Historical example._
- [Brandi-Kinard/civicdigest](https://github.com/Brandi-Kinard/civicdigest) — Small local model and training example for rewriting council minutes; verify summaries against originals. **Start with:** README and training code. _Local._
- [alta01/georgetown-records](https://github.com/alta01/georgetown-records) — Independent Kentucky index linking budgets, boards, development and council activity. **Start with:** README and source directory. _Local._
- [akcho/la-council-scraper](https://github.com/akcho/la-council-scraper) — Collect Los Angeles agenda records and create summaries of PDFs and video. **Start with:** README and output structure. _Local._
- [BetaNYC/nyc-council-mcp](https://github.com/BetaNYC/nyc-council-mcp) — Expose votes, legislation, hearings and committees to AI via a read-only connector. **Start with:** README tool definitions. _Local._
- [CivicWork/municipal-webmcp](https://github.com/CivicWork/municipal-webmcp) — Prototype structured browser access to Legistar and Municode; inspect permissions before use. **Start with:** README and extension manifest. _Local._
- [openai/whisper](https://github.com/openai/whisper) — Transcribe public meetings while preserving segment timestamps for follow-up. **Start with:** README and transcription output. _Reusable._
- [m-bain/whisperX](https://github.com/m-bain/whisperX) — Align transcripts to audio and add diarization; independently verify speaker names. **Start with:** README and alignment examples. _Reusable._
- [pyannote/pyannote-audio](https://github.com/pyannote/pyannote-audio) — Identify speaker turns in long recordings; diarization does not identify people by name. **Start with:** README and pretrained pipeline notes. _Reusable._
- [MyTownRepo/mytown-data](https://github.com/MyTownRepo/mytown-data) — Query U.S. portion of meeting and roll-call dataset; it also includes Canada, so filter jurisdiction. **Start with:** README and citation fields. _Comparison._

## Records acquisition

- [danem/foiatool](https://github.com/danem/foiatool) — Find releases that are already public in NextRequest before drafting a repeat request. **Start with:** README public portal example. _Reusable._
- [MuckRock/foia-log-explorer-standardizer](https://github.com/MuckRock/foia-log-explorer-standardizer) — Normalize request logs without equating closed, no documents and released. **Start with:** standard-foia-log-format.md. _Reusable._
- [MuckRock/NICAR](https://github.com/MuckRock/NICAR) — Read the 2026 public-records notebook for DocumentCloud, MuckRock and Claude workflows. **Start with:** 2026-public-records-llm/. _Comparison._
- [JordanCoin/openfoia](https://github.com/JordanCoin/openfoia) — Keep a local case archive and use OCR and entity extraction; cloud AI mode has separate privacy implications. **Start with:** GUIDE.md and .claude-plugin/. _Reusable._
- [CivicTechAtlanta/open-data](https://github.com/CivicTechAtlanta/open-data) — Find Atlanta and Georgia source systems before writing a new collector. **Start with:** README data directory. _Reusable._
- [MuckRock/documentcloud](https://github.com/MuckRock/documentcloud) — Understand an established OCR, public archive and source-page delivery system. **Start with:** README and API/backend. _Reusable._
- [splitgraph/open-data-monitor](https://github.com/splitgraph/open-data-monitor) — Track disappearance/addition of government datasets; reuse snapshot metadata and diffs. **Start with:** README and implementation. _Reusable._
- [simonw/git-history](https://github.com/simonw/git-history) — Convert version history of regularly snapshotted records into a queryable audit trail. **Start with:** README and tracked JSON examples. _Reusable._
- [simonw/shot-scraper](https://github.com/simonw/shot-scraper) — Capture reproducible evidence of public portal views alongside original source files. **Start with:** README automation examples. _Reusable._
- [dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io) — Monitor public packet and dataset pages for changes; verify changes on the original source. **Start with:** README and watch filters. _Reusable._
- [ckan/ckanapi](https://github.com/ckan/ckanapi) — Discover and fetch data packages and metadata from local CKAN portals. **Start with:** README and API examples. _Reusable._
- [Esri/arcgis-rest-js](https://github.com/Esri/arcgis-rest-js) — Access public ArcGIS data services and records; distinguish service filters from full coverage. **Start with:** Query/features SDK docs. _Reusable._
- [MuckRock/API-examples](https://github.com/MuckRock/API-examples) — See official examples for downloading public documents and request records through the API. **Start with:** file.py and other scripts. _Reusable._
- [afeld/sodapy](https://github.com/afeld/sodapy) — Pull paginated Socrata datasets without depending on a dashboard's export buttons. **Start with:** README SODA examples. _Reusable._

## Schools

- [CalMatters/ca-esser-data](https://github.com/CalMatters/ca-esser-data) — Reproduce district-by-district relief amounts; compare allocations with local expenditures rather than treating them as the same. **Start with:** CSV and source notes. _Local._
- [philasdbudget/philasdbudget](https://github.com/philasdbudget/philasdbudget) — Turn school-budget PDFs into school-by-year rows; legacy code, not payment evidence. **Start with:** scripts/ and examplebudgets/. _Local · Historical example._
- [EdBuild/edbuildr](https://github.com/EdBuild/edbuildr) — Retrieve and align school district boundaries, enrollment and finance datasets. **Start with:** README and R documentation. _Comparison._
- [bellwetherorg/edfinr_data_cleaning](https://github.com/bellwetherorg/edfinr_data_cleaning) — Trace school-finance normalization and source definitions before ranking districts. **Start with:** README and cleaning scripts. _Comparison._
- [maowens-HI/school_finance](https://github.com/maowens-HI/school_finance) — Inspect an example of assembling a district finance panel from raw inputs. **Start with:** code/01_build_district_panel.do. _Comparison._
- [UrbanInstitute/education-data-package-r](https://github.com/UrbanInstitute/education-data-package-r) — Pull NCES district records and demographic denominators for fair peer comparisons. **Start with:** R package vignette and API identifiers. _Comparison._
- [EdBuild/edbuildmapr](https://github.com/EdBuild/edbuildmapr) — Map district finance and boundaries with realistic school-district cartography. **Start with:** README and mapping examples. _Comparison._

## Land, incentives and debt

- [philipayates/chicago2022TIF](https://github.com/philipayates/chicago2022TIF) — Map TIF district finance with a public collaborative example, tables and boundaries. **Start with:** TIF2022-Shiny.R and 2022_out.csv. _Local._
- [pipeworx-io/mcp-ca-debtwatch](https://github.com/pipeworx-io/mcp-ca-debtwatch) — Use California local issuance and follow-up disclosures as a bond workbook template; not a Georgia source. **Start with:** ca_debt_issue tool in README. _Comparison._
- [HackJerseyCity/jc-taxes](https://github.com/HackJerseyCity/jc-taxes) — Combine property tax source tables into a documented local tax application. **Start with:** DATA-SOURCES.md. _Local._
- [ccao-data/ptaxsim](https://github.com/ccao-data/ptaxsim) — Model Cook County property tax bills and isolate assumptions before applying a scenario elsewhere. **Start with:** R vignettes. _Local._
- [nycdb/nycdb](https://github.com/nycdb/nycdb) — Ingest and join city housing records for ownership, permits, litigation and enforcement work. **Start with:** README and dataset definitions. _Local._
- [ccedacero/nyc-property-intel](https://github.com/ccedacero/nyc-property-intel) — Read-only AI model for looking up ownership, liens and sales; NYC-specific, not a national index. **Start with:** README and tool list. _Local._

## Reporting case files

- [fivethirtyeight/police-settlements](https://github.com/fivethirtyeight/police-settlements) — See source releases behind a city settlement investigation, including Atlanta; don't rank cities with incomparable records. **Start with:** atlanta_ga/ and README cautions. _Local._
- [The-Baltimore-Banner/dscr-loan-investigation](https://github.com/The-Baltimore-Banner/dscr-loan-investigation) — Reconstruct a newsroom's links from real-estate filings to common investors. **Start with:** Code and reproduction notes. _Local._
- [mcclatchy-southeast/security_for_sale](https://github.com/mcclatchy-southeast/security_for_sale) — Explore reporting code for identifying single-family rental investors across North Carolina. **Start with:** README and linkage code. _Local._
- [khnews/2020-underfunded-under-threat-data](https://github.com/khnews/2020-underfunded-under-threat-data) — Reproduce a newsroom's comparisons of local public-health funding and staffing. **Start with:** README and coverage notes. _Comparison._
- [sfchronicle/police_pursuits](https://github.com/sfchronicle/police_pursuits) — Learn how a newsroom constructed a comparable file from local police records; not a spending dataset. **Start with:** README and documentation. _Local._
- [TheUpshot/Military-Surplus-Gear](https://github.com/TheUpshot/Military-Surplus-Gear) — Trace equipment transfers to local law agencies; distinguish transfer value from spending. **Start with:** README and original records. _Comparison._
- [invinst/chicago-police-data](https://github.com/invinst/chicago-police-data) — Learn from a public records pipeline joining multiple city police record series. **Start with:** README and source inventory. _Local._
- [lucyparsons/OpenOversight](https://github.com/lucyparsons/OpenOversight) — Review how public police records map to durable municipal entities and corrections. **Start with:** README and data model. _Local._
- [wraldata/job-promises-data](https://github.com/wraldata/job-promises-data) — Use a published newsroom methodology for comparing incentive press releases and outcomes by project; case is state-funded, with local project outcomes. **Start with:** Workbook, CSV, and methodology links. _Comparison._

## Contract data standards

- [open-contracting/infrastructure](https://github.com/open-contracting/infrastructure) — Model road and infrastructure projects separately from procurement contracts and milestones. **Start with:** Schema guidance and examples. _Reusable._
- [open-contracting/standard](https://github.com/open-contracting/standard) — Use a common schema to keep tender, award, contract and implementation distinct. **Start with:** Schema and worked examples. _Reusable._
- [open-contracting/kingfisher-collect](https://github.com/open-contracting/kingfisher-collect) — Study reliable collection of feeds with per-source adapters and durable raw snapshots. **Start with:** docs/spiders.rst. _Reusable._
- [open-contracting/kingfisher-process](https://github.com/open-contracting/kingfisher-process) — Design a reproducible path from collected contracting data to searchable releases and records. **Start with:** README and API docs. _Reusable._
- [open-contracting/lib-cove-ocds](https://github.com/open-contracting/lib-cove-ocds) — Validate procurement files before publishing them. **Start with:** README and validation interfaces. _Reusable._
- [open-contracting/ocdskit](https://github.com/open-contracting/ocdskit) — Convert, combine or inspect contracting releases from the command line. **Start with:** Examples and CLI docs. _Reusable._
- [open-contracting/cardinal-rs](https://github.com/open-contracting/cardinal-rs) — Run procurement red-flag indicators as a lead queue, not evidence of wrongdoing. **Start with:** Indicator definitions and CLI. _Reusable._
- [devgateway/oc-explorer](https://github.com/devgateway/oc-explorer) — Study linking tenders, awards and suppliers in a dedicated procurement UI. **Start with:** README and application code. _Reusable._
- [OpenDataServices/flatten-tool](https://github.com/OpenDataServices/flatten-tool) — Turn nested contracting JSON into flat tables without losing identifiers. **Start with:** Docs and worked examples. _Reusable._

## Document extraction

- [google/langextract](https://github.com/google/langextract) — Define structured fields and tie values to exact text spans for contracts and amendments. **Start with:** README source grounding examples. _Reusable._
- [MuckRock/documentcloud-azure-document-intelligence-ocr-addon](https://github.com/MuckRock/documentcloud-azure-document-intelligence-ocr-addon) — Run layout-aware OCR as a DocumentCloud add-on; check cloud data handling first. **Start with:** README and add-on definition. _Reusable._
- [hicksanalytics/ai-invoice-intelligence-agent](https://github.com/hicksanalytics/ai-invoice-intelligence-agent) — Extract invoice candidates, check totals, and gate export on human approval. Fixtures are fictional. **Start with:** data/sample_invoices and review workflow. _Reusable._
- [docling-project/docling](https://github.com/docling-project/docling) — Extract structured tables and layouts locally before asking a model to interpret an audit. **Start with:** README and examples. _Reusable._
- [datalab-to/marker](https://github.com/datalab-to/marker) — Convert complex PDFs into Markdown or JSON with layout and table support; check license terms. **Start with:** README, benchmark and license. _Reusable._
- [allenai/olmocr](https://github.com/allenai/olmocr) — Evaluate OCR on scans and table-heavy PDFs; read benchmark limitations. **Start with:** olmocr/bench and README. _Reusable._
- [ocrmypdf/OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) — Make scanned board packets searchable and retain source page sequence. **Start with:** Docs and command examples. _Reusable._
- [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract) — Run local OCR on rendered audit cells; compare captured figures to printed totals. **Start with:** README and page segmentation docs. _Reusable._
- [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) — Extract document layout and tables from images using OCR models. **Start with:** README and document parsing examples. _Reusable._
- [jsvine/pdfplumber](https://github.com/jsvine/pdfplumber) — Use page bounding boxes and visual debugging to repair ledger-table extraction. **Start with:** README table extraction examples. _Reusable._
- [tabulapdf/tabula-java](https://github.com/tabulapdf/tabula-java) — Extract tables from text-based PDFs in a script; not OCR for scans. **Start with:** README command line usage. _Reusable._
- [camelot-dev/camelot](https://github.com/camelot-dev/camelot) — Test different table extraction modes and export text-based tables. **Start with:** README quick start and tutorials. _Reusable._
- [py-pdf/pypdf](https://github.com/py-pdf/pypdf) — Split, rotate, and select PDF pages for reproducible extracts and page-level references. **Start with:** Docs on pages and text extraction. _Reusable._
- [pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF) — Render regions and collect source-page coordinates; check AGPL or commercial terms. **Start with:** README and documentation. _Reusable._
- [Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured) — Partition mixed releases (PDF, HTML, Word) into typed blocks for indexing. **Start with:** Partitioning examples. _Reusable._
- [567-labs/instructor](https://github.com/567-labs/instructor) — Enforce typed model output and validation for extraction jobs. **Start with:** Examples for Pydantic schemas. _Reusable._
- [datasette/datasette-extract](https://github.com/datasette/datasette-extract) — Investigate AI extraction into a database on selected non-sensitive samples; review all candidates. **Start with:** README and setup. _Reusable._

## Entity and document investigations

- [opensanctions/followthemoney](https://github.com/opensanctions/followthemoney) — Represent people, companies, ownership, assets and transactions in a sourceable evidence graph. **Start with:** Schema and matching docs. _Reusable._
- [opensanctions/nomenklatura](https://github.com/opensanctions/nomenklatura) — Manage entity resolution decisions and retain versioned links. **Start with:** README resolver examples. _Reusable._
- [opensanctions/yente](https://github.com/opensanctions/yente) — Use entity matching and search infrastructure on data you are authorized to process. **Start with:** README and API documentation. _Reusable._
- [ICIJ/datashare](https://github.com/ICIJ/datashare) — Index large document collections and their entities in a self-hosted investigation workspace. **Start with:** README and deployment docs. _Reusable._
- [openaleph/openaleph](https://github.com/openaleph/openaleph) — Search large public-record releases and cross-reference entities within collections. **Start with:** README and setup guide. _Reusable._
- [tomcardoso/watchdog](https://github.com/tomcardoso/watchdog) — Use newsroom-oriented document intelligence to locate evidence across larger releases. **Start with:** README instructions and examples. _Reusable._
- [dataresearchcenter/ftm-startkit](https://github.com/dataresearchcenter/ftm-startkit) — Work through a small, practical investigative entity pipeline. **Start with:** Template and mapping examples. _Reusable._
- [freelawproject/courtlistener](https://github.com/freelawproject/courtlistener) — Study searchable case, docket and opinion data; confirm local or missing records with court sources. **Start with:** README and API docs. _Reusable._
- [freelawproject/juriscraper](https://github.com/freelawproject/juriscraper) — Understand how courtroom metadata is collected and which sources differ in coverage. **Start with:** README and scraper directories. _Reusable._

## Matching and audit tests

- [dedupeio/dedupe](https://github.com/dedupeio/dedupe) — Train record matching on reviewed duplicate and nonduplicate pairs. **Start with:** Examples and active labeling workflow. _Reusable._
- [rapidfuzz/RapidFuzz](https://github.com/rapidfuzz/RapidFuzz) — Generate candidate matches for inconsistent vendor names; keep IDs and manual checks. **Start with:** README scorer examples. _Reusable._
- [J535D165/recordlinkage](https://github.com/J535D165/recordlinkage) — Build reproducible blocking and comparison rules for vendor and property joins. **Start with:** Docs and examples. _Reusable._
- [OpenRefine/OpenRefine](https://github.com/OpenRefine/OpenRefine) — Cluster vendor spellings, review changes and export operation history. **Start with:** Clustering and operations docs. _Reusable._
- [fivetran/great_expectations](https://github.com/fivetran/great_expectations) — Gate ingestion on expected row counts, schema and data checks. **Start with:** Checkpoints and validation docs. _Reusable._
- [unionai-oss/pandera](https://github.com/unionai-oss/pandera) — Enforce amount, date and ID expectations before publication. **Start with:** DataFrame schema examples. _Reusable._
- [frictionlessdata/frictionless-py](https://github.com/frictionlessdata/frictionless-py) — Package releases with schema, metadata and validation for independent reuse. **Start with:** Package and Table Schema docs. _Reusable._
- [sodadata/soda-core](https://github.com/sodadata/soda-core) — Catch freshness, missing checks, uniqueness and reconciliation drift before publishing. **Start with:** SodaCL checks. _Reusable._
- [dbt-labs/dbt](https://github.com/dbt-labs/dbt) — Document reproducible SQL models and tests for budget, PO, invoice and payment layers. **Start with:** Model and data test docs. _Reusable._
- [pydantic/pydantic](https://github.com/pydantic/pydantic) — Require amount, date, evidence pointer and uncertainty in model or ETL output. **Start with:** Models and validators docs. _Reusable._
- [ethanmanzella07/payment-anomaly-detector](https://github.com/ethanmanzella07/payment-anomaly-detector) — Adapt exact duplicate and timing tests from a real Texas Education Agency check register; use only as a local audit template. **Start with:** README and tests. _Comparison._
- [moj-analytical-services/splink](https://github.com/moj-analytical-services/splink) — Probabilistic vendor joins with explicit match comparison and threshold tuning. **Start with:** Examples and linkage settings. _Reusable._

## Reporter workflow

- [scottconverse/civic-newsroom](https://github.com/scottconverse/civic-newsroom) — Adapt editorial prompts and review stress tests; not a demonstrated waste investigation. **Start with:** PROMPT-TEST-RESULTS.md and QA-STRESS-TEST-REPORT.md. _Reusable._
- [simonw/llm](https://github.com/simonw/llm) — Run prompt batches and log the model and inputs used; never treat outputs as source records. **Start with:** CLI and structured output examples. _Reusable._
- [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) — Test prompts against an answer key and ensure refusal when a payment field is missing. **Start with:** Evaluation and test cases. _Reusable._

## Analysis and publication

- [duckdb/duckdb](https://github.com/duckdb/duckdb) — Reconcile ledger exports with exact DECIMAL math and query Parquet or CSV locally. **Start with:** DECIMAL and SQL documentation. _Reusable._
- [simonw/datasette](https://github.com/simonw/datasette) — Publish a read-only, linked public database with filter and download views. **Start with:** README, query and permissions docs. _Reusable._
- [simonw/sqlite-utils](https://github.com/simonw/sqlite-utils) — Load flat exports into a reproducible database and add indexes and relationships. **Start with:** CLI import and schema examples. _Reusable._
- [tidyverse/readxl](https://github.com/tidyverse/readxl) — Read workbook exports reproducibly without changing source sheets. **Start with:** Excel import examples. _Reusable._
- [jmcnamara/XlsxWriter](https://github.com/jmcnamara/XlsxWriter) — Publish repeatable workbooks with filters, hyperlinks and reusable formats. **Start with:** Workbook examples. _Reusable._
- [simonw/csvs-to-sqlite](https://github.com/simonw/csvs-to-sqlite) — Turn a folder of released CSVs into a quick local evidence database. **Start with:** CLI examples. _Reusable._
- [koopjs/koop](https://github.com/koopjs/koop) — Publish geographic layers built from public records using interoperable APIs. **Start with:** README and provider examples. _Reusable._
- [geopandas/geopandas](https://github.com/geopandas/geopandas) — Join public parcel and project records to jurisdiction boundaries in a reproducible notebook. **Start with:** Spatial join and CRS docs. _Reusable._
- [simonw/datasette-cluster-map](https://github.com/simonw/datasette-cluster-map) — Show geography for sourced infrastructure payments; coordinates must retain provenance. **Start with:** README and usage. _Reusable._
- [simonw/datasette-lite](https://github.com/simonw/datasette-lite) — Publish a portable public SQLite browsing interface backed by browser-side analysis. **Start with:** README and examples. _Reusable._
