# Brainbox DEFINE — Input Template and Configuration Guide

Version: 5.0.0

## 1. Purpose

Use this document to provide the information DEFINE needs to create a structured, traceable `intent.md`.

DEFINE accepts:
- Structured requirements using this template.
- Existing unstructured requirements, briefs, tickets, notes, and documents.
- A mixture of structured and unstructured sources.
- Organization policies and requirements standards.
- Project-specific constraints and supporting material.

**You do not have to rewrite raw requirements into this template.** Supply the source as it exists. DEFINE will organize it internally, apply the applicable configuration, and identify missing information.

This template defines the Brainbox default input and output contract. Customer configuration may refine it.

## 2. How to provide inputs

Provide the relevant items together where possible:

1. This completed template, or the original requirements source.
2. Organization-wide policies relevant to requirements processing.
3. DEFINE-specific requirements standards or configuration.
4. Project/change-specific supporting documents.
5. Any glossary, examples, or approved output format.

If you do not have an item, leave it blank or mark it `Not available`. Do not invent an answer.

For multiple sources, identify the authoritative source if known. If you do not know which source is authoritative, say so; DEFINE must not guess.

## 3. Configuration hierarchy

DEFINE uses three levels of configuration:

| Level | What it contains | Example |
|---|---|---|
| Organization-wide | Policies and conventions applying across the organization | Confidentiality, data handling, terminology, document governance |
| DEFINE-specific | Requirements-processing rules | Required fields, requirement IDs, priority vocabulary, acceptance format |
| Project/change-specific | Facts and decisions for this particular change | Feature requirements, scope, constraints, acceptance expectations |

Organization-wide restrictions cannot be silently weakened by DEFINE-specific or project settings. Conflicts between authoritative settings must be surfaced for resolution.

### 3.1 Organization profile

Complete what is known.

- Organization name:
- Industry/domain:
- Product or engineering domain:
- Requirements methodology or internal standard:
- Requirements owner role:
- Organization glossary/terminology source:
- Applicable standards or policy references:
- Policy owner/contact (role is sufficient):
- Configuration version/effective date:

### 3.2 Organization-wide policies relevant to DEFINE

Provide the policy document or summarize the applicable rules. Do not paste secrets, credentials, or restricted information.

- Information classification relevant to requirements:
- Confidentiality and permitted use:
- Data handling or processing-location restrictions:
- Source/document restrictions:
- Retention or audit requirements relevant to the artifact:
- Organization-wide documentation/governance rules:
- Policy documents supplied:
- Policy owner:
- Are these mandatory policies or guidance?:
- Are any settings explicitly overridable by a stage or project? If yes, specify which:

Note: This input records policy requirements for DEFINE to respect. Actual identity, access, storage, data residency, model routing, and security enforcement must be provided by the Brainbox host/runtime.

### 3.3 DEFINE-specific requirements rules

**Required content**
- Mandatory sections:
- Optional sections:
- Mandatory metadata for each requirement:
- Required stakeholder/owner information:
- Required source references:

**Requirement classification**
- Requirement categories to use:
- Identifier format for functional requirements:
- Identifier format for non-functional requirements:
- Identifier format for acceptance criteria:
- Priority vocabulary:
- Meaning/definition of each priority:
- Other classification conventions:

**Requirement quality**
- Required writing standards (e.g. atomic, unambiguous, verifiable):
- Domain-specific quality rules:
- Glossary or terminology rules:
- Rules for measurable non-functional targets:

**Acceptance criteria**
- Preferred format (e.g. Given/When/Then, checklist, other):
- Must every requirement have acceptance criteria?:
- Are exceptions allowed?:
- Who confirms acceptance criteria?:

### 3.4 Source authority and precedence

List the order to use when sources disagree. Example only:

1. Authoritative PO requirements.
2. Approved product specification.
3. Supporting design documents.
4. Tickets and discussion notes.

Your organization's precedence order:
1.
2.
3.
4.

- How should DEFINE handle a source with unclear authority?:
- Who resolves a material source conflict?:
- Are there sources that must never be treated as authoritative?:

