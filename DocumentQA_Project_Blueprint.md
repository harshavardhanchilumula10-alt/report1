---
title: "DocumentQA - Project Blueprint, Requirements and Test Plan"
subtitle: "Extreme to Quadient Inspire Designer migration quality assurance"
author: "Project working document"
date: "12 December 2026"
lang: en-US
geometry: margin=0.72in
fontsize: 10pt
linkcolor: blue
urlcolor: blue
---

# Document control {.unnumbered}

| Item | Value |
|---|---|
| Document | DocumentQA project blueprint and test plan |
| Version | 1.0 - consolidated working baseline |
| Prepared | 12 December 2026 |
| Product scope | Extreme to Quadient Inspire Designer document migration QA |
| Initial business focus | PLBND policy documents |
| Deployment target | Local Windows client machines |
| Development environment | macOS on Apple Silicon, Java 17 |
| Project status | Extraction prototype in progress; application architecture proposed |

## How to interpret status labels {.unnumbered}

This document deliberately distinguishes decisions and evidence from proposals.

- **Confirmed requirement**: explicitly established in project discussions.
- **Current implementation**: code or behaviour already present in the prototype.
- **Observed test result**: an execution result actually reported during development.
- **Recommendation**: the proposed engineering choice; it is not yet implemented or formally frozen.
- **Planned test**: a test case that should be added and executed. It is not a passing test.
- **Open item**: additional business detail, evidence or a technical decision is still required.

The public PDF benchmark research is retained as a test-data plan. Public brochures are not substitutes for confidential Extreme/Inspire migration pairs and must not be treated as labelled migration ground truth.

# 1 Executive summary

DocumentQA is intended to be a **local-first document migration quality-assurance platform for Extreme to Quadient Inspire Designer**. It is not intended to be a generic PDF text-diff utility.

For a given policy scenario, Extreme produces a validated reference PDF and supporting XML. The same scenario JSON is used to create the corresponding Inspire output PDF. The QA team currently compares the PDFs using Adobe Acrobat Compare Files and Beyond Compare, then investigates whether each reported difference is a genuine defect or an approved standardization change.

DocumentQA should reduce that manual investigation by understanding document content and structure before comparing the two outputs. It must be strict about content and relationships, while being aware that Inspire may intentionally use a standardized layout and therefore different physical pagination.

The system should identify potential defects, retain the evidence and show uncertain cases to the tester. It must not silently normalize away differences, infer approval from repetition, or convert a dismissed finding into an approved reusable rule without explicit tester action.

The initial priority is PLBND. PLOOS is lower priority because the current Adobe comparison workflow is considered more adequate for it.

## 1.1 Product outcome

The intended tester workflow is:

1. Select an Extreme PDF, an Inspire PDF and the matching scenario JSON. Supply Extreme XML when it is available and useful.
2. Choose Full Policy QA or Focused Form QA.
3. Let the application extract and understand both PDFs independently.
4. Identify forms and repeated form occurrences, then align the documents despite page-count and page-break differences.
5. Compare text, hierarchy, tables, layout and pagination.
6. Evaluate differences against explicitly approved PLBND and standardization rules.
7. Review all potential findings, including uncertain ones, and record a decision and comments.
8. Keep approved reusable rules locally for future scenarios. Do not retain a resumable comparison session in the first release.

## 1.2 Primary engineering principle

**Understand each document first; align documents second; compare third; evaluate rules last.**

Extraction, document interpretation, alignment, comparison, rule evaluation and tester review are separate responsibilities. This separation is a core architecture constraint.

# 2 Business context and current workflow

## 2.1 Source document workflow

For one policy scenario:

1. A scenario JSON contains policy data, variables, coverage details, application state and other input values.
2. Extreme generates a PDF and an XML file.
3. Developers build the corresponding Inspire workflow/WFD.
4. Inspire generates the target PDF and supporting files.
5. Testers compare the Extreme and Inspire PDFs.
6. Developers/testers investigate differences and classify them as defects or acceptable standardization changes.

The Extreme PDF has already been validated before it reaches this migration QA workflow. The application should therefore focus on document migration fidelity, not become a general upstream policy-data validator.

## 2.2 Typical document scale

| Characteristic | Working expectation |
|---|---|
| PLBND physical page count | Approximately 40-150 pages |
| Common page-count range | Approximately 60-120 pages |
| Number of forms | Often 10-20 or more |
| Comparison workload | One policy PDF pair at a time |
| Large-pair design point | Around 120 pages per document |
| Main target | PLBND |
| Lower-priority target | PLOOS |

These are planning characteristics, not hard input limits. The physical PDF page count must be read from the file rather than inferred from printed page numbers.

## 2.3 Existing tool pain points

### 2.3.1 Adobe Acrobat Compare Files

- Can be slow or laggy on large documents.
- Can generate excessive differences from small positioning changes.
- A paragraph shifted across pages may appear as a deleted paragraph and an inserted paragraph.
- It does not understand business-specific standardization rules or form/array identity.
- Manual review and dismissal of comparison comments is cumbersome.

### 2.3.2 Beyond Compare

- Useful for extracted text comparison.
- Alignment can break when text moves across page boundaries.
- Page-by-page matching is unreliable when Inspire applies standardized layouts that change pagination.
- It does not understand form-specific and table-specific business rules.

DocumentQA is not required to replace Acrobat as a PDF viewer. The desired interface is a findings dashboard with precise evidence and page references; Acrobat can remain the familiar side-by-side visual inspection tool.

# 3 Product goals, non-goals and constraints

## 3.1 Goals

1. Detect genuine text changes with strict fidelity.
2. Compare logical paragraphs even when they move across physical pages.
3. Detect document hierarchy and numbering changes.
4. Compare table content and cell relationships, not just extracted strings.
5. Identify forms and repeated instances, not just pages.
6. Separate content defects from approved presentation standardization.
7. Evaluate explicitly documented pagination and blank-page rules for PLBND.
8. Retain source page locations, expected/actual values and evidence for every finding.
9. Let testers manage approved, scoped, versioned rules.
10. Run locally without cloud, external APIs or shared services.
11. Package for Windows while allowing development on macOS.

## 3.2 Non-goals for the first release

- A generic replacement for all PDF products and workflows.
- Replacing Acrobat as the primary visual PDF reader.
- Cloud processing, cloud storage or externally hosted services.
- Microservices, Docker or a second mandatory Python backend.
- Multi-user shared databases or centralized rule management.
- Batch processing of many policy pairs concurrently.
- Resumable comparison sessions.
- Export/report formats beyond the initial findings dashboard and evidence display.
- Automated OCR or complex image/logo/signature recognition as a first priority.
- Automatic semantic synonym matching or AI-based decisions that declare content equivalent.
- Automatically learning acceptable differences from repeated observations.

## 3.3 Non-functional and deployment constraints

- All document processing is local.
- No external network calls are required for product operation.
- One active policy pair at a time is sufficient for the initial release.
- Active extraction data, findings and review state can remain in memory.
- Temporary data must be cleaned when the application closes.
- Approved reusable rules and rule versions must persist locally.
- Each tester has an independent local installation and local rule store.
- Use Java NIO and configurable paths; never bake macOS or Windows paths into business logic.
- Use a portable Maven build and verify the packaged application on Windows before delivery.
- Do not upload confidential client PDFs to this development conversation or external public datasets. Use fictional/synthetic fixtures or company-approved sanitized examples only.

# 4 Inputs, source authority and scenario model

## 4.1 Inputs

| Input | Required? | Role |
|---|---|---|
| Extreme PDF | Yes | Validated reference and authority for visible expected content |
| Inspire PDF | Yes | Migrated output under test |
| Scenario JSON | Yes for the intended workflow | Supporting evidence for scenario values, array entries and form instances |
| Extreme XML | Optional | Diagnostic evidence; does not override the PDF |

The same scenario JSON is expected to have been used to generate the Extreme and Inspire outputs.

## 4.2 Authority order

1. **Extreme PDF** - primary/authoritative reference for visible document comparison.
2. **Scenario JSON** - supporting evidence for the scenario, expected array entries, distinguishing values and form instances.
3. **Extreme XML** - optional diagnostic evidence.
4. **Inspire PDF** - target output under test.

If the validated Extreme PDF contradicts the JSON or Extreme XML, the application should record a discrepancy for investigation. JSON or XML must not silently replace the visible PDF as the expected answer.

The system should not overemphasize variable mapping or upstream JSON validation because those stages are presumed validated before this QA process.

## 4.3 Scenario record - conceptual fields

