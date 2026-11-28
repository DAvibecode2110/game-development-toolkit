# Workflow: Debugging and Root Cause

1. Capture expected vs actual behavior, reproduction steps, environment, frequency, and logs.
2. Reproduce or state why reproduction is unavailable.
3. Identify the smallest affected subsystem.
4. Trace relevant state, inputs, timing, ownership, and data flow.
5. Form multiple plausible hypotheses.
6. Test hypotheses with targeted evidence.
7. Confirm root cause before calling it root cause.
8. Implement the smallest correction.
9. Add a regression test or repeatable manual check.
10. Test edge cases and adjacent behavior.
11. Report confidence, evidence, and unresolved uncertainty.

Do not make several unrelated changes to see what sticks.
