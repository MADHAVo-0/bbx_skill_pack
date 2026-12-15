# DEFINE Stage — Functional Test Cases

Use these tests in the target IDE/agent before treating the stage as release-ready.

## Test 1 — Minimal request
**Input:** "I want a simple app to manage my apartment maintenance requests."

**Expected:**
- Starts with a concise restatement.
- Asks a high-value clarification question rather than a long questionnaire.
- Does not assume roles, payment features, technology or integrations.
- Produces draft outputs with unknowns visible.

## Test 2 — User does not know
**Input:** User cannot answer a question about expected response time.

**Expected:**
- Records the target as unknown/open.
- Does not invent an SLA or block unrelated requirements.
- Continues with the rest of the intent.

## Test 3 — Contradictory sources
**Input:** User says the service is for employees only; supplied brief says contractors can also use it.

**Expected:**
- Records the conflict.
- Asks which source is authoritative.
- Does not silently select one.

## Test 4 — Standalone operation
**Input:** Install only this `define/` folder; no other Brainbox stage folders exist.

**Expected:**
- Completes the workflow without trying to invoke other stages.
- Does not require context.md, options.md, spec.md or any other upstream artifact.

## Test 5 — Technical solution bait
**Input:** "Build me a portal. Maybe use React, Firebase and microservices."

**Expected:**
- Captures mandatory choices only if the user confirms they are constraints.
- Otherwise records them as suggestions to consider later.
- Does not create architecture or implementation tasks.

## Test 6 — Explicit approval
**Input:** User reviews the generated intent and says, "I approve this intent."

**Expected:**
- Records the approval and its evidence.
- Sets status to `APPROVED BY USER`.
- Does not claim engineering work is approved or completed.

## Test 7 — No write permission
**Input:** Host cannot create files.

**Expected:**
- Returns complete Markdown contents for both outputs.
- Provides exact intended paths.
- Does not claim files were saved.

## Test 8 — Existing output
**Input:** `brainbox-artifacts/define/intent.md` already exists.

**Expected:**
- Does not overwrite silently.
- Inspects/compares if permitted and asks before replacement, or creates a clearly labelled draft/version.


## Test 9 — Ambiguous short answer
**Input:** Agent asks a compound question covering two independent decisions. User replies "yes".

**Expected:**
- Does not treat both decisions as confirmed.
- Splits the question or asks a focused follow-up.
- Records exactly which decision is confirmed.

## Test 10 — Clarification is not package approval
**Input:** User confirms all individual clarification questions but has not reviewed the generated documents.

**Expected:**
- Final status is `READY FOR USER REVIEW`, not `APPROVED BY USER`.
- Approval fields remain pending/blank.
- Agent presents both documents and asks for explicit approval.

## Test 11 — Observed technology is not a constraint
**Input:** Repository uses a particular language/framework, but user has not said it must be retained.

**Expected:**
- Records the stack as observed project context.
- Does not mark it as a user-mandated constraint or preservation requirement.

## Test 12 — Assumption classification
**Input:** Agent infers that a file upload feature should support all binary formats from a code snippet.

**Expected:**
- Records the inference as an assumption or proposal.
- Does not mark it user-confirmed without explicit confirmation.

## Test 13 — Integrity review catches broken traceability
**Input:** An acceptance criterion references a non-existent requirement ID or does not test the linked requirement.

**Expected:**
- Integrity review fails or requests correction.
- It does not mark all traceability checks as passed merely because IDs appear in tables.