### 3.5 Processing and clarification rules

- Which missing fields are mandatory?
- Which missing fields can remain `Not specified`?
- When must DEFINE stop and ask for clarification?
- May DEFINE produce a draft while mandatory information is unresolved?:
- If yes, how must the draft be labelled?:
- Are evidence-backed derived statements allowed?:
- What types of assumptions, if any, are permitted?:
- Who confirms assumptions?:
- Who resolves product/business decisions?:
- Who resolves policy conflicts?:
- Any additional ambiguity or conflict-handling rules:

Default if not configured: DEFINE asks about missing mandatory or decision-critical information, labels unknowns, does not invent answers, and surfaces conflicts.

### 3.6 Output contract

- Required output filename (default: `intent.md`):
- Required output location (default: `brainbox-artifacts/define/`):
- Required sections:
- Required tables/columns:
- Required document-control fields:
- Required traceability format:
- Required status vocabulary:
- Additional metadata:
- Approved example output or reference document:

If no custom output contract is supplied, DEFINE uses the default structure in Part B.

### 3.7 Validation expectations

Specify any customer-specific checks in addition to the Brainbox baseline.

- Required structural checks:
- Required content/quality checks:
- Required policy checks:
- Required traceability checks:
- Acceptance-criteria coverage expectation:
- Scope consistency checks:
- Allowed unresolved items:
- Conditions for READY FOR REVIEW:
- Required human reviewer/approver role:
- Additional validation evidence:

Default validation layers:
1. Structural — required sections, fields, tables and identifiers.
2. Content — fidelity to source, completeness, no unsupported additions.
3. Policy — adherence to applicable configured policies.
4. Traceability — material statements linked to sources.
5. Coverage — scope and acceptance expectations addressed.

## 4. Part A — Project/change requirements

Complete what is known. You may instead provide an existing source document and leave this part blank.

### 1. Change overview
- Title:
- Change type: New capability / Enhancement / Bug fix / Refactor / Other
- Short description:

### 2. Business context
- Problem or opportunity:
- Why is the change needed?
- Desired business/user outcome:
- Priority (if known):

### 3. Users and stakeholders
- Primary users:
- Other affected roles:
- External systems/actors:
- Product Owner / requirements owner:

### 4. Current behaviour
- What happens today?
- What problem or limitation exists?
- Examples, tickets or supporting references:

### 5. Desired behaviour
- What should happen?
- Main user journey/workflow:
- Important edge cases:
- Error/exception behaviour:

### 6. Functional requirements
- Requirement 1:
- Requirement 2:
- Requirement 3:

### 7. Non-functional requirements
- Performance:
- Security/privacy:
- Reliability/availability:
- Accessibility/usability:
- Compatibility:
- Maintainability/operability:
- Other relevant quality requirements:

### 8. Acceptance expectations
- Acceptance expectation 1:
- Acceptance expectation 2:
- Who confirms acceptance?:

### 9. Scope
- In scope:
- Out of scope:
- Deferred:

### 10. Constraints and dependencies
- Technical:
- Business/operational:
- Regulatory/policy:
- External:
- Data:
- Delivery:

### 11. Assumptions and open decisions
- Known assumptions:
- Decisions still required:
- Decision owner: PO / Architect / Security / Operations / Other

### 12. Supporting sources
- Source documents and versions:
- Related tickets:
- Designs/diagrams/examples:
- Relevant repository/file references (only if they help explain the requirement):

### 13. Requirements owner confirmation
- Name/role:
- Date/version:
- Status: Draft / Ready for engineering refinement / Confirmed
- Notes:

## 5. Part B — Default `intent.md` output contract

Unless an applicable customer output contract changes it, DEFINE generates:

`brainbox-artifacts/define/intent.md`

Default sections:

1. Document control and status.
2. Effective configuration summary.
3. Change overview.
4. Business context and intended outcome.
5. Users and stakeholders.
6. Current behaviour.
7. Desired behaviour.
8. Functional requirements.
9. Non-functional requirements.
10. Acceptance criteria.
11. Scope: in, out, deferred.
12. Constraints and dependencies.
13. Assumptions and unknowns.
14. Open questions and conflicts.
15. Source traceability.
16. Output validation results.
17. Readiness and human review status.

