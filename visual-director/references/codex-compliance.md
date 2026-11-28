# Codex Compliance and Failure Attribution

## Criterion status

- PASS: evidence supports compliance.
- FAIL: evidence shows non-compliance.
- UNCERTAIN: evidence is insufficient.
- N/A: criterion does not apply.

## Failure categories

1. **Prompt gap:** ambiguous, incomplete, conflicting, or untestable instruction.
2. **Executor non-compliance:** clear feasible instruction was not followed.
3. **Capability limitation:** environment cannot perform or verify the requested task.
4. **Reference conflict:** references disagree or roles were unclear.
5. **Design ambiguity:** multiple plausible interpretations remain.
6. **Technical constraint:** engine/runtime/pipeline prevents the requested result.
7. **Unknown:** evidence does not support attribution.

## Response

- Prompt gap: improve the complete prompt.
- Executor non-compliance: strengthen explicit requirements and verification; consider a safer boundary.
- Capability limitation: state the limitation and offer a feasible alternative.
- Reference conflict: resolve source of truth before another run.
- Design ambiguity: ask one focused question.
- Technical constraint: explain trade-off and adapt to engine.
- Unknown: gather evidence instead of guessing.

## Two-failure rule

After the same requirement fails two consecutive attempts, stop repeating the same instruction in different words. Reassess the cause and ask the user when a creative decision is needed.
