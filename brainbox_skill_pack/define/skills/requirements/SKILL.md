---
name: brainbox-define-requirements
description: Convert understood needs into atomic, solution-neutral functional and relevant non-functional requirements.
---

# DEFINE — Requirements

## Objective
Describe what is required, not how engineers must implement it.

## Inputs
Intake record, clarification log, user sources, business rules and scope notes.

## Requirement categories
- **Functional (`FR`)** — capabilities, actions, inputs, outputs and system behaviour.
- **Non-functional (`NFR`)** — relevant quality expectations such as security, privacy, accessibility, performance, reliability, usability, auditability or maintainability.
- **Business rule (`BR`)** — policy, calculation, eligibility, approval or operational rule the solution must follow.

Do not force every project to have every category. Include only relevant requirements.

## Procedure
1. Extract each distinct user need or obligation.
2. Split compound statements into atomic requirements where practical.
3. Phrase each requirement so it can be understood and later verified.
4. Keep the language solution-neutral.
5. Preserve explicit user-mandated technologies or approaches as constraints, not as your own recommendations.
6. Assign stable IDs: `FR-001`, `NFR-001`, `BR-001`.
7. Record:
   - Requirement statement
   - Rationale / why it matters
   - Source
   - Evidence classification (`User-confirmed`, `Source-provided`, `Observed`, `Assumption`, `Proposed`, `Unknown`)
   - Priority (`Must`, `Should`, `Could`, `Not prioritised`)
   - Status (`Confirmed`, `Proposed`, `Assumption`, `Open`, `Deferred`)
   - Related stakeholder or user group, if known
8. A repository observation proves only what was observed in the inspected files; it does not by itself prove that the user wants that behaviour preserved or changed.
9. Do not label a requirement `User-confirmed` unless the user explicitly stated or unambiguously confirmed that requirement.
10. If a requirement is inferred from a source or brief, label it `Source-provided` or `Proposed`, as appropriate. If it depends on an unconfirmed inference, link it to an assumption or open question.
11. Flag duplicates, conflicts, vague words and requirements without a clear source.
12. Do not invent numeric targets. Ask for a target or mark it open if a measurable value is necessary.

## Writing patterns
Prefer:
- "A user can ..."
- "The system must ..."
- "An administrator can ..."
- "The service must retain ... for [duration]" only when duration is known or explicitly left open.

Avoid:
- "The system should be modern."
- "The app must be very fast."
- "Use React and MongoDB." (unless the user explicitly requires them)
- Bundling unrelated behaviours into one requirement.

## Output
A requirements register suitable for inclusion in `intent.md` and `requirements-checklist.md`.

## Do not
Do not design APIs, data schemas, architecture, classes, deployment or implementation tasks.


## Existing implementation versus desired requirement
When defining an existing software project, keep these separate:
- **Observed current behaviour:** what inspected code or documentation currently does.
- **Observed gap:** a difference or defect established by inspection.
- **User requirement:** what the user explicitly wants the system to do.
- **Preservation constraint:** an existing behaviour or implementation the user explicitly wants retained.
- **Proposed requirement:** a reasonable suggestion that still needs user acceptance.

Do not turn an observed implementation detail into a mandatory requirement merely because it exists today. Do not assume that a user wants every existing feature preserved.
