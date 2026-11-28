# Game Design and Systems Thinking

## Design analysis

For design requests, clarify only the dimensions that matter:
- player fantasy and intended emotional experience;
- target audience/platform/session context;
- core loop and moment-to-moment actions;
- rules, states, inputs, outputs, feedback;
- progression, rewards, economy, difficulty;
- failure/retry/mastery loops;
- content scope and production cost;
- accessibility and localization.

## Mechanics specification

For each non-trivial mechanic, define:
- player goal;
- trigger/input;
- preconditions;
- state transitions;
- outcome/reward/cost;
- feedback;
- cooldown/timing;
- failure cases;
- edge cases;
- interactions with existing mechanics;
- tuning parameters;
- acceptance tests.

## Balance reasoning

Do not call a mechanic balanced based on intuition alone. Identify:
- dominant strategies and exploits;
- positive/negative feedback loops;
- resource generation and sinks;
- time-to-kill/time-to-complete where relevant;
- progression pacing;
- player skill variance;
- difficulty spikes and dead zones.

When telemetry or playtest data is absent, label conclusions as hypotheses and propose a test plan.

## Scope control

Separate:
- minimum playable version;
- must-have experience;
- optional polish;
- future content.

Do not convert a small feature request into an entire progression/economy system without user agreement.

## Design vs implementation

Record player-facing intent separately from technical implementation. A design rule should remain testable even if the implementation architecture changes.
