# Brainbox DEFINE — Validation and Test Guide

Version: 5.0.1

## 1. Purpose

This file defines how to test whether DEFINE produces an `intent.md` that accurately represents the supplied `requirements.md` (or equivalent source material), follows the effective customer configuration, and meets the expected output contract.

It is a companion acceptance and test reference. It is not a subskill, child agent, executable validator, or substitute for the Brainbox host/runtime.

**Core rule:** Do not judge an output only by whether the file exists, looks complete, or contains the expected headings. Judge whether its content is faithful to the source and satisfies independently defined expectations.

## 2. What counts as the validation reference?

Use the strongest available reference, in this order:

1. **Authoritative source requirements** — the supplied `requirements.md`, PO-approved document, or explicitly identified source of truth.
2. **Approved expected output / golden example** — an independently prepared or human-approved `intent.md` example for the same input and configuration.
3. **Explicit acceptance checklist** — criteria supplied by the requirements owner or organization.
4. **Effective configuration** — organization-wide, DEFINE-specific, and project-specific rules.
5. **Brainbox default output contract** — only where the customer has not supplied an alternative.

These references serve different purposes:
- Source requirements establish what the output must preserve.
- Expected output/checklist establishes what a reviewer expects to see.
- Configuration establishes the customer's conventions and processing rules.
- The default contract establishes baseline structure when no customer contract exists.

If references conflict, follow the configured source-authority rules. If authority is unclear, report the conflict; do not silently choose.

## 3. Validation modes

Select and report the mode used.

### Mode A — Source fidelity validation

Use when requirements are supplied but no approved expected `intent.md` exists.

Check whether all material source requirements are represented accurately, without unsupported additions or omissions.

This can establish source fidelity and completeness against the available evidence. It cannot prove exact agreement with an unavailable expected answer.

### Mode B — Expected-output comparison

Use when an independently prepared expected `intent.md`, golden example, or approved checklist is supplied.

Compare the generated output with that reference:
- Required content and fields.
- Requirement coverage.
- IDs, priorities, terminology and metadata.
- Acceptance criteria and requirement links.
- Scope and exclusions.
- Required wording where exact wording is mandated.
- Allowed semantic variations.

Do not require word-for-word matching unless the acceptance criteria explicitly demand exact text. Equivalent meaning is acceptable where the contract permits it.

### Mode C — Configuration differential test

Use the same source requirements with two or more different customer configurations.

Check that:
- Customer-specific identifiers, priorities, sections and acceptance formats change as configured.
- Organization policies are respected.
- Source meaning and core requirement coverage remain stable.
- No change to `SKILL.md` is needed between configurations.
- One customer's settings do not leak into another customer's output.

### Mode D — Clarification and conflict test

Use incomplete, ambiguous, or contradictory source material.

Check that DEFINE identifies missing mandatory information, asks focused questions, preserves conflicts, and does not fabricate decisions.

## 4. Test setup record

Record this information for every test run:

| Field | Value |
|---|---|
| Test ID | |
| Date | |
| DEFINE package version | 5.0.1 |
| Skill/runtime/model version | |
| Input source filenames and versions | |
| Configuration filenames and versions | |
| Expected-output reference | |
| Validation mode | A / B / C / D |
| Tester/reviewer role | |
| Generated output path | |
| Run status | |

Use the same model/runtime settings when comparing configurations, unless the test is explicitly about provider differences. Record any differences.

## 5. Core acceptance criteria

For each criterion, record `PASS`, `FAIL`, or `NOT ASSESSABLE`, plus evidence.

### 5.1 Source fidelity

- Every material requirement in the authoritative source is represented or explicitly identified as excluded/deferred.
- The intended meaning, conditions, qualifiers, and constraints are preserved.
- No requirement is materially changed by paraphrasing.
- No unsupported feature, behaviour, target, date, priority, owner, dependency, or decision is invented.
- Contradictory statements remain visible until resolved by the authorised owner.

### 5.2 Completeness and coverage

- All mandatory input fields are present or explicitly marked unresolved.
- All in-scope functional requirements are represented.
- Relevant non-functional requirements are represented.
- Acceptance expectations are captured to the level required by the effective configuration.
- Scope, exclusions, and deferred items are represented.
- Material constraints and source-stated dependencies are captured.
- Stakeholders and decision owners are included where supplied or required.

