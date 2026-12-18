# AIVRA

### Decision support for M&A, post-merger integration and divestitures

AIVRA is an MIT-licensed, AI-ready decision-support platform designed to help organizations and consulting teams navigate the complexity of mergers, acquisitions, divestitures and IT integration.

M&A transactions require teams to understand overlapping application landscapes, evaluate technology integration options, identify potential cost synergies, manage transition service agreements (TSAs), and coordinate integration activities across multiple stakeholders.

AIVRA brings these related activities into a unified workspace, with the objective of enabling more structured, transparent and evidence-informed transaction decisions.

## Why AIVRA?

AIVRA is designed around six business objectives:

- **Improve transaction visibility:** Establish a shared view of buyer and target application landscapes, software licenses and transition services.
- **Support integration decisions:** Provide a foundation for evaluating application retention, consolidation, migration and retirement options.
- **Evaluate financial opportunities:** Support structured assessment of potential savings, transition costs and alternative scenarios.
- **Manage transition services:** Track TSA commitments, ownership, milestones and source-reported risks.
- **Improve execution planning:** Establish foundations for integration playbooks, activities, dependencies and milestones.
- **Maintain decision transparency:** Preserve source evidence, assumptions, uncertainties and human review separately from AI-generated recommendations.

## Who is AIVRA for?

- M&A and divestiture advisory teams
- Post-merger integration professionals
- Management and technology consultants
- Enterprise architects and CIO advisory teams
- IT transformation and integration management offices
- Corporate development and private equity operating teams
- Researchers and developers building enterprise decision-support solutions

## Current release: Public Preview

AIVRA currently provides a locally runnable public preview using fictional buyer and target transaction data.

Visitors can explore application inventories, map synthetic application data, review software license positions, manage synthetic TSA records and view available integration health metrics.

The repository also contains protected and offline-tested foundations for AI-assisted application rationalization, license analysis, cost synergy estimation, scenario comparison, playbook generation and an M&A assistant.

These advanced capabilities are not currently enabled for public use. Public AI inference is disabled, and unavailable results are explicitly identified rather than simulated.

The public preview requires no sign-in, API key or external AI service.

**Important:** AIVRA is under active development. It is intended for demonstration, evaluation and development using synthetic or test data. It is not a production transaction management system and should not be used with confidential deal information or relied upon for approved financial, legal or transaction decisions.

### Available in the Public Preview

| Module | Current functionality |
| --- | --- |
| Home | Shared synthetic transaction overview |
| Data Mapper | Application inventories, CSV preview, manual column mapping and publication to the demo session |
| License Optimizer | Read-only buyer and target software license inventories |
| TSA Tracker | Create, edit, filter and export synthetic TSA records |
| Integration Health | Application counts, TSA status metrics and module navigation |
| Shared demo session | Browser-tab session data and sample data reset |

### Protected or offline-tested capabilities

The following engineering foundations exist in the repository but are not operational features of the ordinary public preview.

| Module | Implemented foundation | Public availability |
| --- | --- | --- |
| Application Rationalization | AI analysis, recommendation review and exports | Readiness only |
| License Optimizer | AI findings and provisional selection | Inventory only |
| Cost Synergy Estimator | Financial calculations, assumptions and exports | Readiness only |
| Scenario Modeling | Baseline and alternative comparison | Readiness only |
| Playbook Generator | Generation, review and Markdown/JSON exports | Readiness only |
| AI M&A Assistant | Context-aware questions, citations and conversation controls | Question preparation only |
| Integration Health | Broader protected-result metrics | Partial functionality |

A separate founder-only local-live Application Rationalization configuration is documented in the repository. It does not enable AI in the ordinary public preview.

### Planned capabilities

The seven existing sidebar features marked **Planned** are static placeholders, not operational features.

## Public Preview — Screenshots

Explore the public preview with the fictional Northstar/Meridian transaction. These screenshots use a consistent 1920 × 1080 browser viewport; protected AI capabilities remain unavailable.

### Home dashboard

Understand the example transaction at a glance, with buyer and target application counts, license positions and transition services in one workspace.

![AIVRA Home showing the fictional Northstar and Meridian transaction overview](docs/screenshots/home-dashboard.png)

### Data Mapper

Review buyer and target application inventories to establish a shared starting point for integration discussions.

![Data Mapper showing the synthetic buyer application inventory](docs/screenshots/data-mapper.png)

### License Optimizer

Review synthetic software license quantities, estimated usage and annual spend together. The public inventory is read-only; AI findings and savings recommendations are unavailable.

![License Optimizer showing read-only synthetic license positions and annual spend](docs/screenshots/license-optimizer.png)

### TSA Tracker

Keep transition service ownership, dates and source-reported status visible to support handover planning.

![TSA Tracker showing synthetic transition services, status filtering and ownership](docs/screenshots/tsa-tracker.png)

### Integration Health

See current application inventory counts and available TSA metrics, with protected results explicitly marked unavailable. These are illustrative source observations, not verified deal KPIs.

![Integration Health showing application counts and unavailable protected analysis metrics](docs/screenshots/integration-health.png)

For a short walkthrough of these five modules, use the [80-second manual demo recording script](docs/demo/public-preview-recording-script.md).

## Quick Start — Explore AIVRA

Try the AIVRA Public Preview locally using the included fictional M&A transaction dataset.

