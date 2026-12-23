<p align="center">
  <img src="guanxiang-mark.svg" alt="Guanxiang logo" width="56" align="middle">
  <strong>观象 · Guanxiang</strong>
</p>

<h1 align="center">Tarot & Meihua Yishu Reading Platform</h1>

<p align="center">
  A web application for structured readings that bring Tarot and <strong>Meihua Yishu</strong> (梅花易数, often rendered as “Plum Blossom Numerology”) to the same question.
</p>

<p align="center">
  <a href="README.md"><strong>English</strong></a>
  &nbsp;·&nbsp;
  <a href="README.zh-CN.md"><strong>中文</strong></a>
</p>

<p align="center">
  <a href="https://tarot.shengfujikuaican.com/">访问 (已经正式上线的) “观象” 网站 / Visit the live “Guanxiang” website</a>
</p>

I designed and built Guanxiang myself, from its frontend and server architecture to its report-generation pipeline. The idea behind combining Tarot with Meihua Yishu is to look at one question through two different symbolic systems. Tarot offers a visual, card-based structure for exploring people, tensions, and possible developments. Meihua Yishu adds a time-sensitive reading based on the moment a question is asked. Used together, they can offer complementary perspectives while keeping the interpretation tied to the user's actual question.

The report process also draws on a database of prior cases. The system revisits recorded situations, interpretations, and later outcomes, then assesses whether a case-derived method fits the evidence in the current draw. Bringing reviewed prior cases into AI-generated Tarot readings is an unusual design choice among the services I have encountered. I built a multi-stage workflow with 22 prompt configurations to handle distinct jobs such as case review, method selection, drafting, checking, repair, and follow-up. Separating these responsibilities makes the process easier to inspect and maintain than asking one general prompt to produce everything at once. The prompt text itself is not published here.

New users can try the platform with a free trial allowance. I plan to add a fully English-language version of the website in the future.

This project demonstrates end-to-end product engineering: a framework-free, modular browser client; a Node.js API with SQLite persistence and background jobs; and a staged model pipeline with explicit output contracts and code-based validation.

## Engineering highlights

- **A complete asynchronous workflow** from form state and server-side price checks to saved draws, background generation, report history, and version-specific follow-ups.
- **Durable, bounded concurrency** using a SQLite job queue, two concurrent report workers, leases, restart recovery, and one automatic retry.
- **Structured AI orchestration** with 22 editable prompt settings for spread selection, two reading modes, targeted completion, review, repair, estimates, and follow-ups.
- **Application-level validation** for JSON shape, card identity and orientation, hexagram phases, answer scope, probability periods, and report-column boundaries.
- **A deliberately small frontend runtime** built with native HTML, CSS, JavaScript modules, semantic controls, and responsive layouts.

## Contents

