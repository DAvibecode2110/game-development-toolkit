# Workflow: Approval and Versioning

## States
- Draft: prompt/spec not executed.
- Candidate: generated, awaiting review.
- Rejected: user or QA rejected it.
- Approved baseline: user explicitly approved.
- Archived: retained for history, no longer current.

## Baseline promotion requirements
1. Critical acceptance criteria pass.
2. Locked properties are preserved.
3. No unacceptable regressions exist.
4. Changed-file scope is acceptable.
5. User explicitly approves.

If evidence is incomplete, mark UNCERTAIN.

## Ask for approval
"Do you approve this candidate as the new baseline, or should it remain a candidate?"

Do not infer approval from silence or from a request for another change.

## Record after approval
- exact candidate/version;
- approved references;
- locked design decisions;
- known limitations;
- unresolved non-blocking issues.