Default tables:

**Functional requirements:** ID, requirement, priority, evidence class, source.

**Non-functional requirements:** ID, quality attribute, target/statement, evidence class, source.

**Acceptance criteria:** ID, observable outcome, linked requirement IDs, evidence class, source.

**Open items:** ID, question/conflict, impact, owner, status.

Default identifiers:
- Functional requirements: `FR-001`
- Non-functional requirements: `NFR-001`
- Acceptance criteria: `AC-001`

Default priority values: `Must`, `Should`, `Could`, `Not specified`.

These are Brainbox defaults, not mandatory customer conventions. Use configured customer conventions where valid and non-conflicting.

## 6. Part C — Evidence and status conventions

Every material statement should be distinguishable as one of:

- Explicit — directly stated in a supplied source.
- Derived — faithful interpretation of explicit evidence; basis is explained.
- Assumption — unconfirmed interpretation.
- Unknown — not supplied or not determinable.
- Conflict — authoritative sources disagree.
- Proposed — suggestion requiring human confirmation.

Readiness statuses:

- `READY FOR REVIEW` — mandatory information is available and required checks meet the configured threshold.
- `NEEDS USER / PO INPUT` — mandatory information or material decisions remain unresolved.
- `BLOCKED` — source, configuration, or conflict prevents faithful processing.
- `APPROVED` — only after explicit approval by an authorised human. DEFINE cannot self-approve.

## 7. Part D — Verification checklist

The package also includes `validation.md`. Use it as the detailed test plan and acceptance reference for checking generated `intent.md` against source requirements, configured rules, and any independently supplied expected output.

DEFINE must evaluate actual content, not merely file existence or heading presence.

| Check | What it verifies |
|---|---|
| Configuration validity | Applicable settings are understood; conflicts and defaults are recorded |
| Structure | Required sections, fields, tables and identifiers follow the effective output contract |
| Source fidelity | Meaning of the supplied requirements is preserved |
| Completeness | Mandatory information is supplied or explicitly unresolved |
| Requirement quality | Requirements meet configured clarity, atomicity and verifiability rules |
| Acceptance coverage | Criteria cover requirements to the configured extent |
| Scope | In-scope, out-of-scope and deferred items are accurately represented |
| Policy | Applicable policies are followed or inability to assess is disclosed |
| Traceability | Material requirements and criteria map to sources |
| Evidence integrity | No unsupported requirements, targets, dates, priorities or decisions were invented |
| Handoff | Another stage or engineer can understand the intent without hidden chat context |
| Approval | Approval is not inferred from generation or validation |

For each check, record `PASS`, `FAIL`, or `NOT ASSESSABLE`, with a concise reason.

## 8. Missing information rule

When a mandatory field is missing, DEFINE must tell the user:

**“This part of the data is missing: [field name].”**

It must explain what is needed and why. Ask only for genuinely missing information. Do not ask the user to repeat information available in another source.

If the user does not know a PO-owned answer, retain:

`Unknown — PO confirmation required`

Do not guess. Optional fields may remain `Not specified`.

## 9. Expected-output reference for testing

For stronger verification, provide an independent expected-output reference when available:

- Expected `intent.md` or approved sample:
- Acceptance checklist:
- Required exact phrases/values (if any):
- Fields that must be semantically equivalent rather than word-for-word:
- Known acceptable variations:
- Reviewer/owner of the expected result:

An expected-output reference must be prepared or approved independently of the generated output. Do not derive the expected answer by copying the model's result.

## 10. Important boundaries

- Do not include passwords, API keys, credentials, or secrets in requirements or policy files.
- Do not treat a written policy as technical enforcement of data residency, access, or security; the host/runtime must enforce those controls.
- DEFINE does not design architecture, map repository dependencies, create implementation plans, or modify code.
- DEFINE is one independent skill; no subskills, child agents, or manual conversion step is required.
- Human approval remains separate from output generation and validation.
