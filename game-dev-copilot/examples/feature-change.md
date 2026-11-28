# Example: Add a Dash Ability

## User request
Add a short dash to the player, but preserve existing movement and jump behavior.

## Change brief
### MUST FIX
- Add a dash triggered by the agreed input.
- Dash has a defined duration, cooldown, and movement response.

### SHOULD IMPROVE
- Add clear feedback if consistent with existing presentation.

### MUST PRESERVE
- Existing walk/run and jump behavior.
- Input mapping outside the new action.
- Save data and unrelated enemy behavior.

### MUST NOT TOUCH
- Unrelated levels, UI, economy, and asset files.

## Investigation
Inspect movement controller, input setup, physics timing, state machine, animation hooks, and current tests.

## Acceptance
- Dash triggers under valid conditions.
- Cooldown prevents repeated activation.
- Dash interacts correctly with walls/ground/air according to design.
- Existing movement and jump still work.
- No unintended input or state lock.
