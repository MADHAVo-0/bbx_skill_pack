---
name: brainbox-define-intent-validation
description: Validate the DEFINE package for clarity, completeness, consistency, traceability and readiness for stakeholder review.
---

# DEFINE — Intent Validation

## Objective
Find weaknesses in the requirements package before it is handed to the user for review.

## Inputs
Intake record, requirements, scope, constraints, dependencies, assumptions, risks, acceptance criteria and clarification log.

## Validation checks

### Understanding
- Is the problem or opportunity clear?
- Is the desired outcome stated?
- Are the relevant users or stakeholders identified where known?
- Can a non-technical reader understand the document?

### Requirements
- Does each requirement express one main obligation?
- Is it solution-neutral unless a constraint says otherwise?
- Are vague terms clarified or flagged?
- Are sources, evidence classifications and statuses recorded?
- Are user-confirmed requirements genuinely supported by explicit user statements?
- Are repository observations kept separate from desired behaviour and preservation constraints?
- Are priorities supported by user input?
- Are requirements free from unsupported claims and accidental duplication?

### Scope and uncertainty
- Are inclusions and exclusions explicit?
- Are constraints distinguished from preferences?
- Are assumptions, dependencies, risks and open questions visible?
- Are assumptions still labelled as assumptions until explicitly confirmed?
- Are conflicts surfaced rather than silently resolved?
- Have short or ambiguous answers been interpreted narrowly, without treating them as blanket confirmation?

### Acceptance and traceability
- Does every criterion link to a valid requirement?
- Does each criterion genuinely test its linked requirement?
- Do important Must requirements have criteria?
- Are criterion conditions observable?
- Are criteria defined rather than incorrectly marked as passed?
- Are unknown thresholds marked for clarification?

### Document integrity
- Are IDs unique?
- Do cross-references resolve?
- Are all statuses consistent?
- Does the document distinguish confirmed information from proposals and assumptions?

## Finding severity
- **Blocker:** prevents a reliable statement of intent or creates a material contradiction.
- **Important:** the draft is usable for review, but the user should resolve the issue.
- **Editorial:** improves readability without changing meaning.

## Output
Validation report with:
- Check performed
- Result (`Pass`, `Issue`, `Not applicable`)
- Finding and severity
- Affected IDs
- Recommended correction

Conclude with one recommendation:
- `DRAFT — clarification required`
- `READY FOR USER REVIEW`
- `BLOCKED — required information unavailable`

Never set `APPROVED BY USER`. Only the user can approve.


## Approval integrity
- A clarification answer is not approval of the final documents.
- A user's confirmation of selected requirements is not automatically approval of every section.
- `APPROVED BY USER` is prohibited during validation unless explicit approval of the complete final package has already been supplied.
- The normal output of validation is `READY FOR USER REVIEW`, not approval.
