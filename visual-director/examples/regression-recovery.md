# Example: Recovering From a Visual Regression

## Situation
Codex was asked to enlarge a button. It enlarged the button but also shifted the surrounding menu and changed typography.

## Diagnosis
- E-01: button remains too small — MUST CHANGE.
- E-02: menu shifted — regression, MUST PRESERVE original alignment.
- E-03: typography changed without authorization — regression, MUST PRESERVE original typography.

## Strategy
FULL REGENERATION if the button participates in menu layout or if the component boundary is uncertain. Component regeneration is allowed only if the button is independently positioned and the layout contract is known.

## Prompt principle
Do not say "undo the other changes and fix the button." Reconstruct the full menu specification from the approved baseline, explicitly preserve alignment and typography, specify the new button size, and prohibit unrelated changes.

## Acceptance
- Button reaches specified size.
- Menu alignment matches approved baseline.
- Typography matches approved baseline.
- No unrelated files or assets changed.
