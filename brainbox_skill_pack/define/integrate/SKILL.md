---
name: brainbox-define-integrate
description: Run the mandatory requirements integrity review, then consolidate DEFINE outputs into intent.md and requirements-checklist.md.
---

# DEFINE — Integration

## Purpose
Create the final, user-readable DEFINE deliverables from the intake, clarification, requirements, scope, acceptance and validation work.

This skill is part of DEFINE. It does not depend on another Brainbox stage.

## Inputs
Use all available DEFINE working records:
- Intake record
- Clarification log
- Requirements register
- Scope and exclusions
- Constraints and dependencies
- Assumptions and risks
- Acceptance criteria
- Validation findings
- Supplied source references

If a working record is absent, do not fabricate it. Mark it unavailable or not applicable.

## Output files
Create, if permitted:
- `brainbox-artifacts/define/intent.md`
- `brainbox-artifacts/define/requirements-checklist.md`

Do not overwrite an existing file without checking with the user. If the host cannot write files, return the complete Markdown contents and intended paths.

## intent.md required structure
1. Title and document status
2. Executive summary
3. Background and current situation
4. Problem or opportunity
5. Goals and desired outcomes
6. Users and stakeholders
7. Functional requirements
8. Non-functional requirements (only relevant ones)
9. Business rules
10. Scope: in scope, out of scope and deferred
11. Constraints
12. Dependencies
13. Assumptions
14. Risks
15. Acceptance criteria
16. Open questions
17. Source notes
18. Approval record

Use clear language. Include tables where they improve scanning. Explain acronyms and specialist terms.

## requirements-checklist.md required structure
1. Requirement register with IDs, statements, source, priority and status
2. Acceptance criteria register with IDs and linked requirement IDs
3. Traceability check
4. Scope and constraint checklist
5. Assumptions, dependencies and risks
6. Open questions and blockers
7. Validation findings
8. Gate 1 user-review checklist
9. Approval status and evidence

## Mandatory Requirements Integrity Review

Complete this review before generating the final files. Do not merely tick boxes because a section exists; inspect the actual content and cross-references.

### A. Evidence and decision integrity
1. Check every `User-confirmed` item against an explicit, unambiguous user statement.
2. Check that `Observed` items are supported by files or actions actually inspected.
3. Keep source-provided statements, observations, assumptions, proposals and unknowns distinct.
4. Never upgrade an assumption to confirmed merely because the user answered a different question with "yes", "okay", "ya" or similar.
5. Confirm that each clarification answer is linked only to the question it actually answered.
6. Separate current implementation facts, observed gaps, desired behaviour and preservation constraints.

### B. Requirement and acceptance integrity
7. Check requirement IDs and acceptance-criterion IDs are unique.
8. Check every criterion references an existing requirement.
9. Check each criterion genuinely tests the linked requirement, not merely shares a topic.
10. Check important Must requirements have meaningful criteria or an explicit explanation.
11. Check criteria do not introduce unsupported requirements, thresholds, policies or technical decisions.
12. Confirm that criteria are labelled as defined, not passed; no test result can be claimed unless a test was actually run and observed.

### C. Scope and document integrity
13. Check in-scope, out-of-scope and deferred items are distinct.
14. Check constraints have evidence and are not inferred solely from the current technology stack.
15. Check dependencies, assumptions, risks and open questions are consistently identified in both documents.
16. Preserve conflicts and unresolved matters; do not silently choose an interpretation.
17. Check all cross-references and IDs between `intent.md` and `requirements-checklist.md`.
18. Remove unsupported claims and correct inconsistencies where evidence is unambiguous. If not, surface the issue.

### D. Approval integrity
19. Set the package to `READY FOR USER REVIEW` by default after a successful integrity review.
20. Do not mark Gate 1 review checkboxes as user-completed before the user reviews the final documents.
21. Do not set `APPROVED BY USER` based on clarification answers, agreement with individual assumptions, "all confirm", or a request to generate the documents.
22. After presenting the complete package, ask the user to explicitly approve both deliverables or request changes.
23. Only after explicit approval of the complete package may the status be changed to `APPROVED BY USER`. Record the exact approval evidence and date/context.

### Review outcome
Record:
- `PASS` — no material integrity issues found.
- `PASS WITH OPEN ITEMS` — ready for review; non-blocking questions remain.
- `FAIL — REVISION REQUIRED` — material inconsistency or unsupported claim must be corrected before presentation.
- `BLOCKED` — required information is unavailable.

Do not present a failed package as ready for review.

## Finalisation procedure
1. Complete the Requirements Integrity Review.
2. If it fails, correct supported issues or return to the relevant child skill; repeat the review.
3. Generate `intent.md` and `requirements-checklist.md` using the structures below.
4. Set the document status to `READY FOR USER REVIEW` unless explicit approval of this exact complete package already exists.
5. Save both deliverables and confirm whether each write succeeded.
6. Present both documents or their exact paths, summarise material open items, and request explicit user review.

## Two separate completion states

**Stage completion:** `READY FOR USER REVIEW` means DEFINE has completed its work and produced a checked package.

**Approval completion:** `APPROVED BY USER` means the user explicitly approved the complete package after seeing it. This is a separate event and must never be inferred.

## Gate 1 status
Use exactly one:
- `DRAFT — clarification required`
- `READY FOR USER REVIEW`
- `BLOCKED — required information unavailable`
- `APPROVED BY USER`

Only use `APPROVED BY USER` when the user explicitly approves the actual intent or an authoritative approval record is supplied. Otherwise set `READY FOR USER REVIEW` or `DRAFT`.

## Final hand-off
Tell the user:
- Which files were created and their exact paths
- The status
- The most important open questions or assumptions
- Any blockers
- What the user needs to review or decide next

Do not claim that the eventual product has been built, tested or verified.
