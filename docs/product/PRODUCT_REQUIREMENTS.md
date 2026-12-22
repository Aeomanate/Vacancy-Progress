# Product requirements

## 1. Product vision

Vacancy-Progress is a personal job-search workspace. It stores companies, vacancies, applications, meetings, structured facts, and follow-up questions in a coherent local database.

The application must be useful during an active recruitment process, including live meetings, while also serving as a serious Qt/C++ learning project.

## 2. Users and primary scenarios

The initial product has one primary user and one local data owner. Multi-user collaboration and cloud synchronization are not part of the first release.

### Scenario A — Import a vacancy

1. The user pastes a vacancy reference.
2. The application identifies the source and attempts to retrieve available information.
3. It proposes the company, position, description, vacancy URL, company URL, and source metadata.
4. The user reviews and corrects the extracted data.
5. The user selects an existing company or confirms creation of a new company profile.
6. The vacancy is saved and linked to the company.
7. The user can create an application for that vacancy.

Import is best-effort. Unsupported, inaccessible, changed, or incomplete websites must lead to a useful manual-entry path, not fabricated values.

### Scenario B — Maintain a company profile

A company has one canonical profile in the local catalogue. The profile contains reusable information gathered from public sources and conversations, such as location, products, engineering organization, technology stack, work model, and hiring process.

When a new vacancy from the same company is imported, the user can:
- attach it to the existing company;
- review new company-level information;
- accept, reject, or defer proposed profile updates;
- retain vacancy-specific details on the vacancy;
- inspect where and when a fact was learned.

New information must not silently overwrite previously recorded facts.

### Scenario C — Track applications separately

The user can open an overall application list without navigating company profiles. Each application is linked to a vacancy, and each vacancy is linked to a company.

The list supports filtering and sorting by status, company, position, applied date, next action, and outcome. Application status and recruitment stage are explicit domain concepts, not free-form UI labels.

### Scenario D — Prepare for and conduct a meeting

Before a meeting, the user can see:
- company and vacancy context;
- participants and known roles;
- previous meetings and relevant facts;
- a question checklist grouped by topic;
- unanswered, partially answered, and stale questions.

During a meeting, the user can quickly mark questions, add short answers, and capture free-form commentary without navigating away from the checklist.

### Scenario E — Organize meeting commentary

The user supplies long, unstructured meeting commentary to an assistant or configured note processor. The processor proposes:
- company-level facts;
- vacancy-specific facts;
- people and roles;
- answers linked to existing questions;
- new questions;
- contradictions or changes to existing facts;
- special notes that do not fit the schema;
- uncertain statements requiring confirmation.

The user reviews the proposals before they are persisted. The original commentary remains available and is not replaced by the extracted summary.

### Scenario F — Review the job-search history

The user can inspect a company's full vacancy/application history, meeting timeline, changed facts, and outcomes. The user can also inspect all applications globally.

## 3. Functional requirements

### Company catalogue
- Create, view, edit, archive, and search company profiles.
- Prevent accidental duplicate companies; allow deliberate merge or alias handling later.
- Store company-level facts separately from vacancy-specific facts.
- Preserve the origin and observation time of important facts.
- Show all vacancies and applications associated with a company.

### Vacancy catalogue
- Store position title, description, source URL, company URL, source identity, retrieval timestamp, and extraction state.
- Associate each vacancy with exactly one canonical company record once identity is confirmed.
- Support manual creation and correction.
- Detect likely duplicates using source URL and source-specific identifiers, while allowing the user to resolve ambiguous matches.
- Preserve source snapshots or extracted raw data only where appropriate and permitted.

### Applications
- Keep applications as first-class records separate from vacancies.
- Support lifecycle states such as planned, applied, screening, interview, offer, rejected, withdrawn, and closed; the final state set is an explicit design assignment.
- Store applied date, current stage, next action/date, outcome, and user notes.
- Maintain status-change history rather than losing important transitions.
- Present a global application view with filters and sorting.

### Meetings and people
- Store meetings with date/time, company, optional vacancy/application context, participants, and raw commentary.
- Represent people independently from free-text notes when enough information is known.
- Preserve source attribution from a meeting to the facts and answers derived from it.
- Support corrections without destroying the original meeting record.

### Questions and answers
- Provide reusable question templates grouped by topic.
- Track question state separately from answer text: not asked, unanswered, partially answered, answered, not applicable, or needs follow-up.
- Support company-specific and vacancy-specific questions.
- Show unanswered and follow-up questions prominently in meeting mode.
- Keep answer history and meeting/source references.

### Note processing
- Define a provider-independent processing boundary.
- Return structured proposals, not direct database writes.
- Attach source excerpts, confidence/uncertainty, target scope, and proposed action to each extracted item.
- Require user review for new facts, conflicting facts, and sensitive changes.
- Preserve unclassified commentary as special notes.
- Allow manual copy/paste processing before any automatic API integration exists.

### Import
- Use source-specific adapters for websites or APIs.
- Prefer official APIs and public structured metadata where available.
- Make retrieval asynchronous and cancellable.
- Show partial extraction and field-level errors.
- Never bypass access controls or invent missing fields.
- Allow manual completion when automatic extraction is unavailable.

## 4. Non-functional requirements

- **Cross-platform:** Windows, Android, and iOS are intended targets. Each target must have an explicit build and test status; do not infer support from a successful desktop build.
- **Local-first:** core company, vacancy, application, meeting, and question workflows work without a network connection after required data is stored.
- **Data integrity:** relationships and multi-record updates are protected by database constraints and transactions.
- **Recoverability:** documented backup and restore procedures are required before the app is considered production-ready.
- **Responsiveness:** network, parsing, and potentially expensive note processing must not block the UI thread.
- **Maintainability:** UI, application orchestration, domain behavior, and persistence are independently testable.
- **Privacy:** external processing requires explicit user action and transparent disclosure.
- **Accessibility:** controls, contrast, keyboard navigation, scalable text, and touch targets must be considered on all target platforms.
- **Usability:** desktop and mobile may use different navigation/layout adaptations while sharing the same application and domain behavior.

## 5. Scope boundaries

### Initial release
- Local SQLite database.
- Company, vacancy, and application catalogues.
- Global application pipeline.
- Manual meeting capture and configurable question checklist.
- Windows desktop as the first development target.
- Android/iOS architecture kept in view, with platform builds introduced as explicit milestones.

### Later increments
- Automated vacancy-source adapters.
- AI-assisted meeting-note classification and proposal review.
- Fact history and provenance UI.
- Android and iOS release packaging and device validation.
- Backup/restore hardening and optional export formats.

### Explicitly out of scope until separately designed
- Automatic cross-device synchronization.
- Multi-user collaboration.
- A hosted backend.
- Autonomous AI writes to the database.
- Scraping behind authentication or anti-bot controls.
- Resume generation, interview coaching, and job-board discovery unless separately requested.

## 6. Product success criteria

The product is successful when the user can:
1. Create or import a vacancy and reliably attach it to the correct company.
2. Create multiple vacancies for one company without duplicating the company profile.
3. See every application in one dedicated global view.
4. preserve meeting commentary while organizing selected information into structured facts and answers.
5. identify unanswered questions before and during a meeting.
6. understand when, where, and from whom a company fact was learned.
7. use core workflows offline on a supported target.
8. back up and restore the local dataset without losing relationships or history.