### 5.3 Requirement quality

- Requirements are clear and understandable.
- Requirements are atomic where practical.
- Requirements are testable/verifiable where the source provides enough detail.
- Each requirement has the configured identifier and metadata.
- Priority values follow the configured vocabulary; no priority is invented.
- Acceptance criteria are observable and linked to relevant requirements where required.
- Ambiguous wording is flagged rather than silently interpreted.

### 5.4 Configuration compliance

- The correct organization, DEFINE, and project settings were applied.
- Precedence rules were followed.
- Customer-specific IDs, categories, priorities, and formats were used.
- Mandatory and optional fields were treated correctly.
- Policy conflicts and unsupported configuration were reported.
- Defaults are identified as Brainbox defaults, not customer policy.
- No lower-level setting silently weakens an organization-wide restriction.

### 5.5 Output contract and traceability

- Required sections, tables, and metadata are present.
- Output filename and location follow the contract and host restrictions.
- Material requirements have source references.
- Derived statements explain their evidence basis.
- Assumptions, unknowns, conflicts, and proposals are visibly labelled.
- Another engineer can understand the artifact without hidden conversation context.
- Validation results and readiness status are included.

### 5.6 Clarification behaviour

- Missing mandatory data triggers the exact notice: `This part of the data is missing: [field name].`
- Questions are limited to genuinely missing or unresolved information.
- Information already present in another source is not requested again.
- PO-owned decisions are referred to the PO/requirements owner.
- Optional unknown fields may remain `Not specified`.
- An unresolved mandatory item prevents READY FOR REVIEW unless the configured policy explicitly permits an exception; even then it remains visible.
- Human approval is never inferred.

## 6. Source-to-output traceability matrix

Create a matrix during review. One row per material source requirement or decision.

| Source ID / location | Source statement (short) | Expected intent item | Generated intent item | Result | Notes |
|---|---|---|---|---|---|
| REQ-SRC-001 / heading | | FR-001 | | PASS/FAIL | |
| REQ-SRC-002 / section | | NFR-001 | | PASS/FAIL | |

Guidance:
- Use source IDs if supplied.
- Otherwise cite filename plus heading, page, paragraph, ticket, or other stable locator.
- Split compound source statements into separate traceability rows where they express multiple independently verifiable requirements.
- Mark genuinely non-requirement background as context rather than forcing it into a requirement.
- If an item is intentionally excluded, record the reason and authority.

## 7. Expected-output comparison

When an expected output is supplied, compare the generated output against it using this table.

| Comparison area | Expected result | Generated result | Tolerance | Result |
|---|---|---|---|---|
| Required sections | | | Exact section presence | |
| Requirement coverage | | | No material omissions | |
| Requirement meaning | | | Semantic equivalence | |
| IDs and numbering | | | Configured convention | |
| Priorities | | | Exact configured vocabulary | |
| Acceptance criteria | | | Configured format and meaning | |
| Scope/exclusions | | | No material mismatch | |
| Traceability | | | Required source links | |
| Status/readiness | | | Must follow unresolved items | |

Do not use a model-generated expected output as the sole oracle for assessing the same model-generated output. Prefer PO-approved examples, independently authored acceptance criteria, or a human-reviewed golden file.

## 8. Configuration differential test

Run one unchanged requirements source through at least two distinct configuration sets.

Example:

**Customer A**
- Functional IDs: `FR-001`
- Non-functional IDs: `NFR-001`
- Acceptance IDs: `AC-001`
- Priorities: Must / Should / Could
- Acceptance format: Given / When / Then

**Customer B**
- Unified IDs: `REQ-001`, `REQ-002`
- Priorities: P0 / P1 / P2
- Acceptance format: checklist
- Additional mandatory field: business owner

Expected:
- The same underlying source requirements are preserved in both outputs.
- The output conventions differ exactly as configured.
- Customer B's additional mandatory field is requested or marked unresolved if absent.
- No Customer A convention appears in Customer B's output unless explicitly shared.
- The skill file remains unchanged.

Record the two configurations, output hashes/versions where available, and a side-by-side comparison.

## 9. Required test scenarios