A scenario should hold references to the selected input files, product code, comparison mode, optional page ranges and temporary processing state. The first release does not require a persistent comparison-session database.

A local scenario manifest may record filenames, file sizes, page counts and SHA-256 checksums for reproducibility. Do not store confidential document content longer than required for the active run.

# 5 Functional requirements

## 5.1 Strict text comparison

Text comparison must detect, without silently normalizing:

- Added or removed words.
- Word-order changes.
- Capitalization changes.
- Punctuation changes.
- Changed numbers, dates, percentages, currency values and identifiers.
- Missing, additional or duplicated text.
- Rearranged content.
- Textual whitespace changes where they are meaningful to the source content.

There must be no automatic synonym substitution or semantic-equivalence acceptance. If the visible text differs, the difference must remain detectable.

However, extraction order, font encoding and PDF reading-order artifacts must not automatically be labelled as business defects. Keep raw extracted text and original segment evidence. Any reconstructed representation must be traceable back to its source blocks.

## 5.2 Paragraphs and cross-page reflow

A logical paragraph may span physical pages. For example, a form paragraph ending on Extreme page 6 may overflow to Inspire page 7 after approved layout standardization.

Requirements:

- Reconstruct logical paragraphs across page boundaries.
- Compare paragraph content independently of page breaks.
- Do not automatically classify a page shift or overflow as a text defect.
- Preserve the exact source page and bounding-box locations for each paragraph fragment.
- Still report missing, changed, repeated or reordered text within the logical paragraph.
- Do not compare unrelated paragraphs merely because they occupy similar page coordinates.

## 5.3 Document hierarchy and structure

The application should identify and compare:

- Main headings and subheadings.
- Numbered sections and nested numbering (1, 1.1, 1.2, 1.2.1).
- Alphabetic lists (A, B, C; a, b, c).
- Roman numbering (I, II, III; i, ii, iii).
- Bullets and nested bullets.
- Paragraph/list relationships.
- Indentation, alignment and hierarchy.
- Section and content ordering.

A numbering change is a defect even when the paragraph wording is unchanged. Example: `1. Eligibility - A. applicant...` becoming `1. Eligibility - B. applicant...` must be detected.

## 5.4 Table content and structure

Table detection must not rely exclusively on visible borders. Target structures include:

- Bordered tables.
- Borderless aligned columns.
- Text positioned in rows/columns without table lines.
- Tab-, indentation- or whitespace-based layouts.
- Standardized tables whose dimensions differ between Extreme and Inspire.

The comparison must detect:

- Changed values.
- A value moved to another row or column.
- Missing or additional rows/columns.
- Incorrect row/column relationships.
- Merged-cell or span differences.
- Changed column headings.
- Wrong row/column order.
- Duplicated or missing cells.

Retaining all original values is not sufficient if values have been interchanged between cells. Cell relationships are semantically significant.

### 5.4.1 Form-specific table profiles

Layout expectations are mainly specific to the form, not merely the number of columns. Two-, three- and four-column tables can each have different width ratios and spacing conventions. The same form may have a stable profile across repeated array entries, but other forms can use different profiles.

Potential profile attributes include column-width ratios, column spacing, row spacing, alignment, border appearance and other approved presentation properties. A one-line row-spacing convention has been mentioned and should be represented only where the applicable form's approved specification confirms it.

The number of rows may legitimately vary. Additional footer text/columns and conditional rows may exist under requirements. Extreme remains the reference for whether a conditional row should exist; a presentation rule must not hide a missing required row.

Inferred profiles must be reviewed and approved by developers/testers. Repetition alone must never auto-approve a pattern.

## 5.5 Form identity versus form occurrence

`PrintfromID` identifies a form type, not necessarily one unique occurrence.

Example: an AP1 form may be generated for multiple entries in a coverage array:

| JSON sequence | Form type | Expected occurrence |
|---:|---|---|
| 1 | AP1 | AP1 occurrence 1 |
| 3 | AP1 | AP1 occurrence 2 |
| 5 | AP1 | AP1 occurrence 3 |

Each occurrence can contain different data. The system must distinguish:

- **Form identity**: which form type is present?
- **Form instance identity**: which particular array item or occurrence does it represent?

Requirements:

- Preserve JSON array order.
- Detect missing, extra and duplicate occurrences.
- Detect occurrence reordering.
- Detect incorrect instance data even if `PrintfromID` is correct.
- Use at least one distinguishing field from each JSON array item where available.
- Keep Extreme PDF as the primary visible reference.

## 5.6 Form and page identification

Extreme PDFs commonly contain bookmarks and `PrintfromID` information. `PrintfromID` is repeated in the footer on valid pages of a form. Some identifiers have prefixes such as `E` for Endorsement and `R` for Rider.

Known exceptions and limitations:

- Front and back covers do not have `PrintfromID`.
- Bookmarks are useful but not fully reliable.
- Some contract pages may not use the word `contract` in bookmark names.
- Blank pages and other page categories may not carry normal form identifiers.

Form identification should use multiple signals: `PrintfromID`, bookmarks, text/structural fingerprints, page context and JSON form information. If signals conflict, report uncertainty instead of silently guessing.

Form order is generally expected to remain the same between Extreme and Inspire, but the engine must still detect sequence differences.

## 5.7 Comparison modes

### 5.7.1 Full Policy QA

The tester provides the complete Extreme and Inspire PDFs. The engine evaluates form order, missing/extra forms, repeated form instances, text, structure, tables, layout, pagination, blank-page rules, supporting JSON information and approved standardizations.

### 5.7.2 Focused Form QA

The tester chooses independent page ranges in the two complete PDFs. Example:

- Extreme: pages 12-17.
- Inspire: pages 11-16.

The ranges are independently specified because pagination can differ. The workflow should use the same underlying extraction, alignment, comparison and rules engine as Full Policy QA. Standalone form PDFs should not be required.

## 5.8 PLBND blank-page and pagination requirements

PLBND is the initial product focus. The clarified PLBND blank-page rule model is:

- Blank-page categories include array pages, contract pages, specification pages, cover front and cover back.
- Actual form names and `PrintfromID` values vary by product, while the relevant categories/rules are intended to be consistent for the PLBND scope discussed.
- Blank pages are inserted before or after a form, not between pages inside a multi-page form.
- Some forms have predefined blank-page expectations that must be preserved.
- An Inspire blank page may be inserted to place a form on an odd/right-hand page even when Extreme has no corresponding blank page.
- Both PDFs may contain blank pages but at different positions.
- Inspire may insert a blank page between forms when Extreme does not.
- Paragraph overflow can change a form's page count; that does not by itself authorize or invalidate a blank page.

The design must separate **form identification** from **pagination-rule classification**. First determine the form and its sequence. Then evaluate the documented blank-page rule for that category and position.

The tester currently verifies blank-page behaviour using form position/sequence and the documented rules. The engine must not invent rules from observed patterns. When the exact rule or form mapping has not been configured, the result must remain uncertain for tester review.

Open business-data item: the exact form-name/`PrintfromID` mapping and complete decision table for every PLBND blank-page category still need to be transcribed from the approved business documentation. This blueprint records the agreed categories and scenarios but does not fabricate those mappings.

## 5.9 Approved standardization rules

The rules repository must support:

- Add, modify, deactivate and delete rules (with audit/version history rather than destructive loss of history).
- Scope by product, form/`PrintfromID`, table, section or recurring pattern.
- Store a reason, owner/approver, effective version and applicable scope.
- Preserve previous versions.
- Support explicit exceptions.
- Evaluate layout/presentation differences without weakening strict text/cell content checks.

A finding marked `Accepted standardization` does not automatically create a reusable rule. Rule creation or approval is a separate explicit action.

The system must not silently accept a repeated difference simply because it has been seen before.

## 5.10 Findings and human review

The dashboard should show every potential defect, including uncertain cases. Do not aggressively suppress candidates at the expense of missing a genuine defect.

Each finding should record:

- Finding identifier.
- Product, form name and `PrintfromID`.
- Form occurrence / JSON array instance, where applicable.
- Extreme page and location.
- Inspire page and location.
- Category and concise explanation.
- Expected value/text/structure.
- Actual value/text/structure.
- Evidence (snippet, coordinates and optionally rendered crop/screenshot).
- Confidence or uncertainty reason.
- Review status and reviewer comments.

Review outcomes:

1. Pending review.
2. Valid defect.
3. Accepted standardization.
4. False positive.

A finding's review decision and comments must remain distinct from reusable rule approval.

