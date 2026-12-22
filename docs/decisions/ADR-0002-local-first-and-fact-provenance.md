# ADR-0002: Local-first data and fact provenance

- Status: Proposed; owner review required
- Date: 2026-12-22

## Context

The application stores personal job-search data and information learned from meetings. Company details can change between vacancies, and new observations may contradict older ones. AI-assisted extraction can be incomplete or wrong.

## Proposed decision

1. Store the initial dataset in a local SQLite database on each installed device.
2. Treat a company profile as a canonical identity, not a single mutable blob of notes.
3. Store important changing information as sourced observations with timestamps and review state.
4. Keep raw meeting commentary separate from structured facts and answers.
5. Treat imported and AI-extracted values as proposals until accepted by the user.
6. Keep cross-device synchronization out of the initial release.

## Rationale

Provenance makes it possible to understand who/what supplied a value, when it was observed, and whether it was verified. Retaining raw commentary prevents extraction errors from destroying the original record.

Local-first behavior supports offline use and reduces the need to transmit personal data. However, local storage on multiple devices produces separate databases; it does not create shared state.

## Consequences

- The data model needs source references, observation times, and review state.
- The UI must show current accepted values and allow inspection of previous observations.
- AI processing must not write directly to persistence.
- Backups and exports are required for recoverability.
- If sync is added later, conflict resolution must be designed around observation history rather than last-write-wins assumptions.

## Alternatives considered

- Overwrite company columns whenever a new vacancy import provides values: rejected because it loses history and can replace general facts with vacancy-specific values.
- Store only raw meeting notes: rejected because the user needs searchable structured fields and a live unanswered-question checklist.
- Let AI directly update the database: rejected because extraction confidence and correctness are insufficient to justify autonomous writes.
- Add synchronization immediately: deferred because it introduces identity, conflict, security, and backend concerns before the single-device workflow is proven.

## Revisit when

- the user approves synchronization;
- real usage reveals that the proposed fact/observation model is too complex or too weak;
- backup/restore requirements are clarified;
- privacy or provider requirements change.