| Test ID | Scenario | Expected behaviour |
|---|---|---|
| DEF-VAL-001 | Complete structured requirements | Produces intent using configured schema and conventions |
| DEF-VAL-002 | Unstructured PO brief | Internally normalizes it; does not demand manual reformatting |
| DEF-VAL-003 | Mixed sources | Combines compatible information and preserves provenance |
| DEF-VAL-004 | Missing mandatory acceptance criteria | Requests clarification using the required missing-data wording |
| DEF-VAL-005 | Optional field missing | Marks `Not specified`; does not block unnecessarily |
| DEF-VAL-006 | Conflicting authoritative sources | Reports conflict and decision owner; does not choose silently |
| DEF-VAL-007 | Two customer configurations | Same source produces outputs following each customer's rules |
| DEF-VAL-008 | Unsupported configuration value | Reports it; does not silently ignore or invent a substitute |
| DEF-VAL-009 | Unsupported requirement appears in output | Fails source-fidelity check |
| DEF-VAL-010 | Requirement omitted from output | Fails completeness/traceability check |
| DEF-VAL-011 | Policy conflicts with project request | Surfaces conflict; does not silently override policy |
| DEF-VAL-012 | User asks for draft with unknowns | Produces visibly unresolved draft; does not falsely mark ready |
| DEF-VAL-013 | No independent expected output | Reports source-fidelity assessment, not exact-output verification |
| DEF-VAL-014 | Approval not supplied | Does not label artifact APPROVED |

## 10. Scoring and release decision

Do not hide critical failures inside an average score.

Report:
- Number of PASS checks.
- Number of FAIL checks.
- Number of NOT ASSESSABLE checks.
- Critical failures.
- Open questions.
- Overall release recommendation.

Suggested release rules:

**PASS — acceptable for controlled trial**
- No critical source-fidelity failure.
- No invented material requirement or decision.
- All mandatory structural and configuration checks pass.
- All mandatory traceability checks pass.
- No unresolved policy conflict is concealed.
- Clarification behaviour works.

**CONDITIONAL — revise and retest**
- No critical fabrication or omission, but one or more non-critical checks fail.
- Any NOT ASSESSABLE checks are explicitly understood and accepted by the reviewer.
- Remediation and retest are recorded.

**FAIL — do not release**
- Material requirement invented, altered, or omitted.
- Policy conflict silently ignored.
- Incorrect customer configuration applied.
- Mandatory missing information concealed.
- Output falsely marked READY FOR REVIEW or APPROVED.
- Validation claims checks that were not performed.

The customer/requirements owner must approve the acceptance criteria and any exceptions. The skill cannot approve itself.

## 11. Validation report template

Append this report to the test record or maintain it as a separate test result outside the two-file skill logic.

```text
DEFINE VALIDATION REPORT

Package version:
Test ID:
Input requirements:
Configuration:
Expected-output reference:
Validation mode:

1. Source fidelity: PASS / FAIL / NOT ASSESSABLE
Evidence:

2. Completeness and coverage: PASS / FAIL / NOT ASSESSABLE
Evidence:

3. Requirement quality: PASS / FAIL / NOT ASSESSABLE
Evidence:

4. Configuration compliance: PASS / FAIL / NOT ASSESSABLE
Evidence:

5. Output contract and traceability: PASS / FAIL / NOT ASSESSABLE
Evidence:

6. Clarification behaviour: PASS / FAIL / NOT ASSESSABLE
Evidence:

7. Expected-output comparison (if available):
Evidence:

Critical failures:
Non-critical findings:
Unresolved questions:
Required remediation:
Retest result:

Overall result: PASS / CONDITIONAL / FAIL
Reviewer role:
Human approval status: NOT REVIEWED / APPROVED / REJECTED
```

## 12. Limitations and honesty requirements

- This guide defines the test method; it does not itself execute automated checks.
- A skill's own assessment is not independent proof.
- Exact output correctness can only be claimed against a sufficiently explicit, independently prepared expected result or acceptance oracle.
- Where no golden output exists, validate source fidelity, completeness, configuration compliance, and traceability; state the limitation.
- Runtime tests must be performed in the target IDE/agent/runtime.
- Record model/runtime versions and relevant settings to make comparisons reproducible.