## 5.11 Visual objects

Logos, images, signatures, Filenet attachments, placeholder PDFs and other visual objects occur less often in the initial PLBND scope. Initially they may be flagged for manual review. Automated image/pixel comparison is a later capability after text, structure, table and pagination reliability is established.

# 6 Domain model concepts

The following are conceptual data objects. They are not all implemented Java classes yet.

| Concept | Purpose |
|---|---|
| `ComparisonScenario` | Selected inputs, product, mode, page ranges and active run state |
| `SourceDocument` | One input PDF/XML/JSON with source role and file metadata |
| `ExtractedDocument` | Document-level extracted representation |
| `ExtractedPage` | Page number, dimensions, raw text and source blocks |
| `ExtractedTextBlock` | Original text, coordinates, dimensions, font metadata |
| `VisualLine` / `ExtractedLine` | Grouping of source text blocks by visual line |
| `Paragraph` | Logical paragraph potentially spanning physical pages |
| `FormDefinition` | Form type, name, `PrintfromID`, category and profile |
| `FormOccurrence` | Particular occurrence of a form, potentially tied to a JSON array item |
| `TableRegion` | Table-like region and its positional context |
| `TableRow` / `TableCell` | Logical row and cell relationships |
| `AlignmentPair` | Matched Extreme and Inspire objects/pages/paragraphs/forms |
| `Difference` | Raw detected discrepancy before rule evaluation |
| `StandardizationRule` | Approved rule and scope |
| `RuleVersion` | Immutable rule revision/history |
| `Finding` | Reviewable QA candidate with evidence and location |
| `ReviewDecision` | Tester outcome and comment |
| `EvidenceReference` | Source page, region, text block IDs or rendered evidence location |

Every reconstructed or interpreted object should retain provenance back to its source document, physical page and original extracted blocks wherever practical.

# 7 Target architecture

## 7.1 Architecture style

**Recommendation: modular monolith.** One Java application and one local deployment, with clear internal module boundaries. No microservices are necessary for one tester processing one policy pair at a time.

The UI and orchestration layer should depend on application/domain services. Extraction should not depend on comparison or UI code. Comparison should consume structured document representations and alignment results. The rules engine should evaluate differences without rewriting the underlying source data.

## 7.2 Logical modules

### 7.2.1 Module 1 - Scenario and input management

- Select inputs and comparison mode.
- Validate files and independent page ranges.
- Keep the active scenario lifecycle.
- Coordinate the processing pipeline.
- Clean temporary data after the run/application closes.

### 7.2.2 Module 2 - Extraction

- PDF loading and page iteration.
- Raw text extraction.
- Position-aware text extraction.
- Font and page metadata.
- Bookmarks and `PrintfromID` extraction.
- JSON parsing.
- Optional XML parsing.
- Rendering/cropping of pages for evidence when required.

### 7.2.3 Module 3 - Document intelligence

- Page classification.
- Text-segment grouping.
- Text reconstruction.
- Column detection and reading order.
- Paragraph reconstruction across pages.
- Heading/number/list hierarchy.
- Table region, row and cell reconstruction.
- Form and page-category identification.

### 7.2.4 Module 4 - Alignment

- Form matching.
- Form occurrence/array-item matching.
- Page and section alignment.
- Paragraph alignment across page boundaries.
- Confidence/uncertainty tracking.

### 7.2.5 Module 5 - Comparison engine

Independent services for:

1. Exact text comparison.
2. Structural comparison.
3. Table/cell comparison.
4. Layout comparison.
5. Pagination/blank-page comparison.
6. Later: visual object comparison.

### 7.2.6 Module 6 - Rules engine

- PLBND blank-page rules.
- Form-specific presentation profiles.
- Table standardization rules.
- Other approved exceptions.
- Version-aware rule evaluation.
- Explanation of which rule affected a candidate.

### 7.2.7 Module 7 - Findings and review

- Convert raw differences into findings.
- Attach evidence and source page locations.
- Show uncertainty.
- Record tester status/comments.
- Explicitly invoke rule approval when requested.

### 7.2.8 Module 8 - Local persistence and file lifecycle

- Persist approved rules and versions.
- Persist local configuration.
- Store active comparison data in memory initially.
- Store temporary render/extraction artefacts in a configurable temporary directory.
- Clean up temporary data safely.

### 7.2.9 UI layer

- Scenario selection.
- Full Policy QA and Focused Form QA controls.
- Findings dashboard, filters and detail panel.
- Review actions and comments.
- Rule management and history.
- No attempt to recreate a full Acrobat viewer in the first release.

## 7.3 Processing sequence

1. Validate inputs.
2. Extract Extreme PDF and Inspire PDF independently.
3. Parse scenario JSON and optional Extreme XML.
4. Build document representations with provenance.
5. Identify pages, forms and page categories.
6. Identify repeated form occurrences and array identities.
7. Align forms, occurrences, paragraphs and relevant pages.
8. Compare text, structures, tables and layout.
9. Evaluate pagination/blank-page conditions.
10. Apply approved rules to candidate differences.
11. Create findings with evidence.
12. Let the tester review and classify findings.
13. Persist only explicit approved rules and their versions.

# 8 Technology stack and dependency plan

This section distinguishes currently present dependencies from proposed future additions.

## 8.1 Current project baseline

| Technology | Current status | Use |
|---|---|---|
| Java 17 | Installed/configured | Main language/runtime target |
| Maven 3.10.3 | Installed | Build and dependency management |
| Git 2.54.0 | Installed | Version control |
| IntelliJ IDEA | In use | Development environment |
| Apache PDFBox 3.0.6 | Present in `pom.xml` | PDF parsing and text extraction |

Environment details recorded during setup: macOS 27.2.1 on Apple Silicon ARM64; Eclipse Temurin Java 17.0.21.1. Versions are historical setup observations and should be rechecked on the machine before packaging.

## 8.2 Recommended stack

| Technology | Decision/status | Responsibility |
|---|---|---|
| Java 17 | Selected | Application language and runtime baseline |
| Spring Boot | Recommended, not yet added | Local web application, dependency injection, HTTP endpoints and orchestration |
| Apache PDFBox 3.0.6 | Already integrated | PDF loading, text positions, metadata, bookmarks and page rendering |
| Jackson | Recommended | Scenario JSON parsing and mapping |
| JAXP (JDK XML APIs) | Optional/likely sufficient | Diagnostic Extreme XML parsing |
| SQLite + JDBC driver | Recommended for persistent rules | Local rule and rule-version storage |
| Thymeleaf | Recommended initial UI | Server-rendered pages |
| HTML/CSS/JavaScript | Recommended initial UI | Dashboard interaction and client-side filtering |
| PDF.js | Optional later | Only if an embedded PDF viewer is justified |
| JUnit 5 | Recommended | Unit and integration tests |
| Mockito | Recommended | Isolated service tests |
| Java NIO | Use | Portable file and temporary-storage handling |
| Maven | Already used | Build and packaging |

Spring Boot, SQLite, Jackson, Thymeleaf, JUnit and Mockito are **not confirmed as installed dependencies in the current POM**. They are proposed additions for later milestones.

### 8.2.1 Why not start with React?

The first dashboard can be served by Thymeleaf with HTML, CSS and focused JavaScript. A separate React build is not currently justified. Reassess only if the user interface develops complex client-side state or interaction that outweighs the deployment cost.

### 8.2.2 Why SQLite?

The rules repository needs to survive application restarts. SQLite gives a local database without a separate database server. The active comparison session can remain in memory. JDBC is sufficient initially; an ORM is not mandatory.

### 8.2.3 Why not OCR, OpenCV or Python now?

Most current PLBND concerns are text, document structure, forms, tables, formatting and pagination. OCR, image processing and a second Python backend would increase complexity before a verified need exists. Revisit only when representative documents prove that the Java/PDFBox stack cannot meet a specific requirement.

## 8.3 Excluded infrastructure

- Cloud APIs or cloud processing.
- External upload services.
- Microservices.
- Docker.
- Remote database servers.
- Third-party online services at runtime.
- Mandatory Python backend.

# 9 Proposed Java package structure

This is the target package map, not a request to create all folders immediately.

