---
name: brainbox-define-acceptance-criteria
description: Write observable acceptance criteria and link them to the requirements they are intended to verify.
---

# DEFINE — Acceptance Criteria

## Objective
Make it possible for a stakeholder to judge whether a requirement has been met.

## Inputs
Requirements register, business rules, user journeys, scope and clarification log.

## Procedure
1. Review each requirement and identify the observable result that would demonstrate it is satisfied.
2. Write one or more criteria for important requirements.
3. Use Given / When / Then where it clarifies context, action and expected result. Otherwise use a direct measurable statement.
4. Include relevant normal, boundary and failure cases.
5. Assign stable IDs: `AC-001`, `AC-002`, etc.
6. Link each criterion to one or more valid requirement IDs.
7. State what evidence could demonstrate the criterion (for example an observed workflow, report, user confirmation or test result).
8. If the expected threshold or rule is unknown, do not invent it. Mark the criterion as `Needs clarification` and create or reference an open question.
9. Check that each Must requirement has at least one meaningful criterion, or explain why it does not.
10. Verify that each criterion actually tests the outcome stated in its linked requirement; a link alone is not sufficient.
11. Check that a criterion does not introduce a new feature, policy, threshold or technical decision that is absent from the linked requirement or confirmed source.
12. Distinguish a criterion that is defined from evidence that a criterion has passed. DEFINE only defines criteria; it does not execute them.

## Criterion quality
A good criterion is:
- Observable
- Unambiguous
- Relevant to a requirement
- Feasible to assess
- Specific enough to distinguish pass from fail

Example:
- Requirement: `FR-004` — A user can reset their password.
- Criterion: `AC-006` — Given a registered user who requests a password reset, when they complete the approved reset process with a valid reset token, then they can sign in using the new password and the previous password no longer works.

This is an illustrative pattern, not a default feature to add to every project.

## Output
Acceptance criteria register containing:
- Criterion ID
- Linked requirement ID(s)
- Given / When / Then or observable condition
- Evidence expected
- Status (`Defined`, `Needs clarification`)

## Do not
- Claim that criteria have passed; DEFINE only defines them
- Invent performance, security or business thresholds
- Write implementation or test scripts
