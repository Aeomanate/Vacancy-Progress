# ADR-0002: Local-first data and fact provenance

- Status: Proposed; owner review required
- Date: 2026-12-22

## Context

The app stores personal job-search data and meeting knowledge. Company details change and observations may conflict. AI extraction can be incomplete or wrong.

## Proposed decision

1. Store initial data in a local SQLite database on each installed device.
2. Treat a company profile as canonical identity, not a mutable blob of notes.
3. Store important changing information as sourced observations with timestamps and review state.
4. Keep raw meeting commentary separate from structured facts and answers.
5. Treat imported and AI-extracted values as proposals until user acceptance.
6. Keep cross-device sync out of the initial release.

## Rationale

Provenance identifies who/what supplied a value, when it was observed, and whether it was verified. Retaining raw commentary prevents extraction errors from destroying the original record.

Local-first supports offline use and reduces data transmission. Separate device databases do not create shared state.

## Consequences

- Data model needs source references, observation times, and review state.
- UI shows current accepted values and prior observations.
- AI processing cannot write directly to persistence.
- Backups/exports are required.
- Future sync must resolve conflicts using observation history, not blind last-write-wins.

## Alternatives

- Overwrite company columns on every import: rejected because it loses history and can replace general facts with vacancy-specific details.
- Store only raw notes: rejected because structured search and live question checklists are required.
- Let AI write directly: rejected because extraction confidence is insufficient.
- Add sync immediately: deferred because identity, conflict, security, and backend complexity precede proving the single-device workflow.

## Revisit when

Sync is approved, real usage disproves the fact model, backup requirements change, or privacy/provider requirements change.
