# Product requirements

## 1. Product vision

Vacancy-Progress is a personal job-search workspace. It stores companies, vacancies, applications, meetings, structured facts, and follow-up questions in a coherent local database. It must be useful during active recruitment, including live meetings, and serve as a serious Qt/C++ learning project.

## 2. Users and primary scenarios

The initial product has one primary user and one local data owner. Multi-user collaboration and cloud synchronization are not part of the first release.

### Import a vacancy
1. User pastes a vacancy reference.
2. App identifies the source and retrieves available information.
3. It proposes company, position, description, vacancy URL, company URL, and source metadata.
4. User reviews/corrects extracted data.
5. User selects an existing company or confirms creation.
6. Vacancy is saved and linked to company.
7. User can create an application.

Import is best-effort. Unsupported, inaccessible, changed, or incomplete sites must offer manual entry, not fabricated values.

### Maintain a company profile

A company has one canonical profile containing reusable information such as location, products, engineering organization, technology stack, work model, and hiring process.

When a new vacancy is imported, user can attach it to the existing company, review proposed company-level updates, accept/reject/defer them, retain vacancy-specific details separately, and inspect when/where a fact was learned. New information never silently overwrites existing facts.

### Track applications

Provide a global application list independent of company navigation. Each application links to a vacancy, and each vacancy links to a company. Support filtering/sorting by status, company, position, applied date, next action, and outcome. Status and recruitment stage are domain concepts, not free-form UI labels.

### Prepare for and conduct meetings

Before a meeting show company/vacancy context, participants and roles, previous meetings/relevant facts, topic-grouped questions, and unanswered/partial/stale questions. During the meeting, user can mark questions, add short answers, and capture commentary without leaving the checklist.

### Organize meeting commentary

A note processor proposes company facts, vacancy facts, people/roles, answers, new questions, contradictions, special notes, and uncertain statements. User reviews proposals before persistence. Original commentary remains available and is never replaced by extracted summaries.

### Review job-search history

Show a company's vacancy/application history, meeting timeline, changed facts, and outcomes; also provide a global application view.

## 3. Functional requirements

### Company catalogue
- Create, view, edit, archive, and search profiles.
- Prevent accidental duplicates; deliberate merge/alias handling may come later.
- Separate company facts from vacancy facts.
- Preserve origin and observation time.
- Show associated vacancies and applications.

### Vacancy catalogue
- Store title, description, source URL, company URL, source identity, retrieval time, and extraction state.
- Link each confirmed vacancy to exactly one canonical company.
- Support manual creation/correction.
- Detect likely duplicates using canonical URL/source ID; allow user resolution of ambiguity.
- Preserve source snapshots/raw extraction only where appropriate and permitted.

### Applications
- First-class records separate from vacancies.
- Candidate lifecycle: planned, applied, screening, interview, offer, rejected, withdrawn, closed. Final state set is a design assignment.
- Store applied date, current stage, next action/date, outcome, and notes.
- Preserve status-change history.
- Global filtered/sorted application view.

### Meetings and people
- Store date/time, company, optional vacancy/application context, participants, and raw commentary.
- Represent people independently when identity is known.
- Preserve attribution from meetings to derived facts/answers.
- Allow corrections without destroying original meeting records.

### Questions and answers
- Reusable topic-grouped templates.
- Explicit states: not asked, unanswered, partially answered, answered, not applicable, needs follow-up.
- Company- and vacancy-specific questions.
- Prominent unanswered/follow-up checklist in meeting mode.
- Answer history and source references.

### Note processing
- Provider-independent boundary.
- Structured proposals, never direct database writes.
- Source excerpts, confidence/uncertainty, target scope, proposed action.
- User review for new/conflicting/sensitive facts.
- Preserve unclassified commentary as special notes.
- Manual copy/paste processing before API integration.

### Import
- Source-specific website/API adapters.
- Prefer official APIs and public structured metadata.
- Asynchronous and cancellable retrieval.
- Partial extraction and field-level errors.
- Never bypass access controls or invent missing fields.
- Manual completion when automatic import fails.

## 4. Non-functional requirements

- Cross-platform: Windows, Android, iOS; each has explicit build and runtime status.
- Local-first: core workflows work offline after data is stored.
- Integrity: constraints and transactions protect relationships and multi-record updates.
- Recoverability: backup/restore required before production readiness.
- Responsiveness: network, parsing, and note processing never block UI.
- Maintainability: presentation, application, domain, persistence independently testable.
- Privacy: external processing requires explicit action and disclosure.
- Accessibility: contrast, keyboard, scalable text, touch targets on all platforms.
- Adaptability: desktop/mobile layouts may differ while sharing domain/application behavior.

## 5. Scope

Initial: SQLite, company/vacancy/application catalogues, global pipeline, manual meeting capture and question checklist, Windows first, Android/iOS planned as explicit milestones.

Later: vacancy adapters, AI note classification/proposal review, fact history UI, mobile packaging/device validation, backup/restore hardening and exports.

Out of scope until separately designed: automatic sync, collaboration, hosted backend, autonomous AI writes, authenticated/anti-bot scraping, resume generation, interview coaching, job discovery.

## 6. Success criteria

1. Create/import a vacancy and attach it to the correct company.
2. Add multiple vacancies without duplicating company profiles.
3. See every application in one global view.
4. Preserve commentary while organizing selected facts/answers.
5. Identify unanswered questions before/during meetings.
6. Trace company facts to when, where, and whom.
7. Use core workflows offline on supported targets.
8. Back up and restore without losing relationships/history.
