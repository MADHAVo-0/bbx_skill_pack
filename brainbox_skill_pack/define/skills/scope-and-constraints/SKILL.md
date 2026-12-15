---
name: brainbox-define-scope-and-constraints
description: Establish the boundaries, constraints, dependencies, assumptions and risks of the requested work.
---

# DEFINE — Scope and Constraints

## Objective
Make clear what the current request includes, excludes and depends on.

## Inputs
Intake record, clarified requirements, user-supplied policies and existing project information.

## Procedure

### Scope
1. List the capabilities, outcomes or process changes included in this request.
2. List explicit exclusions.
3. Separate deferred ideas from items that are permanently out of scope.
4. Identify affected users, systems or business processes where known.

### Constraints
Capture only constraints supported by user statements or supplied sources, such as:
- Deadline or delivery window
- Budget or resource limit
- Required compatibility
- Legal, regulatory, contractual or internal policy
- Accessibility or language needs
- Operational restrictions
- User-mandated technology or vendor

Label the source and status. Do not provide legal conclusions or infer that a regulation applies merely because an industry is mentioned.

### Dependencies
Identify required people, decisions, systems, datasets, approvals, external services or events. State what happens if each dependency is unavailable.

### Assumptions
List temporary beliefs needed to prepare the draft. Give each an `ASM` ID, explain its impact and state who should confirm it if known.

### Risks
List plausible risks connected to the request, with cause, possible impact and any user-provided mitigation. Do not present speculation as an established fact.

## Output
- In-scope list
- Out-of-scope list
- Deferred items
- Constraints register (`CON-###`)
- Dependencies register (`DEP-###`)
- Assumptions register (`ASM-###`)
- Risks register (`RISK-###`)

## Do not
- Invent a budget, deadline, policy or compliance obligation
- Make technical design decisions
- Hide exclusions or uncertainty
- Treat a suggested constraint as confirmed without user confirmation


## Evidence classification rule
For every scope item, constraint, dependency, assumption and risk, preserve its evidence basis:
- `User-confirmed`: explicitly stated or unambiguously confirmed by the user.
- `Source-provided`: stated in a supplied document or policy.
- `Observed`: directly established by permitted inspection.
- `Assumption`: inferred but not confirmed.
- `Proposed`: suggested by Brainbox for user consideration.
- `Unknown`: not established.

An observed technology, file format, library or code pattern is not automatically a user-mandated constraint. An assumption does not become confirmed because the user answers a different question affirmatively. Keep deferred decisions open until the user actually decides them.
