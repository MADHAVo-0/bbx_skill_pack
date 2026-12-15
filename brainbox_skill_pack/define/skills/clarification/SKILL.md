---
name: brainbox-define-clarification
description: Identify ambiguity and decision-critical gaps, then ask the user focused clarification questions.
---

# DEFINE — Clarification

## Objective
Resolve uncertainty that could materially change the intent, scope, priority or acceptance of the request.

## Inputs
Intake record, source materials and any draft requirements.

## Procedure
1. Look for vague terms (for example "fast", "simple", "secure", "automatic" or "real-time").
2. Look for missing actors, triggers, inputs, outputs, business rules, failure behaviour and boundaries.
3. Look for contradictions between the user, documents and other sources.
4. Classify each gap:
   - **Blocking:** a reliable requirement cannot be written without an answer.
   - **Important:** a useful draft is possible, but the uncertainty must be visible.
   - **Optional:** can be left for later without weakening the intent.
5. Rank questions by impact. Ask the highest-impact question first.
6. Ask one question at a time by default. Give a short example if it helps the user answer.
7. Avoid compound questions that ask the user to confirm multiple independent decisions.
8. If a question necessarily contains more than one part, record each part separately and verify each answer independently.
9. Do not interpret a short answer such as "yes", "okay" or "ya" as confirmation of every clause in a compound question. If the answer could have multiple meanings, ask a focused follow-up.
10. Preserve the user's exact answer and the exact question it answered. Do not broaden the answer beyond its clear meaning.
11. Record the user's exact decision or answer and the requirements it affects.
12. If the user cannot answer or asks to proceed, record `Open`, `Unknown` or `Deferred` and continue when safe.
13. Stop when remaining gaps are non-blocking, or explain why the stage is blocked.

## Clarification log fields
- Question ID (`Q-001`)
- Question
- Why it matters
- User answer
- Status (`Resolved`, `Open`, `Deferred`)
- Affected requirement IDs

## Do not
- Ask questions merely to fill every heading in a template
- Ask again when the answer is already available
- Force the user to choose a technical implementation
- Invent a response when the user does not know
- Treat silence as approval


## Approval is not clarification
A user's answer to a clarification question confirms only the matter asked. It is not approval of the complete intent document, requirements checklist, or Gate 1 package. Approval must be requested separately after the final documents are presented.