- [Product flow](#product-flow)
- [Frontend](#frontend)
- [Backend architecture](#backend-architecture)
- [Formal report lifecycle](#formal-report-lifecycle)
- [Report structure and validation](#report-structure-and-validation)
- [Database and job lifecycle](#database-and-job-lifecycle)
- [Prompt catalog and output responsibilities](#prompt-catalog-and-output-responsibilities)
- [Why prompts are split into stages](#why-prompts-are-split-into-stages)
- [Case material](#case-material)
- [Technical choices](#technical-choices)
- [Tests](#tests)

## Product flow

```mermaid
flowchart TD
    A[Enter a question] --> B{Spread selection}
    B -->|Choose a fixed spread| C[Select a spread]
    B -->|Assisted selection| D[Add context and confirm a spread]
    C --> E[Validate request]
    D --> E
    E --> F[Draw cards, cast a hexagram, and save]
    F --> G[Create a background job]
    G --> H[Load case material]
    H --> I[Review cases and assess methods]
    I --> J[Combine applicable methods]
    J --> K[Generate the report]
    K --> L[Complete, review, and validate]
    L --> M[Save result and version]
    M --> N[View report or ask a follow-up]
```

The card draw and hexagram are saved before model generation. A retry uses the same saved draw, so it cannot silently change the reading input. When several people submit at once, each question and draw is saved first, then its report job enters a persistent SQLite queue.

## Frontend

The frontend uses native HTML, CSS, and JavaScript organized as ES modules. It does not rely on a large framework runtime. Forms, dialogs, spread lists, report views, loading states, and administrator pages use browser features and focused modules.

### Pages and interactions

- **Reading workspace** collects the question, reading mode, casting method, card source, and spread choice.
- **Spread picker** builds options from the server catalog. Users can filter by card count and review each spread’s purpose and positions.
- **Submission review** summarizes the question, mode, casting settings, spread, and price. The server independently checks the current price and balance before charging.
- **Waiting view** reflects the background job state. A pending job continues after the browser closes, and the page can look it up again when reopened.
- **Report view** renders the main judgment, explanations, card and hexagram evidence, probability estimates, and practical next steps. Text is HTML-escaped before insertion into the DOM.
- **History view** lists the signed-in user’s readings and keeps report versions and follow-up histories distinct.
- **Admin interface** exposes protected tools for prompt settings, case material, pricing, and account operations.

### Browser state and server data

`site.mjs` is the main interaction entry point for the reading workspace and user-facing pages. It maintains the current catalog, selected spread, question settings, request status, report, and follow-up draft, then updates the relevant view when state changes. More focused interactions are handled by account-session, spread-plan, report-estimate, and record-selection modules.

After the page loads, the browser requests `/api/catalog` to get available spreads and the current points catalog. The server supplies the authoritative options and prices. User-entered settings remain draft state until accepted by the API. Public weather summaries come from a read-only cache endpoint.

### Page state and request lifecycle

The page keeps three kinds of state. Catalog state comes from the server and contains available spreads, card counts, and prices. Draft state comes from the active form and contains the question, selection mode, casting method, and manually entered cards. Job state comes from a saved reading and includes `pending`, `completed`, or `failed`, plus generation attempt information. A catalog update can change the available choices and displayed estimate, but it never replaces the server’s final checks.

For a submission, the browser creates a stable reading ID and sends the question and configuration as JSON. Repeating the same ID with the same configuration returns the existing record, which protects against duplicate draws or charges after a network retry. Reusing the ID with different settings produces a conflict. Once the record exists, the browser checks progress by reading ID instead of keeping the entire operation in one HTTP request.

The interface maps API results to visible states. `pending` keeps the waiting view active, `completed` loads the saved report, and `failed` displays the failure or recovery state. The resume endpoint returns a task automatically only when exactly one task is eligible, avoiding an arbitrary choice when several readings finish while the browser is away.

The waiting view uses timed HTTP reads rather than WebSockets. It checks the active reading about every three seconds while the page is visible, slows down when the tab is in the background, and delays retries after network errors. Polling only updates the displayed state and never submits another draw. On a later visit, the page checks the resume endpoint and then loads the selected record by ID.

### Interaction states and page transitions

The form keeps the user’s draft settings separate from the catalog confirmed by the server. When the selected card count changes, the browser filters the current catalog again. If the current spread no longer matches, it selects a valid visible option. Switching modes updates the visible casting controls, Tarot-only card entry, and price summary.

Actions that need a clear confirmation use native `<dialog>` elements, including price details, submission review, and deletion confirmation. While a report is being generated, the page handles the job state separately from the report content, so a long model request is not tied to one page load. Account, report, and spread-planning interactions are split into focused modules, keeping the main script from owning every page transition.

Before user input is added to the DOM, it is HTML-escaped. Buttons and fields use semantic elements, associated labels, and status messages so the main flow can be used with a keyboard. CSS media queries adapt narrow-screen layouts, including spreads, navigation, dialogs, and report sections.

### Browser and API requests

The browser sends structured data through a JSON API. It displays the server’s error codes and user-facing messages, and does not decide charges or task completion from client-side calculations. The server returns states such as `pending`, `completed`, and `failed`. The browser uses these to poll for progress, resume a record, or show the completed report. Follow-up questions use the context of their specific report version.

```text
Site HTML
  └── site.mjs
      ├── calls APIs and preserves form state
      ├── builds card-count filters and spread cards
      ├── opens the submission review and sends the request
      ├── reads job status and saved records
      └── renders reports, estimates, follow-ups, and helper dialogs

Focused modules
  ├── account-session.mjs   sign-in state and account changes
  ├── spread-plan.mjs       multi-turn context and spread confirmation
  ├── report-estimate.mjs   probability display and editing
  ├── record-selection.mjs  history filters and bulk selection
  └── admin.mjs             administrator interactions
```

This is not a framework component tree. Modules coordinate through DOM events and shared page state. The main page script maps API results to view states, while smaller modules handle self-contained interactions.

Styles are split by responsibility across files such as `site.css`, `reading.css`, `spread-plan.css`, `estimate.css`, `admin.css`, and `redesign.css`. Design tokens live in CSS custom properties. The palette combines paper, ink, and vermilion; typography uses local system font stacks rather than a remote font service. Serif styles establish hierarchy for report titles and conclusions, while system sans-serif styles keep body text readable. Numeric metadata uses aligned numeric or monospace styling.

Layouts preserve content hierarchy at each width. Desktop uses a wide reading canvas and paired evidence columns; narrow screens turn them into a single column. Navigation, spread cards, dialogs, and long reports each have their own responsive adjustments instead of simply shrinking the whole page. Media queries cover phone, tablet, and landscape cases, and the styles respect `prefers-reduced-motion`.

Dialogs that require confirmation use native `<dialog>`, including pricing details, submission review, and deletion confirmation. User-entered text is escaped before rendering. Controls use semantic elements, associated labels, and status announcements so the main flow remains usable with a keyboard and assistive technology.

## Backend architecture

Node.js serves the site and API. SQLite persists business state. The browser uses same-origin JSON requests, and the server holds model credentials, account credentials, case material, and reports.

```mermaid
flowchart LR
    Browser[Browser UI\nHTML · CSS · ES modules] -->|same-origin JSON| API[Node.js HTTP API]
    API --> DB[(SQLite)]
    API --> Queue[Persistent reading queue]
    Queue --> Worker[Background runner\n2 concurrent jobs]
    Worker --> Cases[Case review and calibration]
    Worker --> Model[Staged model requests]
    Worker --> DB
    API --> Browser
```

### Build and startup

Browser assets and Node modules are separate source areas. `source/worker/build.mjs` copies server worker modules into `source/dist/server/`, collects HTML, CSS, browser scripts, and images into a static asset map, then writes the server asset module. The HTTP host can serve the site and API from one origin while keeping browser and server code separate. Business logic belongs in `source/worker/`; page resources belong in `source/dist/`; build output is copied into the service runtime directory.

At startup, the HTTP host connects to SQLite, prepares the API environment, and starts the background job runner. The runner recovers interrupted jobs before polling the queue. API authorization is checked on the server, so hiding an administrator link in the page is not treated as access control.

The server entry layer checks request size, same-origin rules, signed-in identity, and administrator permissions. Business routes return JSON errors with stable codes and user-facing messages, allowing the client to distinguish sign-in, conflict, insufficient points, and temporary service failures. Authorization and resource ownership are checked on the server. A user ID supplied by the browser is never treated as authorization.

### Concurrent submissions and the queue

Formal report generation uses the persistent SQLite `reading_jobs` queue. After validating identity, question, spread, price, and input sources, the submission endpoint saves the reading and its card/hexagram snapshot, inserts a `queued` job, and wakes the background runner. The HTTP request does not need to wait for model generation. The browser receives a reading ID and pending state, then enters its waiting view.

Jobs are claimed in `created_at` order. By default, the runner processes at most **two report jobs concurrently**. It wakes immediately when capacity becomes available and checks again every second otherwise. Additional submissions remain in SQLite until a slot opens. This limit applies to formal report jobs in the site runner, not to a provider-wide model rate limit.

When claimed, a job changes from `queued` to `running` and receives a unique lease token and expiration time. The runner renews the lease while work continues. Saving a result checks the job state, lease token, reading state, and points reservation, so a late response from an outdated worker cannot overwrite a newer result. Points remain reserved while queued or running, settle after completion, and are released after terminal failure.

Each job can run at most twice. A first failure puts it back in the queue for one automatic retry. Startup recovery handles leftover running jobs and fills the narrow gap where a reading was saved but its queue row was not. After the second failed attempt, the job becomes failed and its points reservation is released. The current queue is consumed by one site service process. A multi-instance deployment would need cross-process coordination so each instance does not independently start two jobs.

### Server modules

| Module | Responsibility |
|---|---|
| `server.mjs` | Node HTTP host, static assets, identity entry points, and service wiring |
| `source/worker/index.js` | API routes, validation, reading creation, report access, and administration |
| `source/worker/ai.mjs` | Model requests, report stages, repair, and follow-up generation |
| `source/worker/selector.mjs` | Spread selection from the question and available catalog |
| `source/worker/prompt-settings.mjs` | Load, merge, and save administrator prompt settings and revisions |
| `source/worker/reading-jobs.mjs` | Background scheduling, leases, recovery, and limited retries |
| `source/worker/case-calibration.mjs` | Case review, method applicability, and method combination |
| `source/worker/case-wire.mjs` | Convert case material into controlled model input structures |
| `source/worker/draw.mjs` and `engine.mjs` | Card draws, hexagram calculation, spread definitions, and saved results |
| `source/worker/billing.mjs` | Price checks, points reservations, settlement, and release |
| `source/worker/followups.mjs` | User follow-ups and their history |
| `source/dist/report-columns.mjs` | Report field checks and Tarot/Meihua column boundaries |
| `source/worker/weather-cache.mjs` | Public weather summary cache and reads |

### API responsibilities

| API | Purpose |
|---|---|
| `GET /api/catalog` | Read available spreads, card counts, prices, and points information |
| `POST /api/readings` | Create a reading and enqueue formal report generation |
| `GET /api/readings` | Paginate the current user’s history |
| `GET /api/readings/resume` | Find an unambiguous task eligible for resuming in the browser |
| `GET /api/readings/:id` | Read a report and its job state |
| `POST /api/readings/:id/followups` | Ask a follow-up against a specific report version |
| `POST /api/spread-previews` | Preview an assisted spread selection and its price |
| `POST /api/spread-plans` | Save a multi-turn spread conversation and confirm its result |
| `GET /api/weather/summary` | Read the public, cached weather summary |
| `/api/admin/*` | Protected configuration, case, customer, and service operations |

Routes are grouped by resource rather than by page. `readings` owns reading records and lifecycle state. `spread-previews` handles assisted selection previews, while `spread-plans` stores multi-turn spread conversations. `points` exposes balances and history. Follow-up, rerun, expansion, and hide operations are child routes of a reading, keeping authorization tied to that record.

The server parses JSON, bounds request size, checks origin and permissions, and returns stable error codes with user-facing messages. Browser-provided prices are not trusted. The server reads the current spread catalog, checks the agreed price and balance, verifies the account, and validates the submitted configuration.

Creation is scoped by account and reading ID. A request fingerprint includes the question, card source, reading mode, spread selection, and casting settings. Replaying the same ID returns the existing record only when the fingerprint matches. Points reservations live in a separate row with a request token, preventing concurrent duplicate submissions from reserving or charging twice. The browser displays the estimate, while the active server catalog remains the source of truth for billing.

## Formal report lifecycle

### 1. Validate and save the draw

The server validates the question, reading mode, spread, casting settings, account, and price. Application code draws the cards and casts the hexagram. It saves the results with the reading before model generation begins, preserving the source data for later verification.

### 2. Hand work to the background runner

The server writes a `queued` job to SQLite and wakes the runner. The runner claims jobs by creation time, changes one to `running` within the two-job concurrency limit, and assigns a lease token. Other requests remain queued until a slot is free. The lease prevents an outdated worker from replacing the current task result.

### 3. Review cases and methods

Before report generation, the system reads the current case material and real-world outcomes. Each case is reviewed on its own. Methods are assessed for their relevance to this question and combined when they add concrete value. Case outcomes are evidence for method assessment, not conclusions copied onto a new user’s question.

Case reviews run in parallel across material items, with up to eight case workers. Each item retains source references, original material segments, and separate descriptions of its methods. The applicability stage checks each candidate against the current question, draw, and actual hexagram when present, then a global stage combines the results. `case-wire.mjs` packs large structured context for model requests. If the context exceeds its input budget, the system fails explicitly instead of silently dropping cases or keeping only a partial source.

### 4. Generate and complete the report

The model creates a structured first draft. Code checks its fields and factual consistency, then decides whether to repair the result, fill specific missing sections, add missing Meihua detail, or use a concise fallback. Probability is requested separately only when the first draft does not include it.

### 5. Save versions and follow-ups

The database stores the report, model identifier, prompt revision, and editorial results. Follow-ups belong to a specific report version. Administrator reruns create separate results and do not overwrite the original report.

### Request stages and data flow

1. **Build authoritative input.** The server loads the saved spread, card draw, and hexagram snapshot. The model does not draw cards or calculate random results. It can only refer to the saved cards, orientations, hexagram, moving line, and phase data.
2. **Prepare case material.** Case processing keeps the original facts, prior interpretation, method, and later outcome distinct. Case reviews and applicability assessments become structured case methods for the reading stage.
3. **Generate the first draft.** `readingMode` selects `joint.initial` or `tarot.initial`. The model returns a JSON report containing fields such as `verdict`, `answerType`, `answer`, `summary`, and card evidence. The server accepts it, repairs it, recovers its main judgment, or switches to a concise fallback according to validation results.
4. **Fill specific gaps.** Code identifies missing or short sections and sends the field list plus the verified report to `*.depth`. Practical closing sections use `*.closing`. Missing Meihua analysis in a joint report uses `joint.meihuaDetail`, keeping the two evidence systems separate.
5. **Edit and merge.** `*.quality` receives a map of editable text fields and returns precise edits. The server checks that each source fragment appears exactly once in its target field, merges accepted edits, and validates the report again. Later stages update only allowed fields. Locked judgments and estimates are retained from the verified report.
6. **Estimate and persist.** If the first draft has no probability object, the server calls `*.estimate` separately. Failure to produce an estimate does not discard the report. The final record stores the model name, response ID, and prompt revision for history and administrator review.

A report may involve several model requests, but it does not call all 22 prompts every time. Drafting, repair, section completion, probability estimation, and follow-up each have their own trigger and output contract.

## Report structure and validation

The model returns structured JSON rather than a single untyped text block. Reports contain a direct answer, summary, direction, Tarot evidence, Meihua interpretation and phase evidence where applicable, synthesis, action, checks to watch for, and optional probabilities. Required fields depend on the reading mode.

The server checks model output in several ways:

1. **JSON parsing** confirms the response is an object and records model and response identifiers.
2. **Field validation** checks `verdict`, `answerType`, the conclusion, card-position explanations, and mode-specific required fields.
3. **Source-data checks** confirm card IDs and orientations match the saved draw. For joint readings, the hexagram name, moving line, and phase IDs must match the saved casting.
4. **Question checks** look for unanswered questions, contradictory yes/no claims, changed time windows or scope, and reports that offer advice without answering the question.
5. **Probability checks** validate the event, requested periods, percentage format, and cumulative ordering.
6. **Column isolation** prevents Meihua material from entering a pure Tarot report and keeps the evidence columns tied to their respective sources in joint reports.
7. **Edit-patch checks** require a requested replacement to match exactly once in its specified field. The edited report is validated again.

Validation errors become internal issue categories and repair hints for the relevant stage. A repair response does not count as valid until the same checks pass again.

### Main report fields

| Field group | Content and purpose |
|---|---|
| Judgment | `verdict` identifies `joint` or `tarot`; `answerType` identifies an open or yes/no question; `answer` contains the direct response; `selectedOption` identifies a choice when applicable. |
| Summary and direction | `summary` gives the opening and reasoning arc; `direction` describes the overall direction; `directionCategory` classifies it. Later editorial stages preserve the opening judgment. |
| Tarot evidence | `tarotEvidence` stores each card’s index, name, position, orientation, and explanation. The server checks each card and position against the draw and spread. |
| Meihua evidence | `hexagramInterpretation` and `hexagramAnalysis` provide reader-facing detail. `hexagramEvidence` stores overall evidence and phase notes, whose IDs are checked against the actual casting. |
| Practical ending | `synthesis` explains the implications, `action` gives a next step, and `check` describes observable changes or conditions. These fields serve different purposes. |
| Probability | `probabilityEstimate` stores an event, time points, percentages, and basis. Its event and periods must match the question, values use the supported increments, and cumulative estimates cannot decrease at later dates. |
| Metadata | The record stores model, provider response ID, prompt version, generation state, and editorial versions for traceability and independent reruns. |

Field names form a stable contract between server and browser. The model can revise prose, but it cannot add a card, replace the moving line, change the question’s time window, or turn a pure Tarot section into Meihua analysis.

### Model integration and edit controls

`ai.mjs` encodes each stage’s input as JSON and requests a JSON-object response. The server parses the result and retains the model name and provider response ID. Drafting, repair, completion, estimates, and follow-ups use stage-specific labels, timeouts, and token budgets, making it possible to diagnose a failed step instead of placing every task in one oversized request.

Administrator prompt edits are stored in SQLite with a revision number. A save must include the revision and base version that the editor loaded. If another administrator has changed prompts in the meantime, the server returns a conflict so the editor can refresh before saving. Fixed scope rules are appended outside the editable text, so prompt edits do not remove JSON validation, source boundaries, or column isolation.

## Database and job lifecycle

SQLite separates the main reading from supporting lifecycle records:

| Data | Stored information | Why it is separate |
|---|---|---|
| Reading record | Original question, spread, mode, card/hexagram snapshot, state, report, and model version | The primary object shown to the user |
| Generation job | Queue state, attempt count, lease, and error details | Makes unfinished work recoverable after a restart |
| Points reservation | Request fingerprint, reserved points, token, and expiration | Prevents duplicate concurrent charges and allows failed reservations to be released |
| Report revisions | Edits, Meihua supplements, or report expansions | Keeps edits from overwriting the original completed report |
| Follow-up records | Question, answer, sequence number, and lease | Supports history, retries, and ordered follow-ups |
| Administrator reruns | Rerun ID, separate report, and its follow-ups | Prevents a rerun from replacing the original or mixing histories |
| Spread settings | Price and availability | Keeps browser catalog and server billing on one configuration source |
| Prompt settings | Administrator overrides and revision number | Lets each request record which prompt version was active |

Core tables map to distinct lifecycles. `readings` stores the question, draw snapshot, and report. `reading_jobs` stores queue state, attempts, and leases. `reading_reservations` stores points reservations. `reading_followups` stores user turns. `reading_revisions`, `reading_meihua_details`, and `reading_report_expansions` hold different editorial outputs. `admin_reading_runs` and its follow-up table keep reruns independent. `prompt_settings` stores prompt revisions, and `spread_settings` stores catalog pricing and availability. SQL migrations evolve the schema through additive changes to tables and fields while preserving existing records.

At most two jobs run concurrently by default. Others wait in creation order. A worker claims a job with a lease token, renews it while working, and uses the current token and pending state in its completion update. A response from an expired lease cannot overwrite a newer result.

There is a brief interval between saving a reading and inserting its job. Startup recovery finds pending, visible readings without a job and creates the missing queue entry. Running jobs left by a process restart are treated as interrupted and retried within the two-attempt limit.

## Prompt catalog and output responsibilities

The project has 22 editable prompt settings. The catalog below describes when each one runs, its input focus, and the output consumed by the application. It does not include prompt text. Some prompts run only after a validation failure or when a specific section is missing.

### How both case libraries enter the prompt pipeline

Formal readings in both Tarot-only and Tarot + Meihua modes use the case-processing pipeline. On each run, the server reloads the **past-case library** and the **real-world-outcome library**, reviews the source material case by case, and reassesses every recorded method for the current question. The assessment identifies what the current draw can support, which specific conditions are missing, and which interpretations conflict with current evidence. A separate combination stage compares the assessments and selects methods that have current evidence and add useful perspective.

Both modes review both libraries, but their evidence boundaries differ. A Tarot-only request has no hexagram in its current evidence, and its own reading method must refer to the actual Tarot draw. Meihua evidence cannot support or replace a Tarot-only conclusion. A joint reading can use applicable methods from both sides when both Tarot and an actual hexagram are present. Only methods with concrete relevance that pass applicability checks enter the final combination. If a source has no usable method, the pipeline marks the combination as limited instead of inventing material to meet a quota.

#### Four internal prompts for case review and method selection

I use four internal prompt rules across three stages. During review, `outcomeRule` supplements `calibrationRule` when a case includes a reported outcome. The four rules are maintained separately from the 22 editable prompts below.

| Internal prompt | When it runs and what it reads | What it produces and how the server checks it |
|---|---|---|
| `calibrationRule` | **Case review.** Reads one case at a time, with references to the original passages. | Returns a list of methods. Each entry links an interpretation to its source, explains how it might apply elsewhere, and identifies its limits. The server checks that the review covers the required passages and that the references exist. |
| `outcomeRule` | **Outcome review.** Adds the original draw, any recorded hexagram, the earlier reading, and the reported outcome to the review. | Returns a `resultReview` that separates confirmed events from earlier predictions. It traces the Tarot and Meihua interpretations where available, identifies what needs correcting, and records what remains uncertain. The server checks coverage of the recorded draw, hexagram, and outcome. |
| `applicationRule` | **Applicability assessment.** Compares every method from each case with the current question, time frame, cards, and any current hexagram. | Returns one assessment per `methodId`, marked `eligible`, `conditional`, or `not_applicable`. Each assessment explains the evidence, any missing conditions, and how the method affects the reading. The server checks for missing or duplicate IDs and invalid evidence references. |
| `selectionRule` | **Method selection.** Compares the assessments across both libraries with the model’s own reading of the current draw. | Returns the selected methods, their roles, the reasons for prioritizing them, and a check for possible misinterpretations. The server rejects inapplicable methods and prevents conditional methods from counting as direct support. If either library has no usable method, the result is marked `limited` and explains why. |

**Every method must be assessed.** For example, if a case yields five methods and the model evaluates only four, the server retries the full set for that case. If validation still fails after the allowed retries, report generation stops. A complete assessment may still rule out some or all of those five methods.

The server passes the structured `caseMethods` result to `joint.initial` or `tarot.initial` and reuses it as needed for report completion, review, and follow-up questions. The report does not reproduce the original case text or copy earlier conclusions.

### Spread selection

| Name | Trigger | Input and output |
|---|---|---|
| `selector` | Runs for assisted spread selection or when a spread conversation needs a new selection. | Receives the question, conversation context, available spreads, and their position definitions. Returns a normalized question focus, up to 10 clarification questions, a spread ID, selection rationale, and suggested question-to-position mapping. The server resolves the returned ID against its own catalog and rejects invented spreads. No cards are drawn and no reading is produced before confirmation. |

### Joint Tarot and Meihua readings

| Name | Trigger | Input and output |
|---|---|---|
| `joint.initial` | First report request for a joint reading. | Receives the question and time window, context, spread and positions, actual cards and orientations, authoritative hexagram data, and reviewed case methods. Returns the complete joint report object, including answer type and direct answer, summary, direction, per-card `tarotEvidence`, Meihua interpretation and phase evidence, synthesis, action, checks, and optional probability. The server verifies card, line, and field consistency against saved source data. |
| `joint.resolveBase` | The first draft has usable material but its main joint judgment cannot be reliably recovered. Runs with `joint.resolveOutcome`. | Receives the retained question, time window, cards, hexagram, and existing analysis. Supplies a compact basis for recovering the main answer instead of rewriting the report. The next stage returns a small set of fields that the server uses to lock the answer and merge usable fields from the original draft. |
| `joint.resolveOutcome` | The joint recovery path needs to extract the main judgment again. | Reads the rejected draft and authoritative cards and hexagram. Returns only `resolution`, `outcomeSentence`, `leadCardIndex`, and `decisivePhaseId`. The server checks that the key card exists and the phase ID is valid, locks the recovered judgment, and then tries to retain other valid fields from the first draft. |
| `joint.meihuaDetail` | A joint report is missing sufficient Meihua interpretation or phase evidence. | Receives the verified answer, time window, authoritative hexagram structure, current report, and relevant case methods. Returns `hexagramInterpretation`, `hexagramAnalysis`, `hexagramEvidence.detail`, and notes for the four phases. It only fills Meihua sections and cannot change the locked answer or estimate. The server checks the named hexagrams, moving line, phase IDs, and consistency with the answer. |
| `joint.depth` | The summary, direction, card explanations, or another report section is missing, too short, or too general. | Receives the original question, spread, actual cards, hexagram, case methods, verified report, and a list of requested fields. Returns only named fields such as `overview`, `direction`, or `tarotEvidence`. An overview expands the reasoning while preserving the locked opening; card explanations remain tied to their positions. The server merges only requested fields and validates the result again. |
| `joint.closing` | The synthesis, action, or observation sections are missing, repetitive, vague, or detached from real-world conditions. | Receives the question, verified answer, practical observations, optional choice plan, and requested fields. Returns only requested fields among `synthesis`, `action`, and `check`. These explain the implications, offer an actionable next step, and identify observable changes respectively. It does not re-decide the outcome or rewrite card and hexagram evidence. |
| `joint.quality` | Final consistency and wording review after report completion. | Receives the question, spread and casting, case methods, locked summary opening, verified answer and estimate, and editable text fields. Returns an empty `edits` array or field-level `{field, find, replace}` patches. It checks unsupported assumptions, confusing progress with success, conflicting advice, and contradictions between sections. The server accepts a patch only when its source text appears exactly once in the target field, then validates the edited report. |
| `joint.concise` | The first draft times out or cannot be repaired into a valid full report. | Receives the question, spread, and authoritative cards and hexagram. Returns a shorter structured report with the direct result, answer type, key card and role, decisive hexagram phase and reason, direction, action, checks, and applicable Meihua sections. It reduces length, not source-data checks, and must pass the same factual validation. |
| `joint.estimate` | Called separately only when the completed first draft has no probability object. Skipped when an estimate is already present. | Receives the event and requested periods, verified answer, evidence, and mode. Returns `probabilityEstimate` with `event`, ordered `points`, `basis`, and cumulative or independent-period meaning. The event distinguishes a result by a date from a result occurring on that date. The server checks requested periods, the 5–95 range, increments of five, cumulative order, and conflicts with the actual hexagram. Failure marks the estimate unavailable without discarding the report. |
| `joint.followup` | A user submits a follow-up on a joint report version and passes its follow-up allowance check. | Receives the current question, original question, actual cards and hexagram, that report version, follow-up history, and relevant case methods. Returns `answerType`, optional `choice`, a direct conclusion, and the full `answer`; estimate requests can also return `probabilityEstimate`. The server checks scope, time window, choice, and consistency with the report and casting. When the user asks only for a practical judgment, the answer avoids unrelated reading-process detail. |
| `joint.initialRepair` | A parseable first draft fails field, source-data, question, or content checks and can be repaired as a full report. | Receives the rejected draft, specific validation hints, and an optional locked outcome. Returns a complete joint report, correcting missing sections, card IDs, time windows, moving-line or phase evidence, and conflicts between answer and prose. If an outcome is locked, the repair must keep the answer and key card and preserve the summary opening. The server validates the whole result again. |
| `joint.followupRepair` | A joint follow-up fails answer-type, directness, time-window, choice, or source-consistency checks. | Receives the current question, rejected answer, original verified report, actual casting, and repair hints. Returns a complete corrected follow-up, retaining valid conclusions while fixing the answer, choice, explanation scope, or estimate. Symbolic detail follows what the user asked for, and the server validates the response again. |

### Tarot-only readings

| Name | Trigger | Input and output |
|---|---|---|
| `tarot.initial` | First report request in Tarot-only mode. | Receives the question and time window, spread positions, actual card IDs and orientations, context, and reviewed case methods. Returns a complete Tarot report with answer type, direct answer, summary, direction, per-card `tarotEvidence`, synthesis, action, checks, and any applicable estimate. It does not use Meihua analysis as a source, and the server verifies each card and position against the saved draw. |
| `tarot.depth` | The first draft lacks needed position explanations, card relationships, direction, or real-world detail. | Receives the locked answer, question, actual cards, and requested fields. Returns only the named sections, explaining position roles, upright/reversed meaning, relationships between cards, and how these support the current answer. It cannot add hexagram interpretation. The merge preserves the answer and estimate. |
| `tarot.closing` | Practical ending sections need completion or revision. | Receives the verified outcome, practical observations, optional choice plan, and requested fields. Returns requested `synthesis`, `action`, or `check` sections, explaining implications, a next step, or observable signals. It cannot redraw cards or change the conclusion. |
| `tarot.quality` | Final editorial check for a Tarot-only report. | Receives editable text, the question, actual cards, locked opening, and verified forecast. Returns no edits or field-level find/replace patches. It checks card and position references, evidence for practical claims, relevance of advice, repeated conclusions, and accidental Meihua terms. The server requires unique matches and revalidates accepted edits. |
| `tarot.concise` | The first draft times out or a long report cannot be repaired. | Receives the Tarot question, spread, and actual cards. Returns a compact report preserving the direct answer, key card ID and reason, direction, observations, and action. The shorter format still passes the same card and question checks. |
| `tarot.estimate` | Called separately when the Tarot first draft does not include a probability object. Skipped if one is already present. | Receives the event and period, verified report, and Tarot position evidence. Returns `event`, time-and-percentage `points`, and a real-world `basis`. Its basis comes only from this Tarot reading. The server checks the period and supported percentage increments; estimate failure does not discard the report. |
| `tarot.followup` | A user asks a follow-up on a Tarot report version. | Receives the current and original questions, report version, follow-up history, and actual cards. Returns answer type, an applicable choice, direct opening, and full answer; probability requests can return an estimate object. It stays within the current question and Tarot source and is checked against the saved cards and report. |
| `tarot.initialRepair` | The Tarot first draft fails field, card, or question validation. | Receives the question, rejected draft, and specific validation hints. Returns a full corrected Tarot report, addressing missing fields, answer type or time-window mismatch, invalid card IDs, orientations, or positions. It must answer the original question directly and pass server validation. |
| `tarot.followupRepair` | A Tarot follow-up fails answer-type, directness, format, or card-evidence checks. | Receives the user’s current question, original report, rejected follow-up, and validation hints. Returns a complete corrected follow-up while retaining valid judgments and fixing the opening or scope. Unless the user asked for card interpretation, it gives the practical judgment without reading-process detail. The server checks it again. |

### How prompt stages combine

The 22 settings are available tasks, not a fixed sequence of 22 calls. Runtime checks and user paths determine which ones run.

- Fixed spread selection skips `selector`; assisted selection uses it.
- Formal report generation starts with `joint.initial` or `tarot.initial`.
- A timeout or unrecoverable long draft can use `*.concise`.
- Joint judgment recovery can combine `joint.resolveBase` and `joint.resolveOutcome`.
- Missing fields go to `*.depth` or `*.closing`; independent groups can run in parallel.
- `*.quality` returns field edits rather than replacing the whole report.
- `*.estimate` runs separately only if the first draft has no estimate.
- `*.initialRepair` and `*.followupRepair` run after validation failures.
- `*.followup` runs only after a user submits a follow-up.
- `joint.meihuaDetail` fills missing Meihua sections in joint reports.

Stage results are not blindly concatenated. Code merges only permitted fields, retains locked conclusions and probabilities, and validates the combined report.

## Why prompts are split into stages

### One job per stage

Spread selection, interpretation, review, and repair need different inputs and outputs. A selector does not write an early reading, and a reviewer does not have to regenerate the full report.

### Separate reading-mode boundaries

Joint reports work with Tarot and Meihua evidence before combining them. Tarot-only reports use Tarot material alone. Separate prompts for each mode help keep those boundaries consistent through drafting, completion, and review.

### Targeted completion

After the main draft, code can request only a missing section. This preserves parts that already passed validation and makes failures easier to locate.

### Deterministic checks stay in code

Prompts generate and revise prose. Code checks JSON fields, allowed answer types, card IDs, job state, and business constraints. This keeps deterministic rules out of a single large generation request.

### Version tracking

The system records the active prompt revision and model identifier. Administrator reruns create separate versions, and follow-ups remain attached to their report version.

## Prompt input layers

Each model request combines three kinds of information:

1. **Task rules**: the prompt for the current stage and server-controlled rules.
2. **Reading context**: question, additional context, spread, card draw, hexagram, and any report or follow-up that must be continued.
3. **Stage results**: case reviews, applicability assessments, method combinations, or validation feedback from earlier steps.

Administrator-editable settings change only the prompt text allowed for that task. Scope, factual boundaries, output structure, and column separation remain controlled by the server, so wording can be adjusted without removing API and business checks.

### Additional rules for case review and combination

Each method from a case is assessed independently with its applicability, current evidence references, transferable parts, limits, and role in this question. The global combination stage compares supporting interpretations, competing explanations, required conditions, and checks against misreadings. It does not count repeated methods as votes or select a method merely because a case looks similar. Tarot-only mode has no current hexagram evidence, so Meihua cannot serve as a basis for its conclusion. If a source has no currently applicable method, the combination is marked `limited`.

The approximate 65% / 35% source preference means that, when applicability and evidence strength are comparable, methods reviewed from real-world outcomes receive priority for calibration, with past-case methods and the model’s reading of the current draw supplying the remaining perspective. It is a source-selection principle, not a method-count target, prose ratio, or probability formula.

## Case material

Yes. Formal report generation reads and assesses both the past-case library and the real-world-outcome library in either mode, Tarot-only or Tarot + Meihua. Both modes call the same case-review and method-selection pipeline. Tarot-only evaluates methods against the actual Tarot draw and does not put Meihua or hexagram interpretation into the report. A joint reading can assess Tarot and Meihua evidence separately, then combine applicable methods.

Case material is not used as a lookup table of answers to similar questions. Processing separates the original facts, prior interpretation, methods used, and later real-world feedback, then checks whether a method explains details in the current reading. Each historical method is assessed for applicability before selection. Reading the libraries does not mean copying an old case’s conclusion or including every method in the final report.

Applicability assessments identify the evidence, transferable parts, and limits of each method. Repeated opinions do not gain extra weight merely by being repeated. A prior case’s conclusion is not copied onto a new user’s question.

## Technical choices

| Choice | Reasoning |
|---|---|
| Native HTML, CSS, and JavaScript | The product centers on forms, filters, dialogs, and report views, so browser-native features keep runtime complexity low. |
| Same-origin frontend and API | One origin reduces cross-origin configuration and keeps identity cookies aligned with API authorization. |
| SQLite persistence | Readings, reports, jobs, points, and versions need durable storage; the current single-host scale fits a relational database. |
| Background job queue | Multi-stage model work takes time, so a queue manages concurrency, leases, recovery, and retries. |
| Server-side price verification | Browser prices can be stale or modified; the server recalculates using the current catalog and account balance. |
| Staged model requests | Separate selection, case analysis, drafting, completion, and review make each task easier to inspect and replace. |
| Independent report versions | Reruns and edits can produce different results, so separate versions prevent overwrites and mixed follow-up history. |

## Tests

The project uses Node.js’s built-in test runner for core service behavior. Coverage includes background queueing and recovery, report and follow-up permissions, case repair and input packing, probability periods, follow-up purchases, and weather-cache scheduling. In the current workspace, `node --test tests/*.test.mjs` completed with **62 passing tests and 0 failures**. These automated logic tests are not an end-to-end certification of a deployment, live model provider, or production browser session.
