# Testing and Validation Strategy

## Test pyramid, adapted to project

Use fast tests for deterministic rules, integration tests for system boundaries, and a smaller number of runtime/end-to-end checks for real engine behavior.

## Validation categories

- static analysis, compile, type, lint;
- unit tests for deterministic logic;
- integration tests for system interactions;
- engine/editor validation;
- runtime smoke tests;
- gameplay scenario and edge-case tests;
- save/load and migration tests;
- network failure and authority tests;
- build/package checks;
- target device/platform tests;
- performance profiling;
- visual review via Visual Director where available.

## Derive tests from acceptance criteria

For each criterion, specify:
- setup;
- action;
- expected result;
- evidence;
- status.

Test:
1. intended behavior;
2. boundary conditions;
3. failure paths;
4. repeated use;
5. adjacent protected behavior;
6. compatibility where relevant.

## Honest status

- VERIFIED: exact check performed and passed.
- FAILED: check performed and failed.
- PARTIALLY VERIFIED: some cases/platforms checked.
- NOT VERIFIED: not run or no suitable tool.

Never infer test coverage from a passing build alone.
