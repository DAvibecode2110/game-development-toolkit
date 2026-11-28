# Workflow: Performance Optimization

1. Confirm target hardware/platform and user-visible performance problem.
2. Define a budget/metric: frame time, memory, load time, build size, bandwidth, battery, etc.
3. Capture baseline under reproducible conditions.
4. Profile and identify the bottleneck.
5. Rank options by expected impact, risk, and implementation cost.
6. Choose the smallest high-value change.
7. Re-measure under comparable conditions.
8. Check visual/gameplay quality and stability for regressions.
9. Report before/after values, measurement method, environment, and uncertainty.

Without profiling evidence, label suggestions as hypotheses, not proven optimizations.
