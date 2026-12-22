# Conceptual domain model

This describes concepts and relationships, not a finalized SQL schema. Refine it before writing migrations.

## 1. Core relationships

~~~text
Company 1 -------- * Vacancy 1 -------- * Application
   |                    |                       |
   * Meeting *----------+-----------------------+
   * Person (through meeting participation)
   * FactObservation
   * Question/Answer records

Meeting 1 -------- * MeetingNote
Meeting 1 -------- * FactProposal
QuestionTemplate 1 -------- * MeetingQuestion
~~~

A company has many vacancies. A confirmed vacancy belongs to one canonical company. A vacancy may have multiple application attempts if product rules permit. A meeting belongs to a company and may refer to a vacancy/application. Facts and answers retain provenance.

## 2. Candidate entities

### Company
Stable employer identity: identifier, canonical name, website/domains, location, description, aliases, lifecycle state, timestamps. Do not store every changing observation as a mutable column.

### Vacancy
Specific opening: company ID, title, description, canonical URL, source identity/source ID, observed company URL, location/work model, known publication/closing dates, retrieval time, extraction state. Treat descriptions as sourced snapshots.

### Application
Attempt to enter a recruitment process: vacancy ID, applied date, status/stage, next action/date, outcome, notes, timestamps. Model status history where auditability matters and enforce allowed transitions in domain behavior.

### Meeting
Dated interaction with company and optional vacancy/application context. Retain raw commentary independently from extracted facts.

### Person and MeetingParticipation
A person may participate in many meetings. Participation records meeting-specific role/context. Unknown identities need not become fabricated Person records.

### FactObservation
Sourced observation scoped to company, vacancy, person, or application. Candidate dimensions: attribute, typed value, observed time, source, evidence excerpt, confidence/verification state, recorded time, and supersedes/conflicts-with links. Current accepted value is a view over observations, not necessarily the only stored value.

### MeetingNote
Preserves raw or manually entered content that does not map to a structured field.

### QuestionTemplate, MeetingQuestion, Answer
Templates define reusable questions. Scoped instances track progress. Answers retain meeting/source and evidence. Distinguish not_asked, unanswered, partially_answered, answered, not_applicable, and follow_up_required.

### FactProposal
Proposed change from user/parser/AI. Retains target scope, evidence, uncertainty, and pending/accepted/rejected/deferred state. Acceptance invokes a use case, never direct SQL from QML.

## 3. Important distinctions

- Company profile is not vacancy profile.
- Vacancy is not application.
- Meeting commentary is not a verified fact.
- Extracted information is not accepted information.
- Current value is not historical observation.
- Not asked is not unanswered.
- Local persistence is not synchronization.
- URL is a source reference, not necessarily stable identity.

## 4. Design review questions

1. Can one vacancy have multiple application attempts?
2. How are subsidiaries, brands, staffing agencies, and legal entities represented?
3. Which facts need observation history versus a simple current value?
4. How are conflicting facts displayed/resolved?
5. Are questions attached to company, vacancy, meeting, or template plus scoped instance?
6. How are unknown/unverified people represented?
7. What happens when a vacancy URL changes or becomes inaccessible?
8. Which deletions are reversible?
9. Which records are archived rather than deleted?
10. What is the smallest useful first-release schema?