No account, API key, environment variables or external AI services are required.

### Prerequisites

- Git
- Node.js 24.22.1 or a newer release within major version 24
- npm 11.19.1 (verified version)

### 1. Clone and launch

```sh
git clone https://github.com/vamshirahul/AIVRA.git
cd AIVRA
npm ci
npm run dev
```

Open http://localhost:3000 in your browser.

### 2. Explore a fictional M&A transaction

The included Northstar/Meridian dataset provides a synthetic buyer and target transaction environment.

Start with the following workflow:

1. **Home:** Understand the transaction overview.
2. **Data Mapper:** Explore buyer and target application inventories.
3. **License Optimizer:** Review software license positions and annual spend.
4. **TSA Tracker:** Explore, create or update synthetic transition service records.
5. **Integration Health:** Review available application and TSA metrics.
6. **Reset:** Restore the original demonstration dataset.

Application Rationalization, Cost Synergy, Scenario Modeling, Playbook Generator and the AI Assistant expose readiness or preparation interfaces. Their protected analysis capabilities are not enabled in the public preview.

### 3. Validate the application

Stop the development server and run:

```sh
npm run check:ci
npm start
```

For detailed setup, troubleshooting, browser validation and engineering documentation, see the [Local development](#local-development) section below.

Use synthetic or test data only. Do not enter confidential transaction information.

---

## Original technical documentation

# AIVRA
M&amp;A / Divestiture Activity Helper

## Local development

Use Node.js 24.22.1 (supported engine: 24.22.1 or newer within major 24) and npm 11.19.1.
The verified environment is Node.js 24.22.1 and npm 11.19.1;
`.nvmrc` records the tested Node version. Install from the repository root:

```sh
npm ci
npm run dev
```

Open <http://localhost:3000> to see **AIVRA Public Preview**. No sign-in,
environment variables, API keys, or external services are required.
Stop the server with Ctrl+C.

Run the shared offline checks (includes TypeScript and one production build):

```sh
npm run check:ci
npm start
```

On Windows PowerShell, use `npm.cmd` in place of `npm` if execution policy
blocks `npm.ps1`. Development and production servers use the same default
port, so stop one before starting the other.

The current A1 Coastal Navy workspace includes shared synthetic session data and
offline AI foundations. Lint is not configured. Dependency versions are pinned in
`package.json` and `package-lock.json`; use `npm ci` to reproduce them.
The PR/main Foundation CI job runs the same checks without browser tooling,
credentials, AISFA, live AI or deployment. For telemetry settings, fresh-clone
setup, optional independent browser checks, troubleshooting and CI logs, see
[Local development and CI](docs/development/U00.09_Local_Development_and_CI.md).

## Optional founder local-live ALA

The separate [local ALA setup](docs/development/Local_Live_ALA.md) connects only
Application Rationalization to a guarded, loopback-only OpenAI path. OpenRouter
wiring is included but fallback is **off by default** and never uses a dummy key.
Use the dedicated `npm run dev:local-ala` launcher and private operator-supplied
configuration; ordinary/public/production AI remains disabled. Real calls may
incur charges and were not run by Codex. This does not authorize deployment.

## Shared synthetic data (U00.02)

Run `npm run validate:fixture` to check the shared Zod contracts, fictional
Northstar/Meridian dataset, record links, and deliberately invalid cases.
See [the shared demo data contract](docs/contracts/U00.02_Shared_Demo_Data_Contract.md)
for field definitions, versions, null handling, and future module import paths.

## Responsive workspace (U00.03)

The current UI uses the founder-approved **A1 Coastal Navy** theme (ADR-011).
Home shows counts from the shared fictional session. Data Mapper now offers a
read-only Buyer/Target application inventory preview; Application Rationalization
has a readiness-only Analyze action, License Optimizer shows the shared read-only
license inventory, TSA Tracker shows current linked synthetic services, and Cost
Synergy and Scenario Modeling have readiness workspaces.
Integration Health shows validated application/TSA counts and explicit unavailable states for protected analysis, estimates and Playbook results.
The Assistant has a question-preparation workspace with Ask unavailable; Playbook has an availability-only
Generate action. Live AI remains disabled.

| Group | Page | Route |
| --- | --- | --- |
| Overview | Home | `/` |
| Overview | Integration Health Dashboard | `/integration-health` |
| Prepare | Data Mapper Engine | `/data-mapper` |
| Analyze | Application Rationalization | `/application-rationalization` |
| Analyze | License Optimizer | `/license-optimizer` |
| Model | Cost Synergy Estimator | `/cost-synergy` |
| Model | Scenario / What-if Modeling | `/scenario-modeling` |
| Execute | Playbook Generator | `/playbook-generator` |
| Execute | TSA Tracker | `/tsa-tracker` |
| Ask AIVRA | AI M&A Assistant | `/ai-assistant` |

Below 1024px, **Open menu** expands the same navigation in the page flow.
Enter/Space toggles it; Escape closes it and returns focus to the toggle.
Selecting a destination closes it. The first keyboard stop skips to main content.

See [U00.03 validation and screenshots](U00.03_VALIDATION.md) for design tokens,
focused browser checks, evidence, and manual review steps.

The sidebar also displays seven **Future Features**, each marked **Planned**.
These are static icons and labels, with no links, keyboard stops or functionality.

Data Mapper tabs show current session source fields and stable IDs, with a
keyboard-accessible scrollable table. Independent Buyer/Target CSV drafts now
parse locally for preview only: UTF-8 `.csv`, at most 500,000 bytes and 50 data rows.
Select synthetic/test data only; no confidential transaction information. Drafts
are not uploaded or saved and disappear on leaving the module/refresh. Manual
mapping and **Confirm Mapping** produce a **Mapping confirmed (draft only)** state.
A separate reviewed **Publish to demo session** action can replace that side's
shared applications in browser-tab session storage. Colliding IDs or orphaned
license/TSA links block publication; linked records are never repaired/deleted.
Source IDs/name/function are required; optional blanks become null; no IDs or
mappings are guessed. Meaningful publication increments the application source
revision; fixture dataset version remains 1.0.0. No-op publication changes nothing.
Run `npm run check:data-mapper`, `npm run check:csv-preview` and
`npm run check:column-mapping` and `npm run check:publish-applications` (all in `check:ci`).
See the [inventory contract](docs/contracts/U01.01_Sample_Inventory_View_Contract.md),
[CSV draft contract](docs/contracts/U01.02_CSV_Selection_Preview_Contract.md) and
[mapping contract](docs/contracts/U01.03_Column_Mapping_Validation_Contract.md) and
[publication contract](docs/contracts/U01.04_Published_Session_Dataset_Contract.md) and
[U01.04 validation](U01.04_VALIDATION.md).

## Read-only license inventory (U05.01 — in review)

License Optimizer displays current shared license positions from both Buyer and
Target, joined by exact application ID to the current application name/side. The
table shows source IDs, vendor/product, entitled quantity, estimated usage, annual
license spend in the deal currency, renewal date and full notes. Zero is known zero;
null/missing values say Unknown. All quantities and amounts are fictional, not
contract evidence or verified entitlements. No AI license analysis has run.
The view follows existing shared session edits, refresh/navigation and Reset; it
adds no editing, selection, analysis, optimization, export or cost-synergy behavior.
Run `npm run check:license-inventory` (also in `check:ci`). See the
[license view contract](docs/contracts/U05.01_License_Inventory_View_Contract.md) and
[validation](U05.01_VALIDATION.md). Server-only findings and the advisory CSE
handoff are described below; public license analysis remains disabled.

## License LLM findings foundation (U05.02 — in review)

The server-only `licenses/v1` contract builds a frozen request from the current
shared session and validates model-authored findings, exact license/app joins,
evidence pointers, coverage, provenance and source freshness. The guarded router
is exercised only with fabricated offline test providers/store. No local license
recommendation or savings rules, public inference endpoint, result display,
review/selection or cost-synergy integration is added. The inventory still says
**No AI license analysis has run** and live AI stays disabled.
Run `npm run check:license-findings` (also in `check:ci`). See the
[license LLM contract](docs/contracts/U05.02_License_LLM_Findings_Contract.md) and
[validation](U05.02_VALIDATION.md), including the unverified 200-license narrative
capacity at the unchanged 2,048-token output cap and remaining activation gates.

## Provisional license review (U05.03 — in review)

A server-only projection revalidates license findings, captured evidence,
coverage, provenance and current source identity before temporary visitor review.
The isolated review component supports **Selected for further review — unapproved**,
**Not selected**, and **Clear selection / restore unreviewed**. Choices live only
in mounted component memory, separately from unchanged original AI findings.
Shared license references and overlapping selections remain explicit; no financial
totals, automatic conflict resolution, exports or CSE integration are provided.
The public page continues to show only the real inventory and AI-disabled notice:
there is no trusted populated-result delivery or live AI path yet.
Run `npm run check:license-review` (also in `check:ci`). See the
[review contract](docs/contracts/U05.03_License_Review_Selection_Contract.md) and
[validation](U05.03_VALIDATION.md) for state/identity rules, SSR versus public-browser
evidence, and remaining live-delivery/quality gates. Numeric license aggregation
remains gated separately.

## Cost Synergy calculation foundation (U03.01 — in review)

The separate [Cost Synergy calculation contract](docs/contracts/U03.01_CSE_Calculation_Contract.md)
provides `cse/calculation/v1` pure arithmetic from explicit included assumptions:
annual savings, once-only migration/transition costs and an undiscounted whole-year
net benefit. It uses exact integer CAD cents, preserves unknowns and original AI
recommendations, and withholds overlapping whole-application spend claims.
Run `npm run check:cse-calculation` (also in `check:ci`); see
[U03.01 validation](U03.01_VALIDATION.md). The public CSE screen remains an
honest no-analysis state. Editable estimates are supported only with a protected
current reviewed context (see U03.02 below); guarded downloads are described in U03.03.
Selected-license advisory
data uses the separate handoff below. Numeric license contributions remain disabled.

## Editable Cost Synergy workspace (U03.02 — in review)

Cost Synergy now has an A1 Coastal Navy readiness screen and an internal editor
for a protected, current reviewed ALA context. Visitors can explicitly include
actions and enter exact CAD assumptions/basis notes and a whole-year horizon;
Calculate/Recalculate uses unchanged `cse/calculation/v1`, retaining unknowns,
coverage warnings and double-count safeguards. Inputs, previous/current estimates
and original AI/visitor layers stay separate; financial drafts exist only in memory
and clear on source/review change, navigation or refresh. No automatic savings.
The public page still has **no validated ALA analysis** and shows no populated
editor or simulated result. Live AI and numeric license aggregation remain disabled.
Run `npm run check:cse-editor` (also in `check:ci`). See the
[editor contract](docs/contracts/U03.02_CSE_Editable_Estimate_Contract.md) and
[validation/browser evidence](U03.02_VALIDATION.md). Saved scenarios remain future.

## Cost Synergy estimate downloads (U03.03 — in review)

For a protected current calculated estimate, secondary **Download estimate JSON**
and **Download estimate CSV** actions preserve exact CAD cents, assumptions,
inclusions/exclusions, source/review identity, original AI versus visitor layers,
coverage, warnings and nulls. The versioned `cse/estimate-export/v1` artifact uses
unchanged `cse/calculation/v1` arithmetic. Incomplete estimates stay explicitly
incomplete; invalid/not-computable estimates have no download. Every edit revokes
export until recalculation; stale/reset results and previous snapshots cannot export.
Files are bounded to 1,500,000 UTF-8 bytes; CSV includes formula protection.
The public page still has no trusted result or download buttons. No live AI, saved
scenarios, database or new dependencies. Run `npm run check:cse-export` (also in
`check:ci`). See the [export contract](docs/contracts/U03.03_CSE_Estimate_Export_Contract.md)
and [validation evidence](U03.03_VALIDATION.md).

## One alternative scenario (U11.01 — in review)

An internal protected workspace can explicitly clone current reviewed ALA actions
and validated CSE assumptions into an immutable baseline and exactly one editable
alternative. Scenario-only disposition/destination hypotheses and financial inputs,
notes, inclusion and horizon stay separate from original AI advice, existing visitor
overrides and baseline data. Existing ALA/CSE validation is reused; source/review/
baseline changes clear the transient scenario. Nothing persists or calls AI.
The real public page has **no validated reviewed ALA/CSE baseline** and shows only
readiness links. Protected live-result/current-draft delivery remains unavailable.
The comparison below uses explicit visitor financial inputs; U11.03 adds protected
provenance and exports. Run `npm run check:scenario-baseline` (also in `check:ci`).
See the [scenario contract](docs/contracts/U11.01_Scenario_Baseline_Alternative_Contract.md)
and [validation/browser evidence](U11.01_VALIDATION.md).

## Scenario financial comparison (U11.02 — in review)

For a protected current scenario, **Compare scenarios** calculates both sides with
the unchanged CSE engine and shows exact signed CAD-cent differences. Disposition
hypotheses remain separate: changing a label never generates savings. Missing values
stay unknown and mismatched/unknown horizons withhold period savings/net differences.
Edits hide old comparisons; unsaved forms must be saved/restored before comparing.
The actual public page still has no trusted baseline or populated comparison.
No new AI, persistence or dependency. Run `npm run check:scenario-comparison`
(also in `check:ci`). See the [comparison contract](docs/contracts/U11.02_Scenario_Comparison_Contract.md)
and [validation evidence](U11.02_VALIDATION.md).

## Scenario provenance and export (U11.03 — in review)

A protected, explicitly compared current scenario shows original model/source/review
provenance and evidence separately from baseline visitor overrides and alternative
hypotheses. Download **JSON or CSV** preserves both scenarios, original CSE results,
exact cents, assumptions, nulls, coverage, conflicts, exclusions and limitations.
Every raw edit, failed/successful Save, restore/reset, failed Compare or source change
revokes download until a new successful Compare. Invalid/not-computable/unauthorized
results cannot download. Files are bounded to 1,500,000 UTF-8 bytes; CSV protects
formula-like text and retains detailed evidence in typed JSON-bearing rows.
The public page remains readiness-only with no trusted baseline, simulated result
or export controls. No new AI, dependency, persistence or deployment. Run
`npm run check:scenario-export` (also in `check:ci`). See the
[export contract](docs/contracts/U11.03_Scenario_Provenance_Export_Contract.md) and
[validation evidence](U11.03_VALIDATION.md).

## TSA service inventory (U07.01 — in review)

`/tsa-tracker` displays the current shared synthetic TSA records with stable IDs,
service/provider/recipient/owner, exact ISO dates, source statuses, exit milestones,
risk notes and linked application IDs, Buyer/Target sides and current names.
Unknown fields stay unknown; omitted relationship information differs from an empty
link list. The accessible table scrolls within its region on smaller screens.
U07.02 below adds session interactions; U07.03 adds source exports and TSA counts.
No date-derived risk, AI, new dependencies or new persistence. Run `npm run check:tsa-inventory`
(also in `check:ci`). Optional Chromium: `node scripts/check-demo-session-browser.mjs
--tsa-browser` with `AIVRA_CHROMIUM_PATH` and local `AIVRA_BASE_URL`.
See the [view contract](docs/contracts/U07.01_TSA_Inventory_View_Contract.md) and
[validation evidence](U07.01_VALIDATION.md).

## TSA session creation, editing and filtering (U07.02 — in review)

Add TSA implements approved **TSA-CREATE-001**: a generated `tsa-${crypto.randomUUID()}`
identity, required title/provider/recipient/explicit status, optional source fields
and current application references, complete source/session validation and one atomic
append/revision advance. Unknown relationship information differs from recorded empty
links. Existing-record editing covers status, owner, dates, milestone and risk notes;
IDs, title/provider/recipient and existing relationships remain read-only.
Save checks the latest source and rejects stale drafts; Cancel/no-op Save preserve
source/revisions. Reset discards drafts and restores the sample. Status filters are
temporary and do not mutate records. Date/milestone attention compares known ISO
dates to the displayed UTC reference, without thresholds, risk inference or status
transitions. Existing browser storage failures retain memory-only work with a notice.
U07.03 below adds exports and TSA dashboard counts. No deletion, live AI or new dependencies. Run
`npm run check:tsa-edit` (also in `check:ci`), and optional Chromium
`node scripts/check-demo-session-browser.mjs --tsa-edit-browser`.
See the [U07.02 contract](docs/contracts/U07.02_TSA_Edit_Status_Filter_Contract.md)
and [validation evidence](U07.02_VALIDATION.md).

## TSA summary exports and Integration Health counts (U07.03 — in review)

Download the **entire saved TSA inventory as CSV or JSON**, independent of the status
filter. Exact source fields/IDs/statuses/dates/nulls/relationship distinctions and
current linked app names/sides are retained, with session/source revisions and a
synthetic/unapproved disclosure. Open Add/Edit drafts disable downloads. Every click
reads and validates the latest controller snapshot and rechecks it before dispatch;
invalid, changed or over-limit sources produce no partial file. Both complete files
are bounded to 512,000 UTF-8 bytes; CSV protects formula-like text.
`/integration-health` displays Total, Planned, Active, At Risk and Completed from all
current saved records. Counts follow creation/status changes and Reset; unavailable
source is not zero. Broader health metrics remain planned, with no derived-result
registration, score, predicted risk, live AI or new persistence/dependencies.
Run `npm run check:tsa-export-health` (also in `check:ci`); optional Chromium:
`node scripts/check-demo-session-browser.mjs --tsa-export-browser`.
See the [U07.03 contract](docs/contracts/U07.03_TSA_Export_Integration_Health_Contract.md)
and [validation evidence](U07.03_VALIDATION.md).

## Selected license advisory handoff (U05.04 — in review)

`licenses/cse-handoff/v1` carries only explicitly selected provisional findings,
unchanged original AI content, the separate visitor selection snapshot, exact
source cost evidence and application spend ownership. Optional current CSE ALA
claims can be compared through the existing whole-spend guard. Repeated license
or application ownership remains visible and withheld; no savings are inferred,
summed or inserted into `cse/calculation/v1`. Unknown and zero remain distinct.
The current-source consumer gate rechecks result/review/source and comparison;
the structural reader alone is not authentication or freshness verification.
No public result delivery, UI, API, export or storage is added. Run
`npm run check:license-cse-handoff` (also in `check:ci`). See the
[handoff contract](docs/contracts/U05.04_License_CSE_Handoff_Contract.md) and
[validation](U05.04_VALIDATION.md). Financial assumptions/allocation and enabling
license aggregation require separate approval; existing CSE arithmetic is unchanged.

## Browser demo session (U00.05)

The current synthetic deal is shared across routes and saved in this tab's
`sessionStorage`. Same-tab refresh restores validated edits. A normal new tab has
its own session; duplicated/opener tabs may start with a copied snapshot under
browser rules. This is temporary browser storage, not secure confidential-data
storage. Use fictional data only.

**Reset demo session** asks for inline confirmation. **Cancel** keeps the current
data; **Confirm reset** restores the original example and clears analysis metadata.
If browser storage is unavailable, the session continues in memory with a notice
that changes may be lost on refresh. Invalid saved data recovers to the original
example with a recovery notice. Home names/counts now follow the current session.

Run `node scripts/check-demo-session.mts` for focused state/persistence checks.
See [the session contract](docs/contracts/U00.05_Browser_Session_Contract.md) for
typed update/freshness APIs and [validation evidence](U00.05_VALIDATION.md) for
browser commands and limitations.

## Internal AI adapter (U00.06)

The server-only AI SDK adapter is an offline-testable foundation, not an enabled
AI feature. The public ALA readiness endpoint always rejects without invoking it;
live OpenAI dispatch remains
hard-blocked pending all model, durable-store, budget, ingress and release gates
in the U00.07 contract; the offline controls alone do not authorize live inference.
No API key is needed to run `npm run check:ai-adapter`.
See [the adapter contract](docs/contracts/U00.06_Server_AI_Adapter_Contract.md)
and [validation results](U00.06_VALIDATION.md).

## Application Rationalization contract (U02.01 — in review)

The server-only `ala/v1` contract builds requests from the current shared session,
validates structured multi-application findings/action destinations and checks
application references, sides and coverage. All overlap/disposition decisions remain
LLM-owned. The contract itself does not invoke models or store results; the
U02.02 readiness-only action below does not activate inference.
Run `npm run check:ala-contract` for synthetic offline contract/adapter tests
(also in `check:ci`). See [the ALA contract](docs/contracts/U02.01_ALA_LLM_Contract.md)
and [U02.01 validation](U02.01_VALIDATION.md), including current output-cap limits.

## Analyze applications readiness (U02.02 — in review)

Application Rationalization shows current shared counts/revision and one explicit
**Analyze applications** button. Today it checks availability only: a body-free
POST to `/api/ai/ala` always returns 503/no-store without reading a dataset or
invoking router/provider/store. No model label, fake finding or analysis grid is
displayed. Mount/reset/navigation never call AI. Source data is retained on errors.
The separate server-only orchestrator is tested through the guarded router with
fake providers/store only, preserving complete/incomplete coverage and source tokens.
Run `npm run check:ala-action` (also in `check:ci`). See the
[response contract](docs/contracts/U02.02_ALA_Analyze_Response_Contract.md) and
[validation](U02.02_VALIDATION.md). Live activation gates remain outstanding.

## Read-only rationalization results (U02.03 — in review)

A read-only presenter supports validated ALA findings/actions, exact Buyer/Target
IDs, captured evidence, rationales, qualitative uncertainty, coverage and provenance.
Its server boundary rechecks coverage and captured/current source digests; invalid
or outdated input yields no rows. Fabricated results exist only in offline tests.
The public page shows **No AI analysis has been run** and the existing readiness
action still returns 503; populated live result delivery remains blocked integration.
The original presenter stays read-only; temporary visitor overrides use the separate
layer below. Result storage and recommendation rules are not implemented; explicit
reviewed exports are described below.
Run `npm run check:ala-grid` (also in `check:ci`). See the
[grid contract](docs/contracts/U02.03_ALA_Results_Grid_Contract.md) and
[validation](U02.03_VALIDATION.md) for tests, limitations and activation gates.

## Temporary recommendation review (U02.04 — in review)

The isolated review workspace supports visitor disposition/destination overrides,
nonblank change justification, Cancel and Restore AI suggestion for a trusted
current/incomplete result. Original AI actions, evidence and provenance stay intact;
visitor changes are explicitly unapproved drafts. Overrides live only in mounted
component memory and disappear on refresh/navigation or result invalidation.
The public page still receives only an absent result: no populated recommendations
or review controls, no simulated analysis, and no live AI activation.
Run `npm run check:ala-review` (also in `check:ci`). See the
[review contract](docs/contracts/U02.04_ALA_Review_Overrides_Contract.md) and
[validation](U02.04_VALIDATION.md) for exact validation and pending integration/UAT.

## Reviewed results export (U02.05 — in review)

For a genuine trusted current/incomplete result, the review workspace can explicitly
download the latest saved local review draft as **JSON or CSV**. JSON is the lossless
`ala/review-export/v1` contract; CSV is a table view with provenance, coverage and
spreadsheet formula protection. Both preserve original AI recommendations separately
from effective visitor proposals and remain unapproved. Derived files are bounded to
1,000,000 UTF-8 bytes; oversized output fails without truncation.
The strict future-consumer reader retains original evidence/rationale/provenance and
incomplete status while exposing effective actions. No downstream module is wired.
The public page still has no trusted result to export and shows no download buttons.
Run `npm run check:ala-export` (also in `check:ci`). See the
[export contract](docs/contracts/U02.05_ALA_Reviewed_Export_Contract.md) and
[validation](U02.05_VALIDATION.md) for field/version semantics, CSV limitations and gates.

## Playbook input/output foundation (U04.01 — in review)

The server-only `playbook/input/v1` and `playbook/output/v1` contracts define
source-grounded draft phases, actions, proposed ownership roles, dependencies,
assumptions, risks and milestones. Input preparation reuses the validated original
ALA result, saved visitor review, existing scenario validation/CSE arithmetic and
current TSA records. It preserves original advice, baseline review and alternative
hypotheses separately, with explicit missing context and source freshness checks.

The U04.02 guarded generation foundation now carries this domain input through a
strict Playbook-only structured context. Public AI remains disabled. U04.03 now
provides an isolated, source-authorized review workspace; U04.04 adds explicit
reviewed Markdown/JSON exports below.
Run `npm run check:playbook-contract` (also in `check:ci`). See the
[contract](docs/contracts/U04.01_Playbook_Contract.md) and
[validation](U04.01_VALIDATION.md) for trust boundaries and limits.

## Guarded Playbook generation (U04.02 — in review)

The internal server-only owner offers explicit Generate and Regenerate operations
through the existing guarded router. Both require fresh protected source reads,
strict original/review/scenario validation and independent budget/rate/concurrency
authorization. Stale/invalid results are withheld; failed regeneration retains the
prior immutable draft without treating it as current after source changes.

The public **Generate playbook** button only checks availability with a body-free
POST. `/api/ai/playbook` always returns 503/no-store; it reads no request or environment
and cannot call AI. No fabricated draft is displayed. Regenerate remains unavailable
on the public page because there is no validated draft. Reset/navigation abort checks.

The measured offline 30-app fixture requires 114,119 UTF-8 bytes including the full
invocation and output schema, below the unchanged 128,000-byte cap. Larger inputs
can fail without truncation. Mock results do not establish practical model quality
or feasibility under the unchanged 2,048-output-token limit.
Run `npm run check:playbook-action` (included in CI). See the
[guarded generation contract](docs/contracts/U04.02_Playbook_Guarded_Generation_Contract.md)
and [validation](U04.02_VALIDATION.md) for field scope, trust and activation gates.

## Temporary Playbook review (U04.03 — in review)

A current owner-issued Playbook can be reviewed in an A1 workspace. Visitor changes
use a separate `playbook/review-draft/v1` overlay bound to the exact result and source.
Activity title/description/proposed role and milestone title/proposed date/basis
support Save, Cancel, Restore and field validation. Original AI data/provenance,
uncertainty, dependencies, activity links and source references remain read-only.
Saving proposes a change; it does not approve work, assign people or create obligations.

The server review-source seam verifies U04.02 issued ownership/currentness; local
session identity and digest checks are additional safeguards. Revoked/stale/replaced
sources discard the open editor. Overlays live only in the mounted workspace and
are discarded on navigation, refresh or Reset; no storage/persistence was added.

The public page has no protected result source and shows an unavailable review
notice. No fabricated activities or editor are exposed; the existing availability
button and unconditional503 endpoint remain. Populated tests run in an isolated
loopback harness outside Next's routes/build. Reviewed exports are described below;
live activation remains deferred. Run `npm run check:playbook-review` (also in CI). See the
[review contract](docs/contracts/U04.03_Playbook_Review_Edit_Contract.md) and
[validation](U04.03_VALIDATION.md).

## Reviewed Playbook exports (U04.04 — in review)

A genuine current owner-issued Playbook and saved review can explicitly download
**Markdown and JSON**. `playbook/review-export/v1` keeps the complete original AI
outcome/provenance/evidence separate from visitor patches and phase-ordered effective
activities/milestones. Both files use one frozen current capture, retain incomplete
coverage/unknowns/current revisions and prominently remain illustrative/unapproved.
Markdown treats model/visitor strings as literal escaped text; JSON preserves
exact text/null/order. Fixed filenames and a 1,500,000 UTF-8 byte cap apply separately
to capture and each format, without changing model or review limits.

Open edits, stale/unauthorized/invalid sources, changed sessions/drafts and revoked
permits prevent downloads. Browser errors retain review data and report failure.
Public source remains absent: no fake results or download buttons appear,
and Playbook availability remains503/no-store. Nothing activates AI or persistence.
Run `npm run check:playbook-export` (also in CI). Optional isolated Chromium:
`node scripts/check-playbook-review-browser.mjs --export`; set installed
`AIVRA_CHROMIUM_PATH` and a loopback `AIVRA_BASE_URL` for real production-page checks.
See the [export contract](docs/contracts/U04.04_Playbook_Reviewed_Export_Contract.md)
and [validation](U04.04_VALIDATION.md). Protected public delivery and integrated
live-quality/accessibility/release UAT remain separate future work.

## Assistant context/reference contract (U10.01 — in review)

The server-only `assistant/context/v1` builder assembles current synthetic source
records plus available validated ALA/review, license findings, visitor financial
assumptions and original/reviewed Playbook content. Original AI drafts, provenance,
uncertainty and visitor changes remain separate. Absent, stale, invalid, unavailable
and incomplete sections receive explicit labels; no facts or answers are fabricated.

An authoritative current-source reader, issued snapshot ownership and full-context
freshness checks protect the bounded typed reference catalog. Context plus fixed
server instructions must fit the existing 128,000 UTF-8 byte limit; catalog/citations
are bounded to 400 without truncation. Instructions stay separate from untrusted
source text. No AI call, question box, history, endpoint, UI or persistence is added.
The public Assistant remains an introduction with AI disabled. U10.02 owns Ask and
typed gateway integration; U10.03 owns chat presentation. This domain contract is
not an invocation and cannot bypass the guarded router or enable live providers.

Run `npm run check:assistant-context` (also in `check:ci`). See the
[contract](docs/contracts/U10.01_Assistant_Context_Reference_Contract.md) and
[validation](U10.01_VALIDATION.md) for exact G2 scope, authority boundaries,
offline evidence, remaining live gates and rollback.

## Guarded Assistant Ask foundation (U10.02 — in review)

The internal server-only Assistant owner supports explicit Ask using a current
U10.01 context and an opaque conversation handle. Questions and prior responses
remain untrusted JSON data. Structured answers require supported typed citations
or explicit insufficient evidence, full missing-context labels and unapproved/
synthetic disclosures, with actual guarded-adapter model/routing provenance.
History is in memory only: four exchanges and 32,000 UTF-8 bytes, bound to the exact
session/context. Source/Reset/review/assumption/Playbook changes revoke it. Invalid,
stale or oversized responses are withheld; ordinary failures retain current history.

Typed `context.assistant` passes through the existing guarded router and independent
budget/rate/concurrency protections. Complete request/history/output-schema bytes
must fit the existing 128,000-byte cap; model output64KB and token authorization2,048
stay unchanged. No flat citations are fabricated and nothing is packed into user_text.
Larger contexts/history can fail without truncation. Original upstream schema exports
remain compatible after data-only extraction to prevent circular dependencies.

U10.02 introduced no public chat UI, Ask button, endpoint,
fake answer, live providers, storage or deployment. U10.03 owns chat presentation;
U10.04 and live/source-delivery/release gates remain separate. Run
`npm run check:assistant-ask` (also in CI). See the
[Ask contract](docs/contracts/U10.02_Assistant_Ask_Contract.md) and
[validation](U10.02_VALIDATION.md).

## AI budget and fallback foundation (U00.07 — in review)

The internal router now supports independently capped paid/fallback paths,
atomic reservation/settlement contracts, anonymous/global rate windows and
concurrency leases. Live dispatch remains disabled; public ALA and Playbook readiness
responses are unconditional unavailable responses.
The in-memory store is a deterministic test fake, not a production budget store.

Run `npm run check:ai-controls` and `npm run check:ai-adapter` for offline tests.
See [the control/routing contract](docs/contracts/U00.07_AI_Budget_Routing_Contract.md)
and [U00.07 validation](U00.07_VALIDATION.md) for remaining activation gates.

## Shared AI feedback (U00.08 — in review)

License Optimizer retains static “AI not enabled”;
Application Rationalization and Playbook have readiness-only actions above. The Assistant uses the U10.03 workspace below. A reusable read-only
notice supports loading, validated paid/fallback provenance, safe errors and
owner-supplied stale status for future modules. No live inference is enabled.
Run `npm run check:ai-ui` for offline presentation checks. See the
[UI state contract](docs/contracts/U00.08_AI_UI_State_Contract.md) and
[U00.08 validation](U00.08_VALIDATION.md).

## Assistant chat presentation (U10.03)

`/ai-assistant` provides an accessible question composer, character feedback,
conversation presentation and Reset chat using the existing Coastal Navy shell.
**Public Ask is unavailable**: protected per-tab delivery is not connected and live
AI remains disabled. Preparing or resetting a question sends no request and does
not change transaction data. No successful answers or mock transcripts are installed
in the public route.

An additive server-only presenter can project current U10.02 owner-issued results
into a strictly bounded, redacted display view. It retains opaque conversations and
caller identity privately. This is an in-memory composition seam, not a browser
transport, public endpoint or activation grant. The browser controller accepts only
a current protected source, suppresses stale/pending results, and retains no chat
in browser storage. Original AI findings and visitor reviews have distinct labels.

Run `npm run check:assistant-chat` (included in `check:ci`). The isolated Chromium
harness uses installed Chrome via `AIVRA_CHROMIUM_PATH` and
`node scripts/check-assistant-chat-browser.mjs`; set `AIVRA_BASE_URL` to a running
local production server to include truthful public-disabled checks. Fixtures remain
in ignored `.temp/u10-03`, outside application routes and public assets.
See the [chat UI contract](docs/contracts/U10.03_Assistant_Chat_UI_Contract.md) and
[validation evidence](U10.03_VALIDATION.md). U10.04 and live activation remain deferred.

## Assistant mutation and failure acceptance (U10.04)

`npm run check:assistant-acceptance` exercises the existing protected offline
Assistant workflow against instruction attempts, source changes at three timings,
unsafe outputs, current-history preservation, guarded failures, conversation limits
and Reset. It reuses the U10.03 guarded fixtures and is included in `check:ci`.
A group-name substring may be passed after `--` for a focused development check;
the normal command and CI run every group.

The existing Chromium harness additionally verifies that failures preserve an
accepted transcript, prepared question and transaction state. Public Ask remains
unavailable; no live model quality or protected public delivery acceptance is
claimed. See the [acceptance contract](docs/contracts/U10.04_Assistant_Acceptance_Contract.md)
and [validation matrix](U10.04_VALIDATION.md). No Assistant runtime, router,
policy, session schema, dependency or deployment change is made by this unit.

## Integration Health metrics contract (U13.01)

`buildHealthMetrics` defines current synthetic application/side counts, validated
ALA action/visitor-override counts, existing CSE estimate totals, TSA source-status
counts and owner-issued Playbook activity/milestone counts. Missing, invalid,
outdated and incomplete values are explicit; no result means no financial number.
Recorded visitor overrides do not prove that all suggestions have been reviewed.

The read-only server composition uses existing module validators and source
identities. It adds no inference, financial formula, persistence or public result
import. CSE recalculation verifies an already supplied result; it does not generate
an estimate before a visitor calculates one. Exact snapshots are current only while
the authoritative reader still matches. No dashboard UI is wired in this unit:
U13.02 owns tiles/deep links and U13.03 owns live-update UI acceptance.

Run `npm run check:health-metrics` (also in CI). See the
[metrics contract](docs/contracts/U13.01_Health_Metrics_Contract.md) and
[validation](U13.01_VALIDATION.md). Live AI and protected public result delivery
remain separately gated; the existing public TSA summary is unchanged.

## Integration Health tiles (U13.02)

`/integration-health` now presents responsive A1 Coastal Navy tiles and existing
module overview links. Public application/side counts come from the validated
shared session; the existing TSA summary appears once and keeps its original
source-status calculations. Protected ALA, financial and Playbook results remain
unavailable until approved delivery exists. No fake values or health score is shown.

The typed function-bearing presentation source rechecks U13.01 owner currentness
and actual session matching; it is not a serialized authorization grant or public
endpoint. Isolated tests display actual offline U13.01 snapshots. Missing values,
valid zero, incomplete evidence, signed CAD and recorded visitor proposals retain
separate meanings. Owner notifications hide revoked snapshots even when identity
is unchanged. No storage, polling, Refresh action or AI invocation is added.

Run `npm run check:health-dashboard` (also in CI). The existing Chromium/CDP pattern
is used by `node scripts/check-health-dashboard-browser.mjs` with installed Chrome
via `AIVRA_CHROMIUM_PATH`; add `AIVRA_BASE_URL` for the final local production page.
See [the UI contract](docs/contracts/U13.02_Health_Dashboard_UI_Contract.md) and
[validation](U13.02_VALIDATION.md). U13.03's broader update acceptance remains deferred.
