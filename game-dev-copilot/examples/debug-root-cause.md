# Example: Intermittent Jump Failure

## Symptom
Sometimes jump input is ignored immediately after landing.

## Hypotheses
- grounded state updates one physics tick late;
- input edge is lost between render and physics loops;
- coyote-time/buffer timer is reset incorrectly;
- animation state blocks jump;
- collision contact is unstable.

## Investigation
Reproduce with logs around input timestamp, grounded state, jump buffer, coyote timer, and state transitions. Avoid changing all timers simultaneously.

## Fix acceptance
- jump works on stable ground;
- buffered jump works within intended window;
- coyote jump works only within intended window;
- repeated jump/land cycles do not lock input;
- low/high frame-rate behavior remains acceptable.
