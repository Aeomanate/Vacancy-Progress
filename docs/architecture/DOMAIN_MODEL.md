# Conceptual domain model

This document describes concepts and relationships, not a finalized SQL schema. The first assignment must challenge and refine the model before migrations are written.

## 1. Core relationships

```text
Company 1 -------- * Vacancy 1 -------- * Application
   |                    |                       |
   |                    |                       |
   * Meeting *----------+-----------------------+
   |
   * Person (through meeting participation)
   |
   * CompanyFact (versioned observations)
   |
   * Question/Answer records

Meeting 1 -------- * MeetingNote
Meeting 1 -------- * FactProposal
QuestionTemplate 1 -------- * MeetingQuestion
```

Interpretation:
- A company has many vacancies.
- A vacancy belongs to one confirmed company.
- A vacancy can have zero or more application records; the product should decide whether multiple application attempts to the same vacancy are allowed and how duplicates are represented.
- A meeting belongs to a company and may optionally be associated with a vacancy/application.
- A meeting can involve multiple people.
- Facts and answers retain their source meeting or external source.
- Question templates are reusable; meeting/company-specific question instances track actual progress.

## 2. Candidate entities

### Company
Stable identity for an employer or hiring organization.

Candidate fields:
- identifier;
- canonical name;
- website and known domains;
- location/headquarters;
- short description;
- aliases;
- lifecycle state (active/archived);
- created/updated timestamps.

Do not store every observed statement as a mutable column on Company. Use facts/observations for information that can change or conflict.

### Vacancy
A specific role opening.

Candidate fields:
- identifier and company identifier;
- position title;
- description;
- canonical vacancy URL;
- source identifier and source-specific vacancy ID;
- company URL as observed on the source;
- location/work model;
- publication/closing dates when known;
- retrieval timestamp;
- raw/normalized extraction state.

A vacancy description is a source snapshot. Preserve its source and retrieval time; do not overwrite a historical snapshot without recording a change.

### Application
The user's attempt to enter a recruitment process for a vacancy.

Candidate fields:
- identifier and vacancy identifier;
- applied date;
- status and current stage;
- next action and due date;
- outcome;
- user notes;
- created/updated timestamps.

Status history should be modeled separately if auditability and timelines are required. Define allowed transitions as domain rules.

### Meeting
A dated interaction with a company, optionally linked to a vacancy/application.

Candidate fields:
- identifier;
- company identifier;
- optional vacancy/application identifiers;
- start time and duration;
- meeting type;
- raw commentary;
- summary;
- created/updated timestamps.

Raw commentary is retained independently from extracted facts.

### Person and MeetingParticipation
A person may participate in multiple meetings. MeetingParticipation associates a person with a meeting and records the role/context known at that meeting (recruiter, hiring manager, engineer, etc.).

Avoid forcing unknown identities into fake Person records. A meeting may initially store an unverified display name.

### Fact / FactObservation
A fact is a normalized piece of knowledge with a scope and history.

Candidate dimensions:
- subject/scope: company, vacancy, person, or application;
- attribute/key;
- value and value type;
- observed time;
- source type and source reference;
- source excerpt/evidence;
- confidence or verification state;
- recorded time;
- supersedes/conflicts-with relationship.

A fact observation is not automatically the current truth. The UI may show a current accepted value alongside previous observations and unresolved conflicts.

Examples:
- Company fact: "engineering team uses C++ and Qt".
- Vacancy fact: "role requires Qt 6 and QML".
- Time-scoped observation: "the team had 8 engineers at the time of the meeting".

The owner must decide whether Fact and FactObservation should be separate entities or one append-only observation model with a derived current view.

### MeetingNote
Preserves raw or manually entered notes, including content that does not map cleanly to a known field. Notes can be tagged and linked to a meeting/company/vacancy.

### QuestionTemplate, MeetingQuestion, Answer
- QuestionTemplate defines reusable wording, category, scope, and optional priority.
- MeetingQuestion is an instance of a question for a company/vacancy/meeting and tracks its state.
- Answer records the response, source meeting, evidence, and answer time.

Do not equate an empty answer with "not asked". Keep workflow state explicit.

Suggested states:
- not_asked;
- unanswered;
- partially_answered;
- answered;
- not_applicable;
- follow_up_required.

### FactProposal
A proposed structured change produced by a user, parser, or AI processor. It has a review state such as pending, accepted, rejected, or deferred.

A proposal must retain evidence and target scope. Accepting a proposal invokes a use case; it does not execute SQL from the presentation layer.

## 3. Important distinctions

- Company profile is not a vacancy profile.
- Vacancy is not an application.
- Meeting commentary is not a verified fact.
- Extracted information is not accepted information.
- Current value is not the same as historical observation.
- Not asked is not unanswered.
- Local persistence is not synchronization.
- A URL is a source reference, not a stable identity by itself.

## 4. Questions for the first design review

1. Can one vacancy have multiple application attempts? What does "duplicate application" mean?
2. How are subsidiaries, brands, staffing agencies, and legal entities represented?
3. Which facts are scalar current values, and which require observation history?
4. How are conflicting facts displayed and resolved?
5. Are questions attached to a company, a vacancy, a meeting, or a reusable template plus scoped instances?
6. How do we represent a person whose name or role is not yet confirmed?
7. What should happen when a vacancy URL changes or becomes inaccessible?
8. Which deletion operations are reversible, and what history must remain?
9. Which records are archived rather than deleted?
10. What is the smallest useful schema for the first milestone?