```text
document-qa/
|-- pom.xml
|-- src/
|   |-- main/
|   |   |-- java/com/documentqa/
|   |   |   |-- DocumentQaApplication.java
|   |   |   |-- config/
|   |   |   |-- scenario/
|   |   |   |   |-- controller/
|   |   |   |   |-- service/
|   |   |   |   |-- model/
|   |   |   |   `-- validation/
|   |   |   |-- extraction/
|   |   |   |   |-- pdf/
|   |   |   |   |-- json/
|   |   |   |   |-- xml/
|   |   |   |   |-- model/
|   |   |   |   `-- service/
|   |   |   |-- document/
|   |   |   |   |-- page/
|   |   |   |   |-- text/
|   |   |   |   |-- paragraph/
|   |   |   |   |-- table/
|   |   |   |   |-- form/
|   |   |   |   `-- model/
|   |   |   |-- alignment/
|   |   |   |   |-- form/
|   |   |   |   |-- occurrence/
|   |   |   |   |-- page/
|   |   |   |   |-- paragraph/
|   |   |   |   `-- model/
|   |   |   |-- comparison/
|   |   |   |   |-- text/
|   |   |   |   |-- structure/
|   |   |   |   |-- table/
|   |   |   |   |-- layout/
|   |   |   |   |-- pagination/
|   |   |   |   `-- model/
|   |   |   |-- rules/
|   |   |   |   |-- engine/
|   |   |   |   |-- blankpage/
|   |   |   |   |-- standardization/
|   |   |   |   |-- exception/
|   |   |   |   |-- repository/
|   |   |   |   `-- model/
|   |   |   |-- findings/
|   |   |   |   |-- service/
|   |   |   |   |-- review/
|   |   |   |   |-- evidence/
|   |   |   |   `-- model/
|   |   |   |-- web/
|   |   |   |   |-- controller/
|   |   |   |   `-- viewmodel/
|   |   |   |-- storage/
|   |   |   |   |-- database/
|   |   |   |   |-- filesystem/
|   |   |   |   `-- cleanup/
|   |   |   `-- common/
|   |   |       |-- exception/
|   |   |       |-- constants/
|   |   |       `-- utility/
|   |   `-- resources/
|   |       |-- application.properties
|   |       |-- templates/
|   |       |-- static/css/
|   |       |-- static/js/
|   |       `-- db/migration/
|   `-- test/java/com/documentqa/
|       |-- extraction/
|       |-- document/
|       |-- alignment/
|       |-- comparison/
|       |-- rules/
|       `-- findings/
`-- test-data/
```

## 9.1 Package boundaries

- `extraction` knows how to read source files; it does not decide whether differences are defects.
- `document` builds interpreted structures from source evidence.
- `alignment` determines corresponding objects between the two documents.
- `comparison` detects differences; it does not approve them.
- `rules` evaluates approved exceptions; it does not edit source evidence.
- `findings` packages differences for human review.
- `scenario` coordinates the workflow.
- `web` exposes the local UI and should not contain comparison algorithms.
- `storage` handles local files and persistence.

# 10 Current repository and implementation snapshot

## 10.1 Local development setup

The project is being developed on a MacBook Air with Apple Silicon (ARM64). The target application must run on Windows client machines.

Observed setup:

- Eclipse Temurin Java 17.0.21.1.
- Maven 3.10.3.
- Git 2.54.0.
- IntelliJ IDEA.
- PDFBox 3.0.6.
- Java and Maven were initially resolving a newer Homebrew Java runtime; `JAVA_HOME` and `PATH` were configured in `~/.zshrc` to use Java 17. The IntelliJ terminal later confirmed Java 17 for both `java` and Maven.

The local project directory was observed as `DocumentComparision` under a `Developer/DocumentQA` directory. The folder name can remain local; the Maven artifact identifier is intended to be `document-qa`.

## 10.2 Maven configuration currently used

The minimal prototype POM is:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.documentqa</groupId>
    <artifactId>document-qa</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <pdfbox.version>3.0.6</pdfbox.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.apache.pdfbox</groupId>
            <artifactId>pdfbox</artifactId>
            <version>${pdfbox.version}</version>
        </dependency>
    </dependencies>
</project>
```

At the current prototype stage, PDFBox is the main explicit application dependency. Spring Boot and the other proposed libraries have not yet been added.

## 10.3 Current source classes

### 10.3.1 Model package: `com.documentqa.extraction.model`

- `ExtractedTextBlock`: original text, X/Y position, width/height, font name and font size.
- `ExtractedPage`: page number, dimensions, raw page text and original text-block list. It copies the supplied list and exposes an unmodifiable view.
- `ExtractedDocument`: filename, page count and extracted page list.
- `ExtractedLine`: geometry for a visual line and the original `ExtractedTextBlock` objects assigned to it. Its `getText()` is temporarily empty after reconstruction was separated.

### 10.3.2 Service package: `com.documentqa.extraction.service`

- `PositionAwareTextStripper`: extends PDFBox `PDFTextStripper`, collects positioned text blocks in `writeString` and preserves text/font/position metadata.
- `PdfExtractor`: uses PDFBox 3 `Loader.loadPDF`, loops pages and produces an `ExtractedDocument`.
- `LineGroupingService`: sorts blocks by baseline and X, groups by a baseline tolerance, sorts each group by X and returns `ExtractedLine` instances. It no longer reconstructs text.
- `PageStructureDiagnostic`: prints segment count, grouped-line count, font distribution, line coordinates, segment counts, fonts and text diagnostics.

### 10.3.3 Prototype entry point

`Main.java` currently loads a local test PDF, runs extraction and line grouping, and prints diagnostic data for selected pages. The path to `sample.pdf` was hardcoded to a macOS developer path. This is acceptable for a throwaway prototype but must be replaced by a CLI argument or configurable path before deployment.

## 10.4 Current grouping algorithm

The current grouping prototype:

1. Sorts blocks by `baseline = y + height`, then X.
2. Compares a block's baseline to each existing group's average baseline.
3. Uses tolerance `max(1.5 pt, min(block height, average group height) * 0.35)`.
4. Adds the block to the closest qualifying group or starts a new group.
5. Sorts each group by X.
6. Computes the line bounding box.
7. Creates an `ExtractedLine` with an empty text value and the original block objects.

This is only a prototype. It can group unrelated objects from separate columns if they share a baseline. It does not establish reading order or logical paragraphs. No column-detection algorithm has been implemented.

## 10.5 Extraction coordinate caution

`PositionAwareTextStripper` derives approximate block bounds from `TextPosition` values, including `getXDirAdj`, `getYDirAdj`, `getWidthDirAdj` and `getHeightDir`. The Y coordinate is estimated from baseline minus height. Coordinate semantics should be documented and validated for rotated text, unusual page rotation and non-default page boxes before building layout logic on them.

The earlier implementation initialized some maximum coordinate values with `Float.MIN_VALUE`. That is the smallest positive float, not the most negative float. Use `-Float.MAX_VALUE` or negative infinity when initializing a maximum accumulator. The latest `LineGroupingService` refactor corrected its own max-coordinate initialization; `PositionAwareTextStripper` should be checked separately.

## 10.6 Current extraction refactor decision

`LineGroupingService` now has one responsibility: grouping source text blocks into visual lines. Text reconstruction is a separate future service.

Preserved behaviour:

- The original `ExtractedTextBlock` instances are retained.
- No text block is intentionally rewritten during grouping.
- Each `ExtractedLine` contains the original blocks for that group.
- `ExtractedLine.getText()` is an empty string at this stage by design.
- `TextReconstructionService` is planned for a later step.

Do not reintroduce automatic spaces into `LineGroupingService`.

# 11 Executed prototype tests and evidence

The following tests were actually reported during the current prototype work. They are not full product acceptance tests.

## 11.1 Test document

- Local file: `sample.pdf`.
- Identified as the book *Emotions Revealed* by Paul Ekman.
- Physical page count reported by the extractor: 285.
- Purpose: general PDF extraction and positioning experiment only.
- It is not an Extreme/Inspire policy pair and it is not a PLBND validation dataset.
- The file should not be included in a redistributable repository without checking copyright and permission.

## 11.2 Page 1 result

| Measurement | Observed result |
|---|---:|
| Original segments | 21 |
| Grouped visual lines | 6 |
| Grouped segment count | 21 |
| Identity matches reported | 21 |
| Count check | true |
| Object preservation check | true |

The page contains a visually letter-spaced title and other cover content. The current task was preservation and grouping, not final text reconstruction.

## 11.3 Page 2 result

| Measurement | Observed result |
|---|---:|
| Original segments | 54 |
| Grouped visual lines | 39 |
| Font configurations | 6 |
| Grouped segment count | 54 |
| Identity matches reported | 54 |
| Count check | true |
| Object preservation check | true |

Font configurations reported:

| Font | Size | Segment count |
|---|---:|---:|
| SIHLQM+Helvetica | 8 pt | 15 |
| SIHLQM+Helvetica | 6 pt | 2 |
| TDMHLZ+Times-Italic | 10 pt | 6 |
| GTGFGK+Helvetica-Bold | 46 pt | 1 |
| OTADLF+Times-Roman | 10 pt | 29 |
| SIHLQM+Helvetica | 9 pt | 1 |

Additional observations:

- The heading `ADVANCE PRAISE FOR` was represented by 14 separate original segments.
- Most body lines were already individual text blocks.
- One visual line contained three text blocks.
- The first heading group contains fragments such as `A`, `D`, `V`, `A`, `N`, `C`, `E P`, `R`, `A`, `I`, `S`, `E F`, `O`, `R`.
- The body includes Times Roman and Times Italic; page furniture includes Helvetica variants.
- The old reconstruction logic inserted spaces using a horizontal-gap threshold and produced incorrect-looking letter spacing. That logic was removed from `LineGroupingService`.

## 11.4 Build result

`mvn clean compile` was previously reported as `BUILD SUCCESS` after the Java 17 and PDFBox setup.

## 11.5 Evidence limits and validator hardening

The user reported that every original segment was preserved on pages 1 and 2. This is consistent with equal original/grouped counts and the reported identity-match totals.

Before treating the validator as a permanent regression test, implement an identity-frequency check that counts each original object across all groups and asserts that its identity frequency is exactly one. A nested-loop check that merely counts matches can theoretically allow one duplicated object to offset one missing object when totals are compared. The stronger check should prove both no loss and no duplication.

The current page 1 and 2 results validate preservation on those pages only. They do not prove correct column separation, paragraph reconstruction, text reading order or general correctness across the whole 285-page file or policy PDFs.

# 12 Comprehensive test strategy and test-case catalogue

## 12.1 Test levels

1. **Unit tests** - individual extraction, grouping, reconstruction, alignment, comparison and rules services.
2. **Component tests** - a module working with realistic PDF/JSON/XML fixtures.
3. **Integration tests** - complete scenario flow from input to findings.
4. **Regression tests** - previously fixed extraction and false-positive cases.
5. **Windows packaging tests** - packaged JAR, storage paths, local web UI, cleanup and runtime compatibility.
6. **Tester acceptance tests** - business outcomes for PLBND, forms, tables and standardization rules.

Every test should record fixture version/hash, expected result, actual result and whether it is a synthetic test, technical corpus test or business-approved test.

## 12.2 Status key

- **PASS - prototype**: actually executed and reported in the current prototype.
- **PLANNED**: required test not yet executed.
- **OPEN**: requires additional business rule detail or representative fixture.

## 12.3 Build, input and scenario tests

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| BUILD-001 | Run `mvn clean compile` on configured Java 17 environment | Clean compilation with Java 17 | PASS - prototype |
| FILE-001 | Load a valid PDF | File opens and physical page count is read correctly | PLANNED |
| FILE-002 | Select a non-PDF file as a PDF input | Clear validation error; no partial comparison | PLANNED |
| FILE-003 | Select a corrupt/truncated PDF | Controlled error with filename/context; application remains usable | PLANNED |
| FILE-004 | Run Full Policy QA with both PDFs and matching JSON | Scenario accepts the three inputs and records their roles | PLANNED |
| FILE-005 | Use different page ranges for Extreme and Inspire in Focused Form QA | Independent ranges are accepted and validated against each PDF's physical page count | PLANNED |
| FILE-006 | Select a page range outside the physical page count or with start after end | Input is rejected with a precise message | PLANNED |
| FILE-007 | Omit optional Extreme XML | Scenario continues without XML-based diagnostics | PLANNED |
| FILE-008 | Extreme PDF contradicts JSON/XML | Discrepancy is surfaced; supporting data does not overwrite PDF evidence | PLANNED |

## 12.4 PDF extraction and preservation tests

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| EXTR-001 | Extract the 285-page `sample.pdf` | Physical page count reported as 285 | PASS - prototype |
| EXTR-002 | Extract sample page 1 | 21 original segments are available | PASS - prototype |
| EXTR-003 | Extract sample page 2 | 54 original segments are available | PASS - prototype |
| EXTR-004 | Read page dimensions and block positions | Geometry and source text-block metadata are retained | PASS - prototype (pages 1-2 diagnostics) |
| EXTR-005 | Read font name and font size | Font metadata is populated where PDFBox provides it | PASS - prototype (pages 1-2 diagnostics) |
| EXTR-006 | Preserve original block objects after line grouping on page 1 | 21 original objects represented; reported identity matches 21 | PASS - prototype |
| EXTR-007 | Preserve original block objects after line grouping on page 2 | 54 original objects represented; reported identity matches 54 | PASS - prototype |
| EXTR-008 | Strong identity-frequency regression test | Every original object occurs in exactly one grouped line; no missing or duplicate identities | PLANNED |
| EXTR-009 | Extract a PDF with rotated pages/text | Coordinates are transformed/documented consistently; rotation does not corrupt regions | PLANNED |
| EXTR-010 | Extract image-only/scanned page | Page is classified as having no extractable text; OCR is not silently assumed | PLANNED |
| EXTR-011 | Extract page with mixed fonts, sizes and styles | All available font attributes remain attached to the original blocks | PLANNED |
| EXTR-012 | Extract page with unusual encodings/embedded fonts | Raw extraction is preserved and extraction anomalies are detectable | PLANNED |

## 12.5 Visual line grouping and text reconstruction tests

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| LINE-001 | Group sample page 1 | 6 grouped lines produced from 21 blocks | PASS - prototype |
| LINE-002 | Group sample page 2 | 39 grouped lines produced from 54 blocks | PASS - prototype |
| LINE-003 | Group letter-spaced heading `ADVANCE PRAISE FOR` | Original 14 segments stay unchanged and are grouped as a line | PASS - prototype (grouping/preservation only) |
| LINE-004 | Group the line containing three source blocks | All three original blocks stay in the line and retain their original text | PASS - prototype (preservation only) |
| LINE-005 | Ensure line grouping does not insert spaces or rewrite text | `LineGroupingService` only groups; `ExtractedLine.getText()` remains temporarily empty | PASS - prototype |
| LINE-006 | Two independent columns share a similar baseline | They must not be merged into one reading-order line after column detection is implemented | PLANNED |
| LINE-007 | Segments on one baseline have different font sizes | Grouping handles baseline/height variation without losing any source object | PLANNED |
| LINE-008 | Text is split into character fragments with deliberate tracking | Future reconstruction distinguishes tracking from word spaces; no blind gap threshold | PLANNED |
| TEXT-RECON-001 | Reconstruct ordinary body text blocks | Text is readable and source segment provenance remains available | PLANNED |
| TEXT-RECON-002 | Reconstruct letter-spaced heading | No artificial spaces between every letter unless supported by actual content evidence | PLANNED |
| TEXT-RECON-003 | Reconstruct a line with multiple blocks and actual word boundary | Correct word boundary is retained without changing source blocks | PLANNED |
| TEXT-RECON-004 | Compare raw extraction with reconstructed line text | Both forms remain available for diagnostics and regression | PLANNED |

## 12.6 Columns, paragraphs and page structure tests

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| COL-001 | Two columns have text at the same Y coordinate | Separate column regions are detected | PLANNED |
| COL-002 | Multi-column reading order | Column sequence is represented correctly; no interleaving by naive Y sort | PLANNED |
| COL-003 | One column contains a footnote beside another column | Footnote remains associated with the correct region where evidence permits; uncertainty is flagged otherwise | PLANNED |
| PARA-001 | One paragraph continues onto the next physical page | Fragments are joined into one logical paragraph with both page references | PLANNED |
| PARA-002 | Same paragraph moves to a different page in Inspire | No text defect solely because the physical page changed | PLANNED |
| PARA-003 | Paragraph has one changed word after reflow | Changed word is found despite the page-break difference | PLANNED |
| PARA-004 | Paragraph is missing, duplicated or reordered | Candidate defect is created with source and target locations | PLANNED |
| PAGE-001 | Header/footer repeats across pages | Page furniture is identified separately from body content, but not silently discarded | PLANNED |
| PAGE-002 | Blank page has no text | Page is classified using text, rendering and sequence evidence; not automatically treated as a missing page | PLANNED |

## 12.7 Form identification and repeated occurrence tests

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| FORM-001 | Valid multi-page form repeats the same `PrintfromID` in footer | Pages are grouped into the correct form occurrence | PLANNED |
| FORM-002 | Endorsement identifier uses `E` prefix | Prefix is retained and interpreted only by approved mapping | PLANNED |
| FORM-003 | Rider identifier uses `R` prefix | Prefix is retained and interpreted only by approved mapping | PLANNED |
| FORM-004 | Front cover has no `PrintfromID` | Cover category is identified using other evidence | PLANNED |
| FORM-005 | Back cover has no `PrintfromID` | Cover category is identified using other evidence | PLANNED |
| FORM-006 | Bookmark name is inaccurate or ambiguous | Other evidence is used; conflicting signals produce uncertainty | PLANNED |
| FORM-007 | Contract pages lack the word `contract` in bookmark | Page can still be classified using combined signals/context | PLANNED |
| FORM-008 | Blank page has no normal form identifier | Page is not forced into an arbitrary form; sequence context is retained | PLANNED |
| FORM-009 | Same form type appears three times for JSON sequences 1, 3 and 5 | Three distinct occurrences are matched in array order | PLANNED |
| FORM-010 | One repeated form occurrence is missing | Missing occurrence is reported | PLANNED |
| FORM-011 | An extra repeated form occurs | Extra occurrence is reported | PLANNED |
| FORM-012 | One repeated form is duplicated | Duplicate occurrence is reported | PLANNED |
| FORM-013 | Repeated form occurrences are reordered | Sequence defect is reported | PLANNED |
| FORM-014 | Correct `PrintfromID`, wrong instance-specific value | Instance-data defect is detected | PLANNED |
| FORM-015 | JSON distinguishing field is absent/ambiguous | Occurrence match is marked uncertain for tester review | PLANNED |

## 12.8 Strict text and hierarchy comparison tests

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| TXT-001 | PDFs are identical | No content discrepancy is reported | PLANNED |
| TXT-002 | One word is replaced | Exact replacement is reported | PLANNED |
| TXT-003 | Capitalization changes | Case difference is reported | PLANNED |
| TXT-004 | Punctuation changes | Punctuation difference is reported | PLANNED |
| TXT-005 | Numeric/date/currency value changes | Exact value difference is reported | PLANNED |
| TXT-006 | Word order changes | Reordering is reported | PLANNED |
| TXT-007 | Text is added or removed | Added/removed content is reported | PLANNED |
| TXT-008 | Text is duplicated | Duplicate content is reported | PLANNED |
| TXT-009 | Only page break changes | No text defect solely from physical reflow | PLANNED |
| TXT-010 | Extraction has a reading-order artifact | Raw source evidence and uncertainty are retained; it is not silently labelled a confirmed business defect | PLANNED |
| STR-001 | Section number changes from 1.2 to 1.3 | Structural/numbering defect is reported | PLANNED |
| STR-002 | List marker changes from A to B | Hierarchy defect is reported even if wording is unchanged | PLANNED |
| STR-003 | Roman or nested numbering changes | Correct list level and numbering sequence are checked | PLANNED |
| STR-004 | Bullet is removed or nesting changes | List structure difference is reported | PLANNED |
| STR-005 | Heading/subheading order changes | Structural order defect is reported | PLANNED |
| STR-006 | Indentation/alignment changes only | Presentation difference is separated from text/hierarchy content | PLANNED |

## 12.9 Table comparison tests

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| TBL-001 | Conventional bordered table | Rows, columns and cells are identified | PLANNED |
| TBL-002 | Borderless aligned table | Table-like structure is detected without relying on border lines | PLANNED |
| TBL-003 | Text positioned as columns using tabs/spacing | Candidate row/column relationships are reconstructed | PLANNED |
| TBL-004 | One cell value changes | Exact cell change is reported | PLANNED |
| TBL-005 | Two values are interchanged between cells | Both incorrect cell relationships are reported even though all values still exist | PLANNED |
| TBL-006 | A row is added or removed | Row count and associated values are compared | PLANNED |
| TBL-007 | A column is added or removed | Column structure and headings are compared | PLANNED |
| TBL-008 | A cell moves to a different row/column | Relationship change is reported | PLANNED |
| TBL-009 | Header changes or columns are reordered | Header and column order differences are reported | PLANNED |
| TBL-010 | Merged-cell/span structure changes | Span/relationship mismatch is reported | PLANNED |
| TBL-011 | Permitted row-height or column-width standardization | Layout rule may accept presentation only; cell content remains strict | PLANNED |
| TBL-012 | Conditional row exists in Extreme but not Inspire | Missing row is reported; layout rule cannot excuse it | PLANNED |
| TBL-013 | Repeated array table has more/fewer rows due scenario data | Difference is evaluated against Extreme and scenario evidence, not hardcoded row count | PLANNED |
| TBL-014 | Form-specific 2/3/4-column layouts | Correct form-specific profile is selected; no global ratio assumption | PLANNED |

## 12.10 PLBND pagination and blank-page tests

The exact production rule table must be loaded from approved PLBND business documentation before these tests can become final acceptance tests.

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| PAG-001 | Extreme has no blank; Inspire adds a blank before a form to satisfy odd/right-hand placement | Evaluated against the configured category and form position; allowed only if rule explicitly permits | PLANNED |
| PAG-002 | Both PDFs have blank pages but at different form boundaries | Position and category are compared; permitted differences follow documented rule | PLANNED |
| PAG-003 | Inspire inserts a blank between two forms where Extreme does not | Candidate is created and checked against applicable PLBND rule | PLANNED |
| PAG-004 | A predefined blank is required for a particular category/form | Required blank is preserved; absence is reported | PLANNED |
| PAG-005 | Blank page appears between two pages of one multi-page form | Violates clarified boundary rule; reported as a candidate defect | PLANNED |
| PAG-006 | Blank page occurs before or after a form | Classification uses form sequence and approved category rule | PLANNED |
| PAG-007 | Form page count changes due paragraph overflow | Overflow alone is not a content defect; form boundaries remain traceable | PLANNED |
| PAG-008 | Page-count difference occurs due new/removed content | Added/removed content is compared; page-count difference is not automatically failed | PLANNED |
| PAG-009 | Page is blank but form/category identification is uncertain | Finding remains uncertain; system does not infer a rule | PLANNED |
| PAG-010 | Same PLBND category is used across products with different form names/IDs | Product/form mapping resolves to the common approved category rule | PLANNED |
| PAG-011 | Cover front or cover back has no `PrintfromID` | Cover classification uses separate category logic and configured rule | PLANNED |
| PAG-012 | Array, contract or specification page has category-specific blank-page behaviour | Correct configured category rule is applied; unknown mapping is flagged | OPEN |

## 12.11 Rules repository and review tests

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| RULE-001 | Add a new standardization rule | Rule is stored with scope, reason and approver/version metadata | PLANNED |
| RULE-002 | Modify a rule | New version is created; previous version remains inspectable | PLANNED |
| RULE-003 | Deactivate/delete a rule | Rule no longer applies to new runs; history is retained | PLANNED |
| RULE-004 | Rule scoped to a form | It applies only to the intended form/occurrence scope | PLANNED |
| RULE-005 | Rule scoped to a product/table/section | It does not leak to unrelated documents | PLANNED |
| RULE-006 | Similar difference appears repeatedly without approval | It remains a candidate; repetition does not auto-approve | PLANNED |
| RULE-007 | Tester marks a finding Accepted standardization | Finding is reviewed, but no reusable rule is created automatically | PLANNED |
| RULE-008 | Tester explicitly approves a reusable rule | Rule is created/versioned with explicit approval evidence | PLANNED |
| RULE-009 | Rule versions differ between runs | The applicable version is traceable for each run | PLANNED |
| RULE-010 | No rule exists for an unfamiliar layout difference | Difference remains visible for manual review | PLANNED |
| REVIEW-001 | Tester marks Valid defect and adds comment | Status and comment are retained for the active review | PLANNED |
| REVIEW-002 | Tester marks False positive and adds comment | Status and comment are retained; no rule is created | PLANNED |
| REVIEW-003 | Tester marks Accepted standardization | Decision is recorded separately from rule approval | PLANNED |
| REVIEW-004 | Candidate has uncertain form/page match | It remains visible with uncertainty reason and evidence | PLANNED |

## 12.12 Performance, storage and deployment tests

| ID | Test scenario | Expected result | Status |
|---|---|---|---|
| PERF-001 | Process a typical 60-120 page pair | Completes reliably within a tester-acceptable time; time target to be established | PLANNED |
| PERF-002 | Process documents near 150 pages each | No resource exhaustion; predictable memory use | PLANNED |
| LIFE-001 | Close application after a comparison | Temporary files are cleaned; no resumable session is retained | PLANNED |
| LIFE-002 | Restart application | Approved local rules and versions remain available | PLANNED |
| LIFE-003 | Run two scenarios sequentially | First scenario temporary data does not contaminate second run | PLANNED |
| WIN-001 | Build on macOS and run packaged JAR on supported Windows/JDK 17 | No OS-specific path or native dependency failure | PLANNED |
| WIN-002 | Start local dashboard | UI binds to localhost and is usable without external connectivity | PLANNED |
| WIN-003 | Store temporary files in a path containing spaces/non-ASCII characters | Java NIO handles paths correctly | PLANNED |
| SEC-001 | Disable network access during a run | Core comparison workflow still operates | PLANNED |
| SEC-002 | Process confidential local PDFs | Content remains local and is not sent to external services | PLANNED |

# 13 Test data and benchmark strategy

## 13.1 Test data categories

Use a layered corpus. Each category tests something different.

1. **Synthetic controlled fixtures** - the main source of expected/known differences.
2. **Public long policy documents** - general extraction, page count, paragraph and table stress tests.
3. **Public repeated forms** - row/section repetition and form-like structure tests.
4. **Public PDF engine corpora** - parsing, fonts, rendering and PDF interoperability tests.
5. **Company-approved sanitized examples** - only if policy permits; closest to real PLBND structure.
6. **Confidential production PDFs** - do not upload or redistribute; only process in the permitted company environment.

## 13.2 Synthetic fixtures to create

Recommended controlled PDFs:

- `identical-pair.pdf` - no differences.
- `single-word-change.pdf` - exactly one changed word.
- `case-change.pdf` - capitalization-only difference.
- `punctuation-change.pdf` - punctuation-only difference.
- `number-date-change.pdf` - changed values.
- `text-added-removed.pdf` - insertion/deletion.
- `text-duplicated.pdf` - duplicated sentence or block.
- `paragraph-reflow.pdf` - same paragraph split across different pages.
- `paragraph-word-defect-after-reflow.pdf` - reflow plus one intentional text defect.
- `heading-number-change.pdf` - same text, changed section number.
- `nested-list-change.pdf` - changed nesting/marker.
- `two-column-same-baseline.pdf` - two columns aligned at the same Y coordinate.
- `letter-spaced-heading.pdf` - tracked heading characters.
- `bordered-table.pdf` and `borderless-table.pdf` - same logical table in different visual forms.
- `cell-swap.pdf` - two values interchanged.
- `row-added-removed.pdf` - variable row count.
- `merged-cell-change.pdf` - altered span relationship.
- `empty-page.pdf` - no marks.
- `footer-only-page.pdf` - page contains only footer content.
- `header-page-number-only.pdf` - header/page number only.
- `intentionally-blank-labelled.pdf` - page says it is intentionally blank.
- `blank-before-form.pdf` and `blank-after-form.pdf` - boundary positions.
- `blank-inside-mult-page-form.pdf` - forbidden inserted blank between form pages.
- `repeated-ap1-occurrences.pdf` - repeated form type with distinct instance fields.
- `missing-form-occurrence.pdf`, `extra-form-occurrence.pdf`, `duplicate-form-occurrence.pdf`.
- `changed-form-order.pdf` - occurrence order defect.
- `cover-without-printfromid.pdf` - front/back cover identification.
- `ambiguous-bookmark.pdf` - bookmark conflicts with page content.
- `rotated-page.pdf` and `mixed-page-sizes.pdf` - geometry tests.

Synthetic fixtures should be generated deterministically and stored with a manifest describing the intended differences. The expected findings should be explicit so regressions can be measured.

## 13.3 Public long-document candidates researched previously

The following 2026 OPM/FEHB brochures were recorded as having verified physical page counts in earlier research. Recheck availability, page count and reuse terms before treating this as a current downloadable corpus.

| Document | Recorded physical pages | Testing focus | Recorded direct PDF |
|---|---:|---|---|
| BCBS Service Benefit Plan 2026 | 168 | Long-document text, benefits and tables | https://www.opm.gov/healthcare-insurance/healthcare/plan-information/plans/pdf/2026/brochures/71-005.pdf |
| Mail Handlers Benefit Plan 2026 | 154 | Long document, coverage and exclusions | https://www.opm.gov/healthcare-insurance/healthcare/plan-information/plans/pdf/2026/brochures/71-023.pdf |
| SAMBA Health Benefit Plan 2026 | 124 | Long document and same-plan annual pair | https://www.opm.gov/healthcare-insurance/healthcare/plan-information/plans/pdf/2026/brochures/71-015.pdf |
| Choice Open Access 2026 | 96 | Benefit and cost-sharing tables | https://www.opm.gov/healthcare-insurance/healthcare/plan-information/plans/pdf/2026/brochures/73-890.pdf |
| Health Net of California 2026 | 88 | Eligibility, coverage and exclusions | https://www.opm.gov/healthcare-insurance/healthcare/plan-information/plans/pdf/2026/brochures/73-898.pdf |

These PDFs are third-party public documents, not company migration pairs. They are useful for generic PDF processing, not for declaring migration rules correct.

## 13.4 Public versioned pair researched previously

SAMBA Health Benefit Plan:

- 2025 brochure: recorded 120 physical pages.
- 2026 brochure: recorded 124 physical pages.
- Same plan/brochure series: RI 71-015.
- This is a useful real-world annual-version regression pair for content changes, page shifts and table updates.

Recorded links:

- 2025: https://www.opm.gov/healthcare-insurance/healthcare/plan-information/plans/pdf/2025/brochures/71-015.pdf
- 2026: https://www.opm.gov/healthcare-insurance/healthcare/plan-information/plans/pdf/2026/brochures/71-015.pdf

Important limitation: annual edition differences are intentional plan-year changes, not expected migration defects. Use the pair to test change detection and alignment, not as a zero-difference acceptance pair.

## 13.5 Repeated-form and multi-form public sources

Previously identified candidates:

- CMS-1500 claim form: six repeated service lines; useful for repeated rows/cells.
  - https://www.cms.gov/Medicare/CMS-Forms/CMS-Forms/downloads/CMS1500.pdf
- American United Life beneficiary designation form: multiple primary/contingent beneficiary rows.
- VA SGLI supplemental beneficiary form: additional beneficiary information.
- Oklahoma EGID life insurance forms: new-hire, midyear-change, beneficiary and claim-related form variants.
  - https://oklahoma.gov/egid/life-insurance/resources.html
- City of Gainesville employee benefit forms repository: multiple employee benefit and claim forms.
  - https://www.gainesvillefl.gov/Government-Pages/Government/Departments/Risk-Management-Department/Benefit-Information-Forms
- City of St. Louis life insurance booklet and related forms were identified as a possible form/layout source.

Some sources are collections of separate PDFs rather than a single multi-form document. If combined into a synthetic package, label the result as an assembled test fixture rather than an original publisher document.

## 13.6 Technical PDF corpora and code references

Previously identified technical sources:

- PDF Association PDF Differences: https://github.com/pdf-association/pdf-differences - examples demonstrating differences in PDF structure/rendering/interoperability. Prior research noted CC BY 4.0 for the repository; verify individual files before redistribution.
- Mozilla PDF.js test PDFs: https://github.com/mozilla/pdf.js/tree/master/test/pdfs - useful for fonts, text extraction, rendering, annotations, forms and unusual structures. Check individual source/licence terms.
- Apache PDFBox: https://github.com/apache/pdfbox - primary parser project and test suite.
- PDFBox testfiles mirror: https://github.com/apache/pdfbox-testfiles - limited mirror, not the complete test suite; some files may have third-party restrictions.
- KillerPDF corpus: https://killerpdf.net/corpus - previously researched as a large mixed regression corpus. Check distribution terms and file-level permissions.
- Red6 PDFCompare: https://github.com/red6/pdfcompare - Java/PDFBox-based visual/pixel comparison reference, not a substitute for logical text comparison.

Algorithm/workflow references previously researched:

- PDF_Diff: https://github.com/robertklee/PDF_Diff - paragraph-first and word-level comparison, page reflow handling and reports. The repository licence and PyMuPDF dependency licence must be reviewed before any code reuse; PyMuPDF may carry AGPL/commercial licensing implications.
- DocDiff: https://github.com/tschnorpfeil/docdiff - paragraph alignment and accept/reject review workflow reference. Repository licence was previously noted as MIT; verify before reuse.
- PDF Compare: https://github.com/ttomohisa/htmlapps-pdf-compare - offline browser comparison and page alignment reference.
- PDF-Compare: https://github.com/grananda/PDF-Compare - vector-based/page-alignment reference.
- DiffPDF: https://github.com/JustusRijke/DiffPDF - page-level text/rendered-page regression reference.
- Nib: https://github.com/daniel-alexander4/nib - offline PDF editing/comparison reference; previously noted AGPL-3.0, so do not copy without licence review.

These projects are references for algorithms and workflows. The intended implementation remains Java/PDFBox unless a separately justified dependency is approved. Do not copy code or redistribute fixtures without reviewing licences and provenance.

## 13.7 Test corpus manifest

For each PDF fixture, store at minimum:

- `document_id`
- `document_title`
- `publisher`
- `source_url`
- `pdf_url`
- `physical_pages`
- `document_type`
- `contains_tables`
- `contains_forms`
- `contains_repeated_sections`
- `has_blank_pages`
- `version`
- `sha256`
- `downloaded_at`
- `license_notes`
- `test_purpose`
- `expected_findings` or linked test-case IDs

Preserve original source PDFs unchanged. Calculate SHA-256 hashes before processing so regressions can be reproduced.

# 14 Delivery roadmap and phase exit criteria

The roadmap is deliberately staged. Do not jump to Spring controllers or a frontend before the extraction/document model is trustworthy.

| Phase | Scope | Exit criteria |
|---|---|---|
| 0. Architecture baseline | Requirements, module boundaries, inputs, risks, test plan | This blueprint reviewed and open items tracked |
| 1. Extraction prototype | PDFBox loading, raw text, original blocks, positions, fonts, page dimensions | Reproducible extraction; source objects preserved; representative fixtures documented |
| 2. Document intelligence | Text reconstruction, columns, paragraphs, hierarchy, table/form structures | Deterministic structure with provenance; no silent source mutation |
| 3. Form identification/alignment | PrintfromID, bookmarks, page categories, repeated occurrences, page/paragraph alignment | Known forms and repeated instances align; uncertainty surfaced |
| 4. PLBND pagination | Blank-page categories and boundary rules | Business-approved rule table implemented and tested against fixtures |
| 5. Strict content comparison | Text, numbering and structural differences | Exact known changes detected; reflow does not create false text defects |
| 6. Table comparison | Table/cell relationships and form-specific layouts | Cell swaps, missing rows/columns and allowed presentation changes separated |
| 7. Rules engine | Approved rules, scoping, exceptions, versioning | No auto-approval; rule decision is traceable and versioned |
| 8. Findings workflow | Dashboard, evidence, statuses, comments and rule approval | Tester can review all candidates and explicitly approve rules |
| 9. Persistence and lifecycle | SQLite rule repository, temporary storage and cleanup | Rules survive restart; comparison session data does not |
| 10. Packaging/validation | Windows JAR deployment, offline operation, performance | Windows test pass, no absolute OS-specific paths, local-only operation |

## 14.1 Immediate next engineering sequence

At the current stage, the next steps should remain within the extraction/document-intelligence prototype:

1. Finish a robust identity-frequency preservation test for pages 1 and 2.
2. Keep `LineGroupingService` limited to grouping and retain original source blocks.
3. Validate the same grouping/preservation behaviour on additional representative pages, including a page with multiple columns if available.
4. Formalize coordinate conventions and fix the maximum-coordinate initializer in `PositionAwareTextStripper` if it remains `Float.MIN_VALUE`.
5. Design `TextReconstructionService` as a separate service; preserve raw text and block evidence.
6. Add controlled letter-spacing and word-spacing fixtures before trusting any reconstruction heuristic.
7. Only then add column detection and paragraph reconstruction.

Do not begin comparison logic until document representations and alignment foundations are reliable.

# 15 Risks, open decisions and unresolved evidence

## 15.1 Technical risks

1. **PDF extraction variability** - different producers encode text as complete strings, glyph fragments or unusual reading orders.
2. **Column contamination** - baseline-only grouping may merge blocks from separate columns.
3. **Spacing reconstruction** - horizontal gaps can represent tracking, word boundaries, tabs or layout columns. A single threshold is not reliable.
4. **Coordinate system** - rotation, crop boxes and mixed page sizes can invalidate naive geometry assumptions.
5. **Table reconstruction** - borderless tables and whitespace layouts require more than line/border detection.
6. **Form occurrence matching** - `PrintfromID` alone cannot identify a repeated instance.
7. **Blank-page classification** - page identification and page-rule evaluation must remain separate.
8. **Over-acceptance** - rules could conceal defects if scoped too broadly or inferred automatically.
9. **Licence risk** - public PDFs and GitHub code/test fixtures may have different redistribution rules.
10. **Windows portability** - hardcoded macOS paths and native dependencies must be removed/avoided.

## 15.2 Open business items

- Obtain the approved PLBND blank-page decision table and exact form-name/`PrintfromID` mappings for array, contract, specification, cover front and cover back categories.
- Record which form-specific table profiles are officially standardized and where the one-line row spacing convention applies.
- Identify the unique distinguishing JSON field for each relevant repeated array type.
- Clarify which `PrintfromID` variants and cover/contract exceptions exist in representative PLBND scenarios.
- Determine which differences require screenshot/crop evidence and which can be text/coordinate evidence only.
- Define tester roles/permissions for adding, approving, deactivating and deleting rules.
- Establish acceptable time/memory targets for a 120-150 page pair on the Windows client hardware.

## 15.3 Open technical decisions

- Spring Boot release/version compatible with the Java 17 runtime at implementation time.
- Thymeleaf versus React after the dashboard interaction requirements are prototyped; current recommendation is Thymeleaf.
- Exact SQLite JDBC version and schema migration tool; avoid adding a migration framework until schema complexity warrants it.
- Whether PDF.js is needed at all; initial recommendation is not to embed a PDF viewer unless testers request it.
- Whether visual page comparison is required for selected layout checks; PDFBox rendering may be enough initially.
- The representation format for paragraph/table/form alignment provenance.
- Confidence representation and thresholds for ambiguous matches; do not use confidence as a reason to hide a finding.

# 16 Confidentiality, safety and reproducibility

Actual client PDFs may contain confidential information. Do not upload them into ChatGPT, personal storage, public GitHub repositories or public issue trackers. Do not attempt to bypass company policy.

Use fictional/synthetic data to create tests. A sanitized corporate example may only be used if the employer's policy explicitly allows it. If production data is processed, it should remain in the approved local client environment.

Keep test fixtures reproducible:

- Never overwrite original public/reference PDFs.
- Store source URLs and licence notes.
- Record SHA-256 hashes.
- Store the expected change description with each synthetic pair.
- Keep test output separate from fixture inputs.
- Avoid logging full confidential document text unnecessarily.

# 17 Current project status at a glance

| Area | Current state |
|---|---|
| Requirements gathering | Detailed first-pass requirements consolidated |
| PLBND focus | Confirmed |
| Full Policy QA / Focused Form QA | Confirmed workflows |
| Local-only deployment | Confirmed constraint |
| Java 17 / Maven | Installed and configured |
| PDFBox 3.0.6 | Integrated |
| PDF extraction | Working prototype |
| Original text block geometry/font metadata | Available in prototype |
| Segment-preserving visual grouping | Implemented and checked on sample pages 1 and 2 |
| Text reconstruction | Not implemented; intentionally separated |
| Column detection | Not started |
| Paragraph reconstruction/alignment | Not started |
| Form identification | Not started |
| Repeated form occurrence matching | Not started |
| PLBND blank-page engine | Requirements partly clarified; no implementation |
| Text/structure/table comparison | Not started |
| Rules repository | Not started |
| Findings dashboard | Not started |
| SQLite/Spring Boot/frontend | Proposed, not installed in current prototype |
| Windows packaging | Not started |

# 18 Project continuity note

When continuing this work, use this document as the consolidated working baseline. Do not ask the developer to restate the known requirements. Work incrementally and change one architectural concern at a time.

The current task is still the extraction/document-intelligence foundation. The next deliverable should be a reliable preservation test and improved extraction diagnostics, followed by carefully tested text reconstruction. Do not start the comparison engine or UI prematurely.

Challenge assumptions where the evidence is weak. Clearly distinguish observed facts, inferred behaviour and unconfirmed business rules. Never claim that a test passed unless it was actually executed.
